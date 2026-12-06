# Tryx Panorama Black Screen Fix — Windows & Linux Guide

Dec 6, 2026 · @Timothy A Hess

A complete, self-contained fix for a Tryx Panorama whose AMOLED display is black and which KANALI no longer detects. Written for someone who has never used `adb` before. Covers Windows and Linux.

The cooler keeps cooling throughout — this is a display-board fault only, and your CPU is never at risk.

## What this fixes

This fixes a Panorama whose display board has fallen into Android recovery and will not boot its normal system. The board is not dead and the cooler is not faulty — the display's storage has become corrupt, and it can be rewritten.

You have this problem if **all** of these are true:

- The AMOLED is black, or shows the Tryx logo and then goes black
- KANALI opens but the customization tab is missing entirely
- The pump and fans run normally and CPU temperatures are fine
- A full shutdown with the PSU switched off does **not** fix it

That last point is the giveaway. Most forum advice stops at "power cycle it properly," and that genuinely does fix a different, more common fault where the board is wedged at the USB level. If a proper power cycle hasn't fixed yours, this guide is for you.

**This guide is not for:**

- A screen that works but shows the wrong thing, lags, or loses sync — that's a KANALI or cable issue
- A screen that goes black \~60 seconds after you close KANALI — that's the board's normal idle watchdog
- KANALI losing the cooler after sleep and recovering on restart — that's a separate known KANALI bug
- A cooler that doesn't enumerate on USB at all — reseat the internal 9-pin USB 2.0 cable first

Time needed: about 30 minutes, most of it downloading and converting files.

## Before you start

**If your cooler is in warranty, contact Tryx first.** This procedure rewrites your display board's firmware. It worked cleanly on the unit it was developed on, but it is not an official process and it may affect your warranty. A free replacement beats a successful flash.

**This is verified only on the `cm01` board — the non-SE Panorama.** Step 1 tells you which board you have. The firmware package used here declares `pre-device=cm01` and recovery will refuse to install it on anything else, so a wrong package is rejected rather than written. But if your board reports `cm01_se` (Panorama SE, USB ID `18d1:2d04`), **you need a different package and this guide does not have it.** Ask in the thread rather than improvising.

**Never flash `boot`.** The firmware package contains `boot.img`, and it will be sitting right there next to the files you do flash. The Panorama is a recovery-as-boot device, meaning the `boot` partition holds the recovery system — which is the only way into a board whose main system won't start. A failed write there removes recovery, removes fastboot, and removes every route back. There is no upside to flashing it. The same goes for `uboot.img` and `dtbo.img`.

**Do not use Rockchip loader tools.** `adb reboot loader`, RKDevTool, upgrade\_tool and similar reach a flashing mode with no valid image to flash. That is strictly worse than where you are now.

**Do not run `adb root`.** It reports `restarting adbd as root` and then kills the USB connection entirely. The board vanishes until you fully power-cycle the PSU. It gains you nothing — the shell stays unprivileged either way.

**Don't interrupt a flash.** No power off, no unplugging, no second terminal issuing commands.

## Why it happens

The Panorama's screen is not a dumb display. It is a small Rockchip computer running Android 11, product name `cm01`, connected to your motherboard through the internal 9-pin USB 2.0 header. KANALI talks to it over a virtual serial port and pushes your wallpapers and videos over ADB, the Android debug protocol.

Android protects its system partition with dm-verity, which hashes every block as it is read and refuses the mount on any mismatch. On this board verity runs in **enforcing** mode, so there is no boot-anyway fallback. The board is also non-A/B — there is no second copy of the system to switch to.

So when a single block of the system partition goes bad, the result is total: the mount fails, the board gives up and boots the recovery ramdisk instead, and recovery doesn't drive the AMOLED. Black screen, working cooler.

This also explains the two things that confuse everyone:

**Why power cycling doesn't help.** Nothing is stuck. The board is making a deliberate, correct decision every single boot. There is no flag to clear and no state to reset — there is damaged data, and only rewriting it helps.

**Why KANALI goes blind.** KANALI looks for the healthy USB identity (`18d1:2d03`, a composite device with a serial port and an ADB interface). A board in recovery enumerates as `18d1:d001` instead, with neither of those child interfaces. KANALI can see something is there — its logs even record the device in `recovery` state — but it has no code path for it, so the customization tab never renders.

What causes the corruption in the first place is not established. Candidates include ordinary flash wear on a small eMMC, power loss during a write, and heavy write volume from frequent wallpaper changes. If you push new media to the screen very often, that is worth looking at — the storage is only 3.6 GB and it is not a high-endurance part.

## Step 1 — Identify your board

Do this before installing anything. It takes a minute and tells you whether this guide applies.

**Windows** — open PowerShell and run:

```
Get-PnpDevice | Where-Object { $_.InstanceId -match 'VID_18D1|VID_391A|VID_2207' } |
  Select-Object Status, Class, FriendlyName, InstanceId | Format-List
```

**Linux** — open a terminal and run:

```
lsusb -d 18d1: ; lsusb -d 391a: ; lsusb -d 2207:
```

Now read what came back:

| What you see | What it means |
| --- | --- |
| `PID_D001` / `18d1:d001` present, `2D03` entries absent or greyed | **This guide applies.** Board is in recovery. |
| `PID_2D03` / `18d1:2d03` present and healthy | Board is fine — your problem is elsewhere. Restart KANALI as admin. |
| `18d1:2d04` or product string `cm01_se` | Panorama **SE**. Same fault, different firmware package. Stop and ask in the thread. |
| `VID_391A` / `391a:xxxx` | Newer Tryx firmware branch, not the Android one. This guide does not apply. |
| `VID_2207` / `2207:xxxx` | Rockchip loader mode. Shut down, PSU off 15 seconds, power up, check again. |
| Nothing at all | Board isn't enumerating. Reseat the internal 9-pin USB 2.0 cable at both ends, and make sure it's on a USB 2.0 header rather than USB 3.0. |

On Windows you may need **View → Show hidden devices** in Device Manager to see the greyed-out `2D03` entries. Those ghosts are normal here — they're the healthy identity the board is no longer using.

Make a note of the serial number in that output. You'll see it again at every step, and it's useful if you end up talking to Tryx.

## Step 2 — Install the tools

You need Google's platform-tools (`adb` and `fastboot`), Python with the `brotli` module, and `sdat2img`. On Windows you also need a USB driver; on Linux you need a udev rule.

### Windows

PowerShell, no admin needed for the downloads:

```
$zip = "$env:TEMP\platform-tools.zip"
Invoke-WebRequest -Uri 'https://dl.google.com/android/repository/platform-tools-latest-windows.zip' -OutFile $zip
Expand-Archive -Path $zip -DestinationPath $env:USERPROFILE -Force
Set-Location "$env:USERPROFILE\platform-tools"
```

Run everything from that folder, with the `.\` prefix — `.\adb.exe`, not `adb`.

Now the USB driver. Windows binds `adb` fine but has no driver for the fastboot interface, which shows up later as a `cm01` device with a warning triangle:

```
$drv = "$env:TEMP\usb_driver.zip"
Invoke-WebRequest -Uri 'https://dl.google.com/android/repository/usb_driver_r13-windows.zip' -OutFile $drv
Expand-Archive -Path $drv -DestinationPath "$env:USERPROFILE\google_usb_driver" -Force
pnputil /add-driver "$env:USERPROFILE\google_usb_driver\usb_driver\android_winusb.inf" /install
```

That last line needs an **admin** PowerShell. Install it now and you avoid a confusing dead end at Step 4.

Finally Python — `winget install Python.Python.3.12` if you don't have it, then:

```
python -m pip install brotli
git clone https://github.com/xpirt/sdat2img "$env:USERPROFILE\sdat2img"
```

No `git`? Download the repo as a ZIP from that URL and extract it — you only need `sdat2img.py`.

### Linux

Most distributions package the tools:

```
# Debian / Ubuntu
sudo apt install android-sdk-platform-tools python3-pip brotli git

# Fedora
sudo dnf install android-tools python3-pip brotli git

# Arch
sudo pacman -S android-tools python-pip brotli git
```

If your distribution's `fastboot` is old, get Google's build instead — fastbootd support matters here:

```
wget https://dl.google.com/android/repository/platform-tools-latest-linux.zip
unzip platform-tools-latest-linux.zip -d ~
cd ~/platform-tools
```

Then the udev rule, so you don't have to run everything as root:

```
sudo tee /etc/udev/rules.d/51-tryx-panorama.rules >/dev/null <<'EOF'
SUBSYSTEM=="usb", ATTR{idVendor}=="18d1", MODE="0660", GROUP="plugdev", TAG+="uaccess"
EOF
sudo udevadm control --reload-rules && sudo udevadm trigger
```

Make sure you're in the `plugdev` group (`sudo usermod -aG plugdev $USER`, then log out and back in). Finally:

```
pip3 install --user brotli
git clone https://github.com/xpirt/sdat2img ~/sdat2img
```

From here the commands are the same on both systems apart from the `.\` prefix and `.exe` suffix on Windows. Where this guide writes `adb`, Windows users type `.\adb.exe`.

## Step 3 — Get and prepare the firmware

The package is Tryx's own signed OTA, served from their CDN. KANALI itself fetches it from this URL — it was found in KANALI's logs, not reverse-engineered. It is 942 MB.

**Windows:**

```
New-Item -ItemType Directory -Force -Path "$env:USERPROFILE\tryx_fw" | Out-Null
Invoke-WebRequest -Uri 'https://upload.tryxzone.com/KANALI/prod/FS_update_V1.0.11.zip' -OutFile "$env:USERPROFILE\tryx_fw\FS_update_V1.0.11.zip"
(Get-FileHash "$env:USERPROFILE\tryx_fw\FS_update_V1.0.11.zip" -Algorithm MD5).Hash
```

**Linux:**

```
mkdir -p ~/tryx_fw && cd ~/tryx_fw
wget https://upload.tryxzone.com/KANALI/prod/FS_update_V1.0.11.zip
md5sum FS_update_V1.0.11.zip
```

**The MD5 must be `b4741d906d041c645e0be3360c612003`** and the size 988,430,859 bytes. If either differs, delete it and download again — a truncated package will fail halfway through a flash.

Sanity-check that it targets your board:

```
# Linux
unzip -p FS_update_V1.0.11.zip META-INF/com/android/metadata
```

It should contain `pre-device=cm01`. On Windows, open the ZIP in Explorer and read that same file.

### Convert the payloads

The images inside ship as brotli-compressed sparse data and must be rebuilt into raw partition images before fastboot can write them.

**Linux:**

```
cd ~/tryx_fw && mkdir -p ota && cd ota
unzip -o ../FS_update_V1.0.11.zip
for p in odm product system_ext vendor system; do
  brotli -d "$p.new.dat.br" -o "$p.new.dat"
  python3 ~/sdat2img/sdat2img.py "$p.transfer.list" "$p.new.dat" "$p.img"
done
ls -lh *.img
```

**Windows** — there's no `brotli` binary, so use Python. Save this as `unbr.py` in the `ota` folder:

```
import brotli, sys
src, dst = sys.argv[1], sys.argv[2]
d = brotli.Decompressor()
with open(src, "rb") as fi, open(dst, "wb") as fo:
    while True:
        chunk = fi.read(1024 * 1024)
        if not chunk:
            break
        fo.write(d.process(chunk))
```

Then:

```
$fw = "$env:USERPROFILE\tryx_fw\ota"
New-Item -ItemType Directory -Force -Path $fw | Out-Null
Add-Type -AssemblyName System.IO.Compression.FileSystem
[System.IO.Compression.ZipFile]::ExtractToDirectory("$env:USERPROFILE\tryx_fw\FS_update_V1.0.11.zip", $fw)

foreach ($p in 'odm','product','system_ext','vendor','system') {
  python "$fw\unbr.py" "$fw\$p.new.dat.br" "$fw\$p.new.dat"
  python "$env:USERPROFILE\sdat2img\sdat2img.py" "$fw\$p.transfer.list" "$fw\$p.new.dat" "$fw\$p.img"
}
```

You need about **5 GB free** — the compressed, decompressed and final images all exist at once. Check the results against the real partition sizes:

| Image | Expected size |
| --- | --- |
| `odm.img` | 0.5 MB |
| `product.img` | 10.7 MB |
| `system_ext.img` | 32.2 MB |
| `vendor.img` | 223.4 MB |
| `system.img` | 1141.2 MB |

Three of those should match their partition to the megabyte. If yours are wildly different, something went wrong in conversion — don't flash them.

## Step 4 — Flash the board

Close KANALI completely first. It polls ADB every few minutes and a poll landing mid-operation will break the connection. On Windows also stop the machine sleeping.

```
# Windows
Get-Process KANALI -ErrorAction SilentlyContinue | Stop-Process -Force
powercfg /change standby-timeout-ac 0
```

### 4a — Confirm the board is reachable

```
adb devices -l
```

It should list your serial with state `recovery`. If adb reports nothing but Step 1 showed `d001`, see Troubleshooting.

### 4b — Enter fastbootd

```
adb reboot fastboot
```

Wait 25 seconds, then:

```
fastboot devices
fastboot getvar is-userspace
```

You need **`is-userspace: yes`**. That means you're in fastbootd (userspace fastboot), which is the only mode that can write the logical partitions inside `super` — and those are exactly the ones that need rewriting. `fastboot getvar all` should also show `unlocked: yes`; these boards ship unlocked, so there's no unlock step and no data-wipe warning to accept.

On Windows, if `fastboot devices` is empty here, the driver isn't bound. See Troubleshooting — it's a two-minute fix, not a failure.

### 4c — Flash the five partitions

**One at a time**, smallest first, checking each returns `OKAY` and `Finished`:

```
# Linux — run from ~/tryx_fw/ota
fastboot flash odm        odm.img
fastboot flash product    product.img
fastboot flash system_ext system_ext.img
fastboot flash vendor     vendor.img
fastboot flash system     system.img
```

```
# Windows — run from platform-tools
$fw = "$env:USERPROFILE\tryx_fw\ota"
.\fastboot.exe flash odm        "$fw\odm.img"
.\fastboot.exe flash product    "$fw\product.img"
.\fastboot.exe flash system_ext "$fw\system_ext.img"
.\fastboot.exe flash vendor     "$fw\vendor.img"
.\fastboot.exe flash system     "$fw\system.img"
```

Start with `odm` deliberately — it's a 552 KB write. If that fails, the flash chip can't accept data and nothing further will help, and you've learned it in two seconds rather than twenty minutes.

Two messages during `system` are normal, not errors:

- `Invalid sparse file format at header magic` — fastboot checks whether the image is already sparse, finds it raw, and sparses it itself
- `Sending sparse 'system' 1/5` … `5/5` — the 1.1 GB image split into chunks, because the board accepts 256 MB at a time

The whole sequence takes about a minute.

### 4d — Clear userdata and metadata

**Do not skip this.** Without it the board boots once, shows the Tryx logo, and drops back into recovery a minute later — which looks exactly like the flash having failed when it actually worked.

```
fastboot erase userdata
fastboot erase metadata
fastboot reboot
```

Step 4c rewrites the system partitions but leaves `/data` as the damaged content from before. Android 11's rescue party escalates after repeated crashes and reboots into recovery. `metadata` holds encryption and verity state that goes stale after a system flash. Both are reformatted automatically on first boot.

**What this costs:** the wallpapers and videos stored on the board, and its screen settings. Nothing else. Your KANALI library lives on your PC and is untouched — KANALI re-pushes content when it reconnects.

## Step 5 — Verify and restore KANALI

Wait **three to five minutes** before judging anything. A wiped `/data` means a genuine first boot: filesystem creation and dexopt across everything you just flashed. The panel may blank and relight during this. The Tryx logo appearing is a good sign.

```
adb devices -l
```

You want state **`device`** — not `recovery`. Then check again a few minutes later. **Staying** `device` is the success condition, not reaching it once. If the `transport_id` is unchanged between checks, the board hasn't rebooted.

The USB identity should have flipped back:

|  | Before | After |
| --- | --- | --- |
| `18d1:2d03` composite | absent / greyed | present |
| serial port child | absent / greyed | present |
| ADB interface child | absent / greyed | present |
| `18d1:d001` (recovery) | present | gone |

Now start KANALI — as administrator on Windows. The customization tab should return within a minute. If it doesn't, watch what KANALI thinks it has:

```
# Windows
Get-Content "$env:APPDATA\kanali\logs\$(Get-Date -Format yyyy-MM-dd).log" -Wait -Tail 20
```

Two lines gate that tab: the serial port list must show a COM port rather than `[]`, and `ADBDevice All Connected devices` must report state `device` rather than `recovery`.

Apply a **stock preset first** to prove the whole path works, then re-upload your own media. KANALI often re-pushes its saved configuration on reconnect, so your previous setup may simply come back on its own.

A black panel at this stage is usually normal: about 60 seconds after the last command reaches it, the board's watchdog idles the display. It lights up again once KANALI connects.

Finally, restore your sleep setting on Windows if you changed it.

## Troubleshooting

**`fastboot devices` is empty, but Device Manager shows `cm01` with a warning triangle (Windows).** Windows has no driver bound to the fastboot interface, which appears as `18d1:4ee0`. Run the `pnputil` line from Step 2 in an admin PowerShell, then in Device Manager right-click that device → Update driver → Browse → Let me pick → **Android Bootloader Interface**. This bit the unit this guide came from, and it looks like total failure when it's a missing INF.

**`adb sideload` fails with `connection failed: closed`.** Expected. Sideload mode has to be requested explicitly, and you can't use the recovery menu because the screen is black. `adb reboot sideload` gets you there — though this guide uses the fastbootd route instead, which is more reliable.

**The OTA sideload aborts partway through (around 93%).** Also seen here, twice, reproducibly. The OTA updater's dynamic-partition resize step fails on a damaged board. This is why the guide flashes partitions directly with fastbootd instead — the same board that refused the OTA accepted 1.4 GB of direct writes without a single error. Don't conclude your flash chip is dead from a failed sideload.

**The board boots, shows the logo, then returns to recovery.** You skipped Step 4d. Erase `userdata` and `metadata`.

**The device disappears from USB entirely.** Almost always after `adb root`, which tears down the USB gadget. Full shutdown, PSU switch off or cord out for 30 seconds, hold the case power button 5 seconds to drain, power up. It comes back. A normal restart won't do it — the motherboard keeps USB powered.

**Recovery has no logs to read.** `/cache/recovery/last_log` and `/tmp/recovery.log` don't exist, `/proc/cmdline` is permission-denied, and `adb root` won't help. This recovery is minimal and hardened. You're flying blind by design; the procedure doesn't need those logs.

**New wallpapers show only the system-info overlay.** Different problem — the board's storage is full. Check with `adb shell "df -h /data"`. The media partition is 3.6 GB and KANALI doesn't prune old uploads, so it fills up over time. Clear old files with `adb shell "rm /sdcard/pcMedia/<pattern>"` and they'll push again.

**`odm.img` fails to flash.** Stop. That's a 552 KB write. If the board won't take it, the flash chip is beyond software repair.

## Notes and honest caveats

**What's verified.** The Windows procedure was carried out end to end on a Panorama 360 ARGB, serial prefix `BYZL2411`, board `cm01`, build `RD2A.211001.002`, on an ASRock X870E Taichi. Black screen to fully working, twice. Every command here was run on that machine.

**What's adapted.** The Linux commands are the standard equivalents — same `adb` and `fastboot`, same images, plus a udev rule. They are not yet confirmed on a real Linux box. If you run this on Linux, please reply in the thread and say how it went so this can be corrected.

**Reference values for the package:**

|  |  |
| --- | --- |
| File | `FS_update_V1.0.11.zip` |
| Size | 988,430,859 bytes |
| MD5 | `b4741d906d041c645e0be3360c612003` |
| Target | `pre-device=cm01` |
| Build | `TRYX/cm01/cm01:11/RD2A.211001.002/...:user/release-keys` |

Note the package installs **the same build the board already runs** — the OTA timestamp matches the device's own. It's a reinstall, not an upgrade, which is why it's comparatively safe. If the Tryx URL ever stops working, ask their support for the cm01 firmware package by name; they do not need remote access to your PC to email you a file.

**Why not just call Tryx?** You can, and in warranty you should. But support asking to remote into your machine is a lot of trust to extend for a problem you can fix yourself in half an hour, and the fix doesn't require anyone to touch your computer.

**If it comes back.** One failure may be a stray bit flip. Two within a few weeks suggests the eMMC is wearing out, and a replacement board is the real answer. Reducing how often new media is written to the display helps — the storage is small and not high-endurance, and every wallpaper change is a write.

**Credit where it's due.** The USB identities, the protocol details and the firmware layout are documented by the open-source community working on Linux support for these coolers — projects like DXVSI's Tryx-Linux-GUI, tryxctl and tryx\_panorama\_linux. None of this would have been diagnosable without their published work.

If this guide helped you, say so in the thread — and if something in it was wrong or incomplete for your board, say that too, so the next person gets a better version.
