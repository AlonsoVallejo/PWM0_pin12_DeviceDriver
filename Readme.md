# PWM Linux Device Driver for Raspberry Pi 5

This project demonstrates how to create and use a kernel module to control PWM0 via GPIO12 on the Raspberry Pi 5.  
It includes kernel module development, device tree overlay setup, and user-space applications to manipulate PWM functionality.

---

## Overview

**Objective:**  
Control PWM0 using GPIO12 on the Raspberry Pi 5.

**Key Components:**
- **Kernel module:** `ldd_pwm0.c` initializes PWM0 with a defined period and duty cycle. It creates a device file for user-space control.
- **Device tree overlay:** `pwm0-rb5-overlay.dts` enables PWM0 via GPIO12.
- **User-space application:**  
  - `app_fade_pwm0_devdrv.c`: Fades PWM0 by setting duty cycle values (0–100).
  - `app_fade_pwm0_sysyfs.c`: Controls PWM0 parameters through sysfs (see step 5).
- **Shell script:** `testSyspwm.sh` (adjust based on created pwmchip).

---

## Step-by-Step Guide

### 1. Compile All Required Files

Open a terminal in the project directory and run:

```bash
make
```

This will build:
- The kernel module (`ldd_pwm0.ko`)
- The user-space applications (`app_fade_pwm0_devdrv`, `app_fade_pwm0_sysyfs`)

To compile the device tree overlay:

```bash
make dto
```

### 2. Load the Device Tree Overlay

Add the compiled device tree overlay to the Raspberry Pi kernel:

```bash
sudo dtoverlay pwm0-rb5.dtbo
```

Verify the overlay is loaded:

```bash
dtoverlay -a | grep pwm
```

You should see:  
`* pwm0-rb5`

### 3. Load the Kernel Module

Insert the kernel module to initialize PWM0:

```bash
sudo insmod ldd_pwm0.ko
```

After loading, a platform file should be created in `/proc/device-tree/pwm0_pin12_led`.

### 4. Connect Your Hardware

- Connect an LED (with appropriate resistor) to GPIO12.
- Ensure correct polarity and current-limiting resistor to avoid damaging the LED or Pi.

### 5. Run the User-Space Application

To fade the LED using PWM:

```bash
sudo ./app_fade_pwm0_devdrv
```

This will gradually increase the duty cycle from 0 to 100, causing the LED to fade in and out.

### 6. Alternative: Control PWM via Sysfs

If you want to use sysfs instead of the device driver:

- Compile the sysfs application:

  ```bash
  make pwm0_app_sysfs
  ```

- Edit `/boot/firmware/config.txt` and add:

  ```
  dtoverlay=pwm,pin=12,func=4
  dtparam=audio=off
  ```

- Reboot the Raspberry Pi:

  ```bash
  sudo reboot
  ```

- Run the sysfs-based application:

  ```bash
  sudo ./app_fade_pwm0_sysyfs
  ```

- Adjust `testSyspwm.sh` and `app_fade_pwm0_sysyfs.c` based on the pwmchip generated after loading the overlay.

---

## Notes & Troubleshooting

- **Hardware:** Ensure GPIO12 is connected to an LED (with resistor) or oscilloscope for testing.
- **Permissions:** You may need `sudo` to access `/dev/ldd_pwm0_device`.
- **Testing:** Use `app_fade_pwm0_devdrv` for dynamic fading and `app_fade_pwm0_sysyfs` for direct parameter manipulation.
- **Safety:** Double-check connections and module functionality to prevent hardware issues.
- **Unloading:** To remove the kernel module, use:
  ```bash
  sudo rmmod ldd_pwm0
  ```
- **Overlay Removal:** To remove the overlay, reboot or use:
  ```bash
  sudo dtoverlay -r pwm0-rb5
  ```

---

## Summary

1. **Build everything:** `make`
2. **Load overlay:** `sudo dtoverlay pwm0-rb5.dtbo`
3. **Insert module:** `sudo insmod ldd_pwm0.ko`
4. **Connect LED to GPIO12**
5. **Run app:** `sudo ./app_fade_pwm0_devdrv`
6. **(Optional) Use sysfs:** Edit config, reboot, run sysfs app

For questions or troubleshooting, check kernel logs (`dmesg`) and ensure all
