# fossindia2026

Talk material for my FOSSIndia 2026 session:

**"Building a Physical Volume Knob for AOSP on Raspberry Pi 5"**

A physical rotary potentiometer connected to an MCP3008 SPI ADC chip controls Android media volume in real time — no framework changes, no app, no AIDL service. Everything lives inside `vendor/myoem/`.

<img width="1536" height="1024" alt="Jun 5, 2026, 01_26_28 AM (1)" src="https://github.com/user-attachments/assets/183b2fab-232b-478d-af1e-51d282efb484" />


---

## What is in this repo

```
fossindia2026/
├── slides/
│   └── FOSSIndia2026_PotVolume.pptx   ← talk slides
├── code/
│   └── potvolumed/                    ← the full daemon source
│       ├── Android.bp
│       ├── potvolumed.rc
│       ├── src/
│       │   ├── main.cpp
│       │   ├── SpiReader.h / .cpp
│       │   ├── AdcFilter.h / .cpp
│       │   ├── VolumeMapper.h / .cpp
│       │   └── VolumeController.h / .cpp
│       └── sepolicy/private/
│           ├── potvolumed.te
│           ├── file_contexts
│           └── service_contexts
└── README.md
```

The code goes into `vendor/<oem>/services/potvolumed/` inside an AOSP tree.
It does not touch `device/`, `frameworks/`, or any system partition.

---

## The talk in one paragraph

The Raspberry Pi 5 has no built-in ADC. To read an analog knob, you need an external ADC chip — an MCP3008 — connected over SPI. A small C++ daemon called `potvolumed` reads the ADC every 50 ms via the Linux `spidev` interface, smooths the signal with an exponential moving average, and injects `KEY_VOLUMEUP` / `KEY_VOLUMEDOWN` key events into `/dev/uinput`. Android's input stack picks those up exactly as if a real hardware button was pressed. The daemon starts at boot via an init `.rc` file, runs as the `system` user, and needs three SELinux allow rules to do its job.

---

## Hardware

| Part                      | Notes                                    |
| ------------------------- | ---------------------------------------- |
| Raspberry Pi 5            | AOSP Android 15 (`android-15.0.0_r14`) |
| MCP3008                   | 8-channel 10-bit SPI ADC (Microchip)     |
| 10 kΩ potentiometer      | Any linear taper rotary pot              |
| Breadboard + jumper wires | Standard 40-pin header wiring            |
| 100 nF ceramic capacitor  | Optional — reduces ADC noise on CH0     |

### Wiring (MCP3008 to RPi5 GPIO header)

| MCP3008   | RPi5 pin | Signal              |
| --------- | -------- | ------------------- |
| VDD (16)  | Pin 1    | 3.3 V               |
| VREF (15) | Pin 1    | 3.3 V               |
| AGND (14) | Pin 6    | GND                 |
| DGND (9)  | Pin 6    | GND                 |
| CLK (13)  | Pin 23   | SCLK                |
| DOUT (12) | Pin 21   | MISO                |
| DIN (11)  | Pin 19   | MOSI                |
| CS (10)   | Pin 24   | CE0                 |
| CH0 (1)   | —       | Potentiometer wiper |

Potentiometer: left leg → GND, right leg → 3.3 V, wiper → MCP3008 CH0.

---

## How to build and run

**Prerequisites:** A working AOSP Android 15 build for RPi5 with a `vendor/<oem>/` tree.

### 1. Drop the code in

```bash
cp -r code/potvolumed vendor/<oem>/services/potvolumed
```

### 2. Register in your product makefile

Add to `vendor/<oem>/common/<oem>_base.mk`:

```makefile
PRODUCT_SOONG_NAMESPACES += vendor/<oem>/services/potvolumed
PRODUCT_PACKAGES          += potvolumed
BOARD_VENDOR_SEPOLICY_DIRS += vendor/<oem>/services/potvolumed/sepolicy/private
```

### 3. Enable SPI on the RPi5

SPI is off by default. Enable it once — it survives reboots but is wiped by reflash:

```bash
adb root
adb shell mkdir -p /mnt/boot_tmp
adb shell mount -t vfat /dev/block/mmcblk0p1 /mnt/boot_tmp
adb shell "echo 'dtparam=spi=on' >> /mnt/boot_tmp/config.txt"
adb shell umount /mnt/boot_tmp
adb reboot
```

### 4. Build

```bash
source build/envsetup.sh
lunch <product>-userdebug
m potvolumed selinux_policy
```

> If you changed `BOARD_VENDOR_SEPOLICY_DIRS` in your `.mk` file and the build seems to ignore it, delete the stale ninja cache first:
>
> ```bash
> rm -f out/soong/build.<product>.ninja && m selinux_policy
> ```

### 5. Push to device

```bash
adb root
adb shell mount -o remount,rw /vendor

# binary
adb push out/target/product/rpi5/vendor/bin/potvolumed /vendor/bin/potvolumed
adb shell chmod 755 /vendor/bin/potvolumed
adb shell restorecon /vendor/bin/potvolumed

# SELinux policy
adb push out/target/product/rpi5/vendor/etc/selinux/vendor_file_contexts \
         /vendor/etc/selinux/vendor_file_contexts
adb push out/target/product/rpi5/vendor/etc/selinux/vendor_sepolicy.cil \
         /vendor/etc/selinux/vendor_sepolicy.cil
adb push out/target/product/rpi5/vendor/etc/selinux/precompiled_sepolicy \
         /vendor/etc/selinux/precompiled_sepolicy
```

### 6. Start the daemon

```bash
adb shell start potvolumed
adb shell getprop init.svc.potvolumed   # should say "running"
adb logcat -s potvolumed
```

Turn the knob — you should see volume change on screen and log lines like:

```
I potvolumed: Volume: index 7 → 10 (Δ=+3, 3 × KEY_VOLUMEUP)
```

### Test without hardware

You can test the uinput path before the MCP3008 is wired:

```bash
adb shell sendevent /dev/uinput 1 115 1   # KEY_VOLUMEUP press
adb shell sendevent /dev/uinput 0 0 0     # EV_SYN
adb shell sendevent /dev/uinput 1 115 0   # KEY_VOLUMEUP release
adb shell sendevent /dev/uinput 0 0 0     # EV_SYN
```

---

## Design decisions worth knowing before you read the code

**Why no AIDL interface?**
`potvolumed` is a pure hardware sink — it reads input and drives a system output. No other process ever needs to query it. Adding a Binder service would be ~300 lines of boilerplate for zero benefit. The rule: only add a Binder service when other processes need to connect to you.

**Why uinput instead of `AudioSystem::setStreamVolumeIndex()`?**
`libaudioclient` does not have a vendor image variant in AOSP 15 (VNDK sunset). The Soong error is `dependency "libaudioclient" missing variant: image:vendor`. The uinput approach uses only the Linux kernel ABI — zero LLNDK/VNDK dependency — and follows the same code path as real hardware volume buttons.

**Why EMA + dead zone?**
A potentiometer on a breadboard oscillates ±3 to 5 ADC counts even when you are not touching it. Without filtering, the daemon would fire hundreds of Binder calls per second to `audioserver`. The EMA (α = 0.2) settles to a new stable value in ~250 ms. The dead zone (±8 counts) removes residual jitter at rest.

**Why `BOARD_VENDOR_SEPOLICY_DIRS` and not `PRODUCT_PRIVATE_SEPOLICY_DIRS`?**
`PRODUCT_PRIVATE_SEPOLICY_DIRS` feeds `product_sepolicy.cil` (the `/product/` partition). Any service binary under `/vendor/bin/` must use `BOARD_VENDOR_SEPOLICY_DIRS` so that its policy lands in `vendor_sepolicy.cil` and `vendor_file_contexts`. Using the wrong variable compiles silently but the service label stays generic and `init` refuses to start it — with no error in logcat.

---

## Things that will catch you out (learned the hard way)

- `m potvolumed` and `m selinux_policy` are separate build targets. Forgetting the second means the daemon binary gets the wrong SELinux label and `getprop init.svc.potvolumed` returns empty.
- `/dev/uinput` on AOSP 15 is labeled `uhid_device`, not `uinput_device`. `uinput_device` does not exist in the base policy.
- `spidev_device` also does not exist in AOSP 15 base policy. You have to define `type spidev_device, dev_type;` yourself.
- The kernel creates `/dev/uinput` and `/dev/spidev*` as `root:root 0600`. Your daemon runs as `system`. Add `chown root system` + `chmod 0660` for both in the RC file `on boot` block.
- After `adb push`, run `adb shell restorecon /vendor/bin/potvolumed`. `adb push` does not apply SELinux labels from `vendor_file_contexts`.
- On this RPi5 AOSP build, SPI0 (GPIO header pins 19/21/23/24) maps to `/dev/spidev0.0` after enabling `dtparam=spi=on`. A separate controller already registered as `/dev/spidev10.0` before that — it uses different GPIO pins and is NOT the one you wired to.
- `config.txt` edits are wiped when you reflash the SD card with `dd`. Re-add `dtparam=spi=on` after every reflash.

---

## Repo structure for the talk

The article series that this talk is based on lives at:
[PotVolume_Article_Series.md](https://github.com/ProArun/fossindia2026/blob/main/PotVolume_Article_Series.md)

It covers all 15 parts: hardware wiring, SPI protocol, noise filtering, architecture choices, SELinux policy, build system, and every real error hit during development.

---

## Platform

| Item           | Value                                                |
| -------------- | ---------------------------------------------------- |
| Device         | Raspberry Pi 5                                       |
| AOSP branch    | `android-15.0.0_r14`                               |
| Build target   | `<oem>_rpi5-trunk_staging-userdebug`               |
| C++ standard   | C++17                                                |
| Runtime user   | `system`                                           |
| Tested SELinux | permissive (enforcing rules in `.te` are complete) |

---

## License

Code in this repo is MIT licensed. Do whatever you want with it.

The article and slides are CC BY 4.0 — share and adapt with attribution.

---

*FOSSIndia 2026 · Arun · github.com/ProArun*
