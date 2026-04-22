```markdown
# WSL2 Ubuntu Environment Setup Notes

## 1. Base Environment

### Install Python Package Manager
```bash
sudo apt update
sudo apt install python3-pip -y
```

Install ESPHome CLI

```bash
pipx install esphome
```

Fix ESPHome Path Conflict

```bash
rm /home/zzzzffff/.local/bin/esphome
pipx install esphome --force
```

---

2. Docker Service Management

Docker does not auto-start in WSL2. Manual start required:

```bash
sudo service docker start
```

Verify service status:

```bash
sudo docker ps
```

---

3. Home Assistant Container Operations

Find Configuration Path

```bash
sudo docker inspect homeassistant | grep -A 5 Mounts
```

Output: /home/zzzzffff/homeassistant/config

Stop and Remove Old Container

```bash
sudo docker stop homeassistant
sudo docker rm homeassistant
```

Rebuild Container with Host Network Mode

```bash
sudo docker run -d \
  --name homeassistant \
  --restart=unless-stopped \
  --privileged \
  --network=host \
  -v /home/zzzzffff/homeassistant/config:/config \
  homeassistant/home-assistant:stable
```

View Container Logs

```bash
sudo docker logs homeassistant --tail 30
```

---

4. Docker Registry Mirrors

Due to Docker Hub access issues in certain regions, configure multiple mirrors:

```bash
sudo tee /etc/docker/daemon.json <<-'EOF'
{
  "registry-mirrors": [
    "https://registry.docker-cn.com",
    "https://hub-mirror.c.163.com",
    "https://docker.mirrors.ustc.edu.cn",
    "https://docker.1ms.run",
    "https://docker.xuanyuan.me"
  ]
}
EOF
```

Apply configuration:

```bash
sudo service docker restart
```

Verify mirrors:

```bash
sudo docker info | grep -A 5 "Registry Mirrors"
```

---

5. WSL2 Kernel Compilation (USB Serial Support)

WSL2 default kernel lacks USB serial drivers. Custom kernel required.

Install Build Dependencies

```bash
sudo apt install build-essential flex bison libssl-dev libelf-dev dwarves libncurses-dev -y
```

Clone Kernel Source (Gitee Mirror for Faster Download)

```bash
git clone --branch linux-msft-wsl-5.15.y --depth 1 https://gitee.com/mirrors/WSL2-Linux-Kernel.git
cd WSL2-Linux-Kernel
```

Configure Kernel Features

```bash
make menuconfig KCONFIG_CONFIG=Microsoft/config-wsl
```

Navigate to:

· Device Drivers → USB Support → USB Serial Converter support
· Enable:
  · USB CP210x family of UART Bridge Controllers
  · USB CH341 Single Port Serial Driver
  · USB FTDI Single Port Serial Driver

Compile Kernel

```bash
make KCONFIG_CONFIG=Microsoft/config-wsl -j$(nproc)
```

Deploy Custom Kernel

```bash
cp arch/x86/boot/bzImage /mnt/c/Users/MECHREVO/wsl_kernel
```

---

6. WSL2 Configuration File

Create .wslconfig in C:\Users\MECHREVO\ (Windows side):

```
[wsl2]
kernel = C:\\Users\\MECHREVO\\wsl_kernel
```

Important: Ensure file extension is .wslconfig not .wslconfig.txt.

Restart WSL2:

```powershell
wsl --shutdown
```

---

7. Serial Device Permissions

Add User to dialout Group

```bash
sudo usermod -a -G dialout $USER
```

Apply Group Changes

Restart WSL2 or use:

```bash
newgrp dialout
```

Set Device Permissions

```bash
sudo chmod 666 /dev/ttyACM0
```

---

8. USB Device Passthrough (Windows Side)

Install usbipd-win

Download and install from: https://github.com/dorssel/usbipd-win/releases

List USB Devices

```powershell
usbipd list
```

Bind and Attach Device

```powershell
usbipd bind --busid <BUSID>
usbipd attach --wsl --busid <BUSID>
```

---

9. ESPHome Device Logs

List Serial Devices

```bash
ls /dev/ttyACM* /dev/ttyUSB*
```

View Device Logs

```bash
esphome logs /dev/ttyACM0
```

Alternative: Use Web Tool

Navigate to https://web.esphome.io/ in Chrome/Edge, click Connect, select COM port.

---

10. Quick Recovery After Reboot

```bash
# Start Docker service
sudo service docker start

# Check Home Assistant container
sudo docker ps | grep homeassistant

# Start container if stopped
sudo docker start homeassistant
```

Optional: Create Alias for Convenience

```bash
echo "alias dstart='sudo service docker start && sudo docker start homeassistant'" >> ~/.bashrc
source ~/.bashrc
```

---

11. Troubleshooting Notes

Issue: No networks found in ESP32 logs

· Ensure router broadcasts 2.4GHz band (ESP32 does not support 5GHz)
· Disable "Smart Connect" / band steering on router
· Set WiFi mode to 802.11b/g/n, bandwidth 20MHz
· Test with mobile hotspot to isolate router compatibility

Issue: /dev/ttyACM0 disappears after device reset

· WSL2 USB passthrough is unstable; re-run usbipd attach --wsl --busid <BUSID>
· Alternatively, use ESPHome Web Tool on Windows host

Issue: Docker pull fails with 403 or 429

· Switch registry mirror or configure multiple mirrors as shown in Section 4
· If using proxy, configure Docker service proxy settings separately

---

Last updated: 2026-04-22

```
