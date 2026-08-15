# AMD Radeon HDMI Black Screen Fix (Linux)

Fix random black screens, display freezes, and monitor signal loss when using high refresh rate monitors over HDMI on Linux with certain AMD Radeon GPUs.

![Linux](https://img.shields.io/badge/Linux-Tested-success)
![AMDGPU](https://img.shields.io/badge/Driver-amdgpu-red)
![RX6500XT](https://img.shields.io/badge/Tested-RX%206500%20XT-blue)
![License](https://img.shields.io/badge/License-MIT-green)

---

## The Problem

I spent several days trying to figure out why my monitor would randomly black screen whenever I used refresh rates above 100Hz on Linux.

At first I thought it was:

- A bad HDMI cable
- KDE Plasma
- Wayland
- X11
- Mesa drivers
- My monitor

Turns out none of those were the problem.

What made the issue even more confusing was that:

✅ Windows worked perfectly

✅ DisplayPort worked perfectly

❌ Linux over HDMI did not

Whenever I used HDMI at 120Hz or 144Hz, I would eventually experience:

- Black screens
- Monitor signal loss
- Desktop freezes
- Random display dropouts

After a lot of testing, I found that forcing the AMD GPU into a higher performance state completely solved the issue on my system.

For anyone wondering, no, reinstalling Linux multiple times did not fix it either.

---

## My Hardware

| Component | Model |
|------------|---------|
| GPU | AMD Radeon RX 6500 XT |
| CPU | AMD Ryzen 5 5500 |
| Distribution | CachyOS |
| Desktop Environment | KDE Plasma |
| Monitor | Acer KA242Y |
| Connection | HDMI |
| Refresh Rate | 144Hz |

---

## Important

> [!NOTE]
> This issue only occurred for me while using HDMI.

> [!TIP]
> If your monitor supports DisplayPort, try using DisplayPort first before applying this workaround.

> [!WARNING]
> This workaround increases GPU power usage by forcing a higher performance state.

---

## The Fix

After a lot of testing, the workaround that solved the issue for me was forcing the AMD GPU to stay in a higher performance state instead of allowing aggressive VRAM power-state changes.

The fix consists of:

- A small startup script
- A systemd service that runs automatically at boot
- A kernel parameter to disable aggressive runtime power management

Since applying these changes, my RX 6500 XT has been stable at 144Hz over HDMI on Linux.

If you're experiencing the same symptoms, it's worth trying.

---

## Results

| Refresh Rate | Before Fix | After Fix |
|--------------|------------|------------|
| 60Hz | ✅ Stable | ✅ Stable |
| 75Hz | ✅ Stable | ✅ Stable |
| 100Hz | ⚠ Mostly Stable | ✅ Stable |
| 120Hz | ❌ Black Screens | ✅ Stable |
| 144Hz | ❌ Black Screens | ✅ Stable |

---

## Symptoms

You may be affected if:

- Linux works at 60Hz
- Linux works at 75Hz
- Linux mostly works at 100Hz
- Linux becomes unstable at 120Hz or 144Hz
- Windows works perfectly
- DisplayPort works perfectly
- HDMI causes black screens

If that sounds familiar, this workaround may help.

---

# Installation

## Step 1 — Create the VRAM Fix Script

Open a terminal and run:

```bash
sudo nano /usr/local/bin/amd-vram-fix.sh
```

Copy and paste the following:

```bash
#!/bin/sh
# Force dedicated AMD GPU memory clock high to prevent HDMI display dropouts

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
Description=Fix AMD HDMI Black Screens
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

Regenerate GRUB.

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

Check that the service started successfully:

```bash
systemctl status amd-vram-fix.service
```

Expected output should contain:

```text
Active: active (exited)
```

---

# KDE Plasma Recommendations

For maximum stability, I recommend disabling aggressive power-saving features.

Open:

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
- Fresh Linux installations

before finally landing on this workaround.

---

# Troubleshooting

<details>
<summary><b>Service failed to start</b></summary>

Check the logs:

```bash
systemctl status amd-vram-fix.service
journalctl -u amd-vram-fix.service
```

</details>

<details>
<summary><b>Permission denied error</b></summary>

Make sure the script is executable:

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
- Using DisplayPort if available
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

I'm not claiming this is the root cause nor it will fix every amd card.

I'm simply documenting the one thing that finally stopped my RX 6500 XT from black-screening whenever I tried to use 144Hz over HDMI on Linux.

Good luck.

---

## License

MIT License
