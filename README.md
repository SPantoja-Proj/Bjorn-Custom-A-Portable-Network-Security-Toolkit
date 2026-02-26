# Bjorn – Easy-to-Build Portable Hacking Tool

Bjorn is a compact, Raspberry Pi–based penetration testing device inspired by The Cyber Mentor’s walkthrough.  
This README summarizes the build process, required components, and setup steps demonstrated in the video.

---

## 📦 Hardware Requirements
- Raspberry Pi Zero 2 WH (recommended) or Pi Zero WH  
- MicroSD card (16GB or larger)  
- USB OTG adapter or USB hat  
- Small touchscreen or e‑ink display (optional)(what i use)  
- 3D‑printed case (Bjorn enclosure)  
- Portable power bank or LiPo battery  
- Micro USB cable  
- Keyboard/mouse for initial setup (optional)

---

## 🛠️ Software Requirements
- Raspberry Pi OS Lite  
- SSH enabled via `ssh` file on boot partition  
- Wi‑Fi preconfigured via `wpa_supplicant.conf`  


---

## 🚀 Setup Steps

### 1. Flash the OS
1. Download Raspberry Pi OS Lite.  
2. Flash using Raspberry Pi Imager or Balena Etcher.  
3. Add an empty file named `ssh` to the boot partition.  
4. Add your Wi‑Fi config to `wpa_supplicant.conf`.

### 2. First Boot & Access
- Insert the SD card into the Pi.  
- Power it on.  
- SSH into the device:
  ```bash
  ssh pi@raspberrypi.local
  ```

  ### 3. Update & Install Tools
  ```bash
  sudo apt update && sudo apt upgrade -y
  sudo apt install nmap aircrack-ng bettercap hcxdumptool git python3-pip -y
  ```


