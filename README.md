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

 Windows worked perfectly

 DisplayPort worked perfectly

 Linux over HDMI did not

Whenever I used HDMI at 120Hz or 144Hz, I would eventually experience:

- Black screens
- Monitor signal loss
- Desktop freezes
- Random display dropouts

After a lot of testing, I found that forcing the AMD GPU into a higher performance state completely solved the issue on my system.

---

## My Hardware

| Component | Model |
|------------|---------|
| GPU | AMD Radeon RX 6500 XT |
| CPU | AMD Ryzen 5 5500 |
| Distribution | CachyOS |
| Desktop | KDE Plasma |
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
