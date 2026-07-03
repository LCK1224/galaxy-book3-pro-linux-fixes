# Samsung Galaxy Book3 Pro – Linux Hardware Fixes

This repository serves as a centralized documentation and patch hub for running Linux smoothly on the **Samsung Galaxy Book3 Pro**. Out of the box, certain elements like the quad-speaker setup, keyboard backlight behaviors, and the Secure Device Connection Protocol (SDCP) EgisMOC fingerprint reader require targeted tweaks. 

This guide consolidates the implementation of `libfprint-egismoc-sdcp-fix` and general platform optimizations via `samsung-galaxy-book-linux-fixes`.

---

## 📋 Table of Contents
- [Prerequisites](#-prerequisites)
- [🛠️ Installation & Setup](#%EF%B8%8F-installation--setup)
  - [Part 1: EgisMOC Fingerprint Sensor Fix](#part-1-egismoc-fingerprint-sensor-fix)
  - [Part 2: Audio & Platform Optimizations](#part-2-audio--platform-optimizations)
- [🧪 Verification & Testing](#-verification--testing)
- [🔍 Troubleshooting](#-troubleshooting)
- [🙏 Credits & References](#-credits--references)

---

## 📋 Prerequisites

Before applying the fixes, ensure your system is fully updated and equipped with the necessary build utilities.

### 1. Install System Dependencies

**For Debian / Ubuntu / Pop!_OS:**
```bash
sudo apt update
sudo apt install -y git build-essential cmake meson ninja-build libglib2.0-dev \
libgusb-dev libnss3-dev libpixman-1-dev libgirepository1.0-dev libssl-dev \
libfprint-2-dev libfprint-2-2 python3-pip

```

**For Fedora:**

```bash
sudo dnf groupinstall -y "Development Tools" "Development Libraries"
sudo dnf install -y git cmake meson ninja-build glib2-devel libgusb-devel \
nss-devel pixman-devel gobject-introspection-devel openssl-devel libfprint-devel

```

**For Arch Linux:**

```bash
sudo pacman -Syu --needed base-devel git cmake meson ninja glib2 libgusb \
nss pixman gobject-introspection openssl libfprint

```

---

## 🛠️ Installation & Setup

### Part 1: EgisMOC Fingerprint Sensor Fix

The Galaxy Book3 Pro features an EgisMOC fingerprint reader that requires SDCP handling, which is absent from stock upstream `libfprint`. We resolve this by compiling a patched driver payload.

1. **Clone and enter the driver fix repository:**
```bash
git clone [https://github.com/vanyasem/libfprint-egismoc-sdcp-fix.git](https://github.com/vanyasem/libfprint-egismoc-sdcp-fix.git)
cd libfprint-egismoc-sdcp-fix

```


2. **Configure the compilation backend via Meson:**
```bash
meson setup builddir --prefix=/usr

```


3. **Compile and install the driver module:**
```bash
meson compile -C builddir
sudo meson install -C builddir

```


4. **Restart the system fingerprint service daemon:**
```bash
sudo systemctl restart fprintd

```



### Part 2: Audio & Platform Optimizations

The generic Linux kernel lacks correct routing maps for the Galaxy Book's quad-speaker configuration and ACPI events. We leverage community-driven profiles to mend audio topology and power management.

1. **Clone the platform fixes repository:**
```bash
git clone [https://github.com/joshuagrisham/samsung-galaxy-book-linux-fixes.git](https://github.com/joshuagrisham/samsung-galaxy-book-linux-fixes.git)
cd samsung-galaxy-book-linux-fixes

```


2. **Deploy ALSA Sound Card Topologies:**
```bash
sudo cp -r structural-files/usr/share/alsa/* /usr/share/alsa/

```


3. **Apply ACPI / Systemd Overrides:**
```bash
sudo cp systemd/* /etc/systemd/system/
sudo systemctl daemon-reload
sudo systemctl enable --now samsung-galaxy-book.service

```


4. **Rebuild your local Initramfs:**
* **Ubuntu/Debian:** `sudo update-initramfs -u`
* **Arch Linux:** `sudo mkinitcpio -P`



---

## 🧪 Verification & Testing

### 1. Register and Test Fingerprints

Enroll your primary finger via the command-line interface:

```bash
fprintd-enroll

```

*Follow the on-screen prompts by repeatedly lifting and tapping your finger on the power button.*

Verify that the signature matches perfectly:

```bash
fprintd-verify

```

### 2. Enable System-Wide PAM Authentication (Optional)

To use the sensor for `sudo` terminal validation and system graphical logins:

```bash
sudo pam-auth-update

```

*Check the box next to **Fingerprint authentication**, then save and exit.*

---

## 🔍 Troubleshooting

* **Issue:** `fprintd-enroll` yields a `Status: claim-device-failed` error.
* **Fix:** The device might be locked by an existing process. Try stopping the daemon (`sudo systemctl stop fprintd`) or perform a hard reboot to cycle the USB host controller state.


* **Issue:** Audio is still thin or distorted.
* **Fix:** Ensure PipeWire or PulseAudio reloaded the new UCM2 directories by restarting your active audio server:
```bash
systemctl --user restart pipewire pipewire-pulse wireplumber

```





---

## 🙏 Credits & References

This documentation combines tracking efforts and solutions engineered by the open-source hardware community:

* [vanyasem/libfprint-egismoc-sdcp-fix](https://www.google.com/search?q=https://github.com/vanyasem/libfprint-egismoc-sdcp-fix) – For the EgisMOC SDCP fingerprint translation layer.
* [joshuagrisham/samsung-galaxy-book-linux-fixes](https://www.google.com/search?q=https://github.com/joshuagrisham/samsung-galaxy-book-linux-fixes) – For foundational ALSA sound maps and DSDT ACPI hooks.

```

```
