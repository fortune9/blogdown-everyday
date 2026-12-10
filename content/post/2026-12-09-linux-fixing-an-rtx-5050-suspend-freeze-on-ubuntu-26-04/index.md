---
title: '[Linux] Fixing an RTX 5050 Suspend Freeze on Ubuntu 26.04'
author: Zhenguo Zhang
date: '2026-12-09'
slug: linux-fixing-an-rtx-5050-suspend-freeze-on-ubuntu-26-04
categories:
  - Linux
tags:
  - Ubuntu
  - NVIDIA
  - suspend
description: 'Diagnose an external-monitor resume freeze on an RTX 5050 laptop and enable NVIDIA kernel suspend notifiers on Ubuntu 26.04.'
featured_image: ''
images: []
comment: true
---

## Problem

A Lenovo LOQ 15AHP10 with an RTX 5050 froze when waking from suspend on Ubuntu 26.04 with an external monitor connected. Recovery required a hard power-off. NVIDIA kernel suspend notifiers were disabled, which may have contributed to the freeze.

## Check existing settings

```bash
cat /proc/driver/nvidia/version
uname -r
cat /sys/power/mem_sleep
grep -E 'UseKernelSuspendNotifiers|PreserveVideoMemoryAllocations|TemporaryFilePath' /proc/driver/nvidia/params
systemctl is-enabled nvidia-suspend.service nvidia-hibernate.service nvidia-resume.service
```

The laptop used NVIDIA 595.112.07 (open kernel module), kernel `7.0.0-44-generic`, and `[s2idle]`. The module reported `UseKernelSuspendNotifiers: 0`, `PreserveVideoMemoryAllocations: 1`, and `TemporaryFilePath: "/var"`. All three NVIDIA sleep services were enabled.

## Solution

Back up important files. Open a dedicated modprobe config file with `sudoedit /etc/modprobe.d/99-nvidia-suspend.conf` and add this line.

```text
options nvidia NVreg_UseKernelSuspendNotifiers=1
```

Rebuild the initramfs and reboot.

```bash
sudo update-initramfs -u && sudo reboot
```

After reboot, rerun the parameter check, confirm `UseKernelSuspendNotifiers: 1`, and test suspend and resume with the external monitor connected by running the commands in the previous section.

## Other considerations

- Keep the option in the dedicated file so driver updates can replace the package-managed config safely. Use `/proc/driver/nvidia/params` to inspect live values. No GRUB edit is needed.
- Check free space with `df -h /var` if the driver uses `/var` to save video memory.
- The open driver handles video memory preservation with kernel suspend notifiers enabled. NVIDIA documents the systemd units for the `/proc/driver/nvidia/suspend` interface. [NVIDIA power management guide](https://download.nvidia.com/XFree86/Linux-x86_64/595.112.07/README/powermanagement.html)
