# AMD Radeon 144Hz Black Screen Fix (Linux)

Fix random black screens, display freezes, and monitor signal loss on Linux when using 120Hz–144Hz+ displays with certain AMD Radeon GPUs.

![Linux](https://img.shields.io/badge/Linux-Tested-success)
![AMDGPU](https://img.shields.io/badge/Driver-amdgpu-red)
![RX6500XT](https://img.shields.io/badge/Tested-RX%206500%20XT-blue)
![License](https://img.shields.io/badge/License-MIT-green)

---


I made this guide after spending days trying to figure out why my monitor would randomly black screen above 100Hz on Linux.

Seriously.

I tried:

- Different HDMI cables
- Different kernels
- Different Mesa versions
- Wayland
- X11
- KDE settings
- Fresh installs

Nothing fixed it.

Windows ran 144Hz perfectly.

Linux did not.

Eventually I found that the issue appears to be related to AMDGPU power management and VRAM clock states on certain AMD cards.

This workaround completely fixed the issue on my RX 6500 XT.

> [!NOTE]
> Tested on:
>
> - AMD Radeon RX 6500 XT
> - AMD Ryzen 5 5500
> - CachyOS
> - KDE Plasma
> - Acer KA242Y 144Hz

> [!WARNING]
> This workaround keeps the GPU in a higher performance state and may slightly increase idle power consumption and temperatures.

---

## Symptoms

If Google brought you here, your issue probably looks something like this:

- Screen randomly goes black
- Monitor says "No Signal"
- Desktop freezes
- Whole PC appears frozen
- Happens mostly above 100Hz
- 120Hz and 144Hz are unstable
- Games trigger it faster
- Windows works perfectly

Sound familiar?

Then this fix might help.

---

## Tested Configuration

| Component | Model |
|------------|---------|
| GPU | AMD Radeon RX 6500 XT |
| CPU | AMD Ryzen 5 5500 |
| Distribution | CachyOS |
| Desktop Environment | KDE Plasma |
| Monitor | Acer KA242Y |
| Refresh Rate | 144Hz |

---

## Results

| Refresh Rate | Before Fix | After Fix |
|--------------|------------|------------|
| 60Hz | ✅ Stable | ✅ Stable |
| 75Hz | ✅ Stable | ✅ Stable |
| 100Hz | ⚠ Mostly Stable | ✅ Stable |
| 120Hz | ❌ Black Screens | ✅ Stable |
| 144Hz | ❌ Nearly Unusable | ✅ Stable |

---

# Installation

## Step 1 — Create the VRAM Fix Script

Open a terminal:

```bash
sudo nano /usr/local/bin/amd-vram-fix.sh
```

Copy and paste:

```bash
#!/bin/sh
# Force dedicated AMD GPU memory clock high to prevent 144Hz display dropouts

if [ -f /sys/class/drm/card1/device/power_dpm_force_performance_level ]; then
    echo high > /sys/class/drm/card1/device/power_dpm_force_performance_level
elif [ -f /sys/class/drm/card0/device/power_dpm_force_performance_level ]; then
    echo high > /sys/class/drm/card0/device/power_dpm_force_performance_level
fi
```

Save the file:

- Press **Ctrl + O**
- Press **Enter**
- Press **Ctrl + X**

Make it executable:

```bash
sudo chmod +x /usr/local/bin/amd-vram-fix.sh
```

---

## Step 2 — Create the Systemd Service

Open:

```bash
sudo nano /etc/systemd/system/amd-vram-fix.service
```

Paste:

```ini
[Unit]
Description=Fix AMD Low-Bus GPU 144Hz Monitor Black Screens
After=display-manager.service

[Service]
Type=oneshot
ExecStart=/usr/local/bin/amd-vram-fix.sh
RemainAfterExit=yes

[Install]
WantedBy=graphical.target
```

Save the file:

- Press **Ctrl + O**
- Press **Enter**
- Press **Ctrl + X**

Enable the service:

```bash
sudo systemctl daemon-reload
sudo systemctl enable --now amd-vram-fix.service
```

---

## Step 3 — Add the Kernel Parameter

Open:

```bash
sudo nano /etc/default/grub
```

Find:

```text
GRUB_CMDLINE_LINUX_DEFAULT="..."
```

Add:

```text
amdgpu.runpm=0
```

Example:

```text
GRUB_CMDLINE_LINUX_DEFAULT="quiet splash amdgpu.runpm=0"
```

Save the file:

- Press **Ctrl + O**
- Press **Enter**
- Press **Ctrl + X**

### Arch Linux / CachyOS

```bash
sudo grub-mkconfig -o /boot/grub/grub.cfg
```

### Ubuntu / Debian / Linux Mint

```bash
sudo update-grub
```

### Fedora

```bash
sudo grub2-mkconfig -o /boot/grub2/grub.cfg
```

---

## Step 4 — Reboot

```bash
sudo reboot
```

---

# Verification

After rebooting, verify that the fix is active.

Run:

```bash
cat /sys/class/drm/card0/device/power_dpm_force_performance_level
```

or

```bash
cat /sys/class/drm/card1/device/power_dpm_force_performance_level
```

Expected output:

```text
high
```

You can also check the service status:

```bash
systemctl status amd-vram-fix.service
```

Expected:

```text
Active: active (exited)
```

---

# KDE Plasma Recommendations

For maximum stability, I recommend disabling aggressive power-saving features.

Go to:

**System Settings → Power Management**

Recommended settings:

- Sleep after inactivity → Disabled
- Turn off screen → Never
- Automatic dimming → Disabled
- Suspend session → Disabled

---

# Things I Tried Before Finding This Fix

For anyone wondering:

No, I didn't immediately find this solution.

I spent way too much time trying:

- Different HDMI cables
- Different refresh rates
- KDE settings
- Wayland
- X11
- Mesa updates
- Kernel updates
- Fresh installs

before finally landing on this workaround.

---

# Troubleshooting

<details>
<summary><b>Service failed to start</b></summary>

Check service logs:

```bash
systemctl status amd-vram-fix.service
journalctl -u amd-vram-fix.service
```

</details>

<details>
<summary><b>Permission denied error</b></summary>

Ensure the script is executable:

```bash
sudo chmod +x /usr/local/bin/amd-vram-fix.sh
```

</details>

<details>
<summary><b>Still getting black screens?</b></summary>

Try:

- Updating Mesa
- Updating your kernel
- Testing both Wayland and X11
- Trying a different HDMI cable
- Trying DisplayPort
- Verifying the service is active

</details>

---

# Removing the Fix

Disable and remove the service:

```bash
sudo systemctl disable --now amd-vram-fix.service

sudo rm /etc/systemd/system/amd-vram-fix.service

sudo rm /usr/local/bin/amd-vram-fix.sh
```

Remove:

```text
amdgpu.runpm=0
```

from:

```text
/etc/default/grub
```

Then regenerate GRUB and reboot.

---

# Final Notes

I'm not claiming this is the root cause.

I'm not claiming this will fix every AMD card.

I'm just documenting the one thing that finally stopped my RX 6500 XT from black-screening every time I tried to use my monitor at 144Hz on Linux.

If this saved you from reinstalling your distro for the fifth time, consider starring the repo.

Good luck.
