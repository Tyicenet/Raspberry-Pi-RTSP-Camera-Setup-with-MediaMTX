# Raspberry-Pi-RTSP-Camera-Setup-with-MediaMTX
This guide shows how to turn a Raspberry Pi (Zero 2W, Pi 4, etc.) into an RTSP streaming camera using MediaMTX. It outputs an RTSP stream you can plug into Home Assistant, VLC, or any NVR.
Sure — here’s the full Markdown content for the **Raspberry Pi RTSP Camera Setup**:

---

## 🔧 Requirements

* Raspberry Pi (64-bit Bookworm Lite image)
* Pi Camera Module (or compatible CSI/USB camera)
* Internet access (for initial setup)
* SSH access

---

## 📡 Home Assistant Setup (Optional)

To view the camera in Home Assistant:

1. Add the **Generic Camera Integration**
2. Use the following:

```
Stream Source URL: rtsp://<pi-ip>:8554/cam  
RTSP Protocol: TCP  
Authentication: None (unless configured)
```

---

## 🐧 Raspberry Pi Setup

### 1. Flash Bookworm Lite & Enable SSH

* Use Raspberry Pi Imager to flash 64-bit **Bookworm Lite**
* Add an empty file named `ssh` to the boot partition

### 2. SSH into the Pi

```bash
ssh pi@<pi-ip>
```

---

## 📦 Install MediaMTX & Dependencies

```bash
sudo apt update && sudo apt upgrade -y
sudo apt-get install libfreetype6 libcamera0 rpicam-apps
wget https://github.com/bluenviron/mediamtx/releases/download/v1.11.3/mediamtx_v1.11.3_linux_arm64v8.tar.gz
tar xzvf mediamtx_v1.11.3_linux_arm64v8.tar.gz
```

---

## ⚙️ Configure MediaMTX

Edit the configuration file:

```bash
nano mediamtx.yml
```

Replace the bottom `paths:` section with:

```yaml
paths:
  cam:
    source: rpiCamera
    rpiCameraWidth: 1280
    rpiCameraHeight: 720
    rpiCameraVFlip: true
    rpiCameraHFlip: true
    rpiCameraBitrate: 1500000
  all_others:
```

---

## 📁 Move MediaMTX & Set Up as a Service

```bash
sudo mkdir /opt/mediamtx
sudo cp mediamtx /opt/mediamtx/
sudo cp mediamtx.yml /opt/mediamtx/
```

---

## 🔁 Create systemd Service

```bash
sudo nano /etc/systemd/system/mediamtx.service
```

Paste:

```ini
[Unit]
Wants=network.target

[Service]
ExecStart=/opt/mediamtx/mediamtx /opt/mediamtx/mediamtx.yml

[Install]
WantedBy=multi-user.target
```

---

## ▶️ Start the Service

```bash
sudo systemctl daemon-reload
sudo systemctl enable --now mediamtx
```

---

## ✅ Verify

Check if the service is running:

```bash
sudo systemctl status mediamtx
```

### Test RTSP Stream

* **Web browser:** `http://<pi-ip>:8889/cam/`
* **VLC:** `rtsp://<pi-ip>:8554/cam`

---

## 🔄 Reboot & Auto-Start

```bash
sudo reboot
```

Once rebooted, the stream should come back online automatically.

---

## 📝 Notes

* Bitrate and resolution can be adjusted in the `mediamtx.yml` config
* Works well with Pi Zero 2W for low power setups
* Can be integrated into NVR or cloud pipelines via RTSP


