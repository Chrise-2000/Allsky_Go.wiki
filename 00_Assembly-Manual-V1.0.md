# 📷 Assembly Manual v1.0 – July 2025

## 📑 Contents

- ⚙️ [3D Printed Design](#3d-printed-design--layout)
- 🔭 [Introducing the Allsky GO! Timelapse Camera](#introducing-the-allsky-go-timelapse-camera)
- ⚙️ [Scope of Development](#scope-of-development)
- ⚙️ [Features & Layout](#features--layout)
- 🔧 [Key Hardware Components](#key-hardware-components)
- 🔋 [Powerbank, Battery, Autonomy](#powerbank-battery-autonomy)
- 🛠️ [System Set-up](#system-set-up)
- 💻 [Software & Scripts](#software--scripts)
- 📋 [Allsky Settings](#allsky-settings)
- 📦 [Bill of Materials (Printed/Non-Printed)](#bill-of-materials)
- 🔗 [Resources & Links](#resources--links)
- 🧪 [Debugging and Trouble Shooting](#debugging-and-trouble-shooting)
- 🧰 [Assembly Instructions](#assembly)
- 🔣 [Scripts & Services](#scripts--services)
- 📐 [Annex & Technical Specs](#annex)

---

## ⚙️ 3D Printed Design & Layout

### 🔭 Introducing the Allsky GO! Timelapse Camera

Compact, smart, rugged and portable—built for dark sky adventures and backyard observatories alike.

---

## ⚙️ Scope of Development

- **Core System**: Allsky software + PI HQ/ZWO sensors  
- **Mobility**: 12-hour battery, USB charging, off-grid capable  
- **Environmental Awareness**: GPS, RTC, SHT sensors  
- **Connectivity**: USB, POE, WLAN, LAN

---

## ⚙️ Features & Layout

- Tub Design with Handle  
- USB-C Waterproof Charging  
- Smart Base with Buttons + Tripod Insert  
- Jack Port for External Sensor

---

## 🔧 Key Hardware Components

- Raspberry Pi 5  
- Powerbank 20,000mAh  
- ZWO/PI HQ sensors  
- RTC, GPS (GT-U7), Humidity Sensor  
- Piezo buzzer, Ethernet Pass-Thru

---

## 🔋 Powerbank, Battery, Autonomy

- **Recommended**: VRURC 20,000mAh  
- **Autonomy**: >12hrs continuous  
- **Charge Time**: ~8hrs via Fast USB-C  
- **Note**: Dew heaters or ZWO may reduce runtime

---

## 🛠️ System Set-up

One-button startup using RTC and GPS for auto-time + location sync. Updates Allsky coordinates and transitions between day/night modes. Sensors can trigger heating circuits for dew protection.

---

## 💻 Software & Scripts

- Base: Allsky Team Software  
- Custom Scripts: [GitHub – Chrise-2000/Allsky_Go](https://github.com/Chrise-2000/Allsky_Go/)  
- Functions: GPS, Buttons, Buzzer melodies, WPS join  
- Background Services: Button Monitor, Overlay Update

---

## 📋 Allsky Settings

### ☀️ Image Capture
- Save Day/Night Images: ✅  
- Auto Exposure: ✅  
- Max Exposure Duration: `30s`  

### 🌠 Startrail
- Threshold: `0.3`  
- Generation: ❌ Disabled

### 🌍 Web Upload
- Sync: ❌ Disabled (for off-grid)

---

## 📦 Bill of Materials

### 🔩 3D Printed Components

- Tub, Smart Base, Cradles  
- Ethernet Caps + Seals  
- Tripod Feet, Dome Mount

### 🔧 Non-Printed Components

- Raspberry Pi 5  
- HQ Camera + Cable  
- CS Lens 2.5–2.8mm  
- Dome, USB-C Passthru, RTC Battery  
- Jack Port, Switches, SHT Sensor

---

## 🔗 Resources & Links

- [Printables – ChrisE](https://www.printables.com/user/Chrise-2000)  
- [GitHub – Allsky_Go](https://github.com/Chrise-2000/Allsky_Go/)  
- [Allsky Team GitHub](https://github.com/thomasjacquin/allsky)

---

## 🧪 Debugging and Trouble Shooting

- **USB charging causes shutdown**: Don’t hot swap  
- **False Fix or No Fix**: Check GPS visibility  
- **Scripts fail**: Verify Pi5 compatibility  
- **Check logs**: `journalctl -u [service]`  
- **Resource monitor**: `htop`

---

## 🧰 Assembly

### 🛠 Dome & Camera Mounting

- Secure with M3/M2 screws  
- Use seals for rainproofing  
- Clean 3D parts, press-fit inserts

### 🧱 Base Installation

- GPS Pocket, Wiring Harness  
- Piezo Buzzer Mount  
- Cradle locking screw  
- Tub and cable connection

### 🔥 Dew Heating (Optional)

- 4× 100 Ohm Resistors  
- GPIO jumper wires + USB cut cable  
- Parallel wiring: 5V / 1A

---

## 🔣 Scripts & Services

### Step 1: Load Scripts

```bash
mkdir /home/pi/scripts
cd /home/pi/scripts
nano button_script.py  # Paste, then Ctrl+O → Ctrl+X to save