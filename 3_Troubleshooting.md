## 🧪 Debugging and Troubleshooting

### 🔌 Raspberry Shuts Down When Charging the Powerbank

When connecting an external cable to the USB-C port, the powerbank interrupts supply to the Raspberry Pi—causing a shutdown.  
- USB-C on the powerbank is **not hot-swappable**.  
- ⚠️ Always **shut down the Pi before charging** the powerbank.  
- Although it can charge while powering the Pi, this is **not recommended** and may shorten battery life.

---

### 🧰 Functions Within Scripts Do Not Work

Scripts developed specifically for Raspberry Pi 5 may experience issues on earlier hardware or incompatible OS versions:  
- Hardware changes can impact **GPIO mapping** or **overlay handling**.  
- Ensure your system matches the script’s intended configuration.

---

### ⚡ Power Button Light Does Not Turn On

Likely caused by a **fully discharged powerbank (0%)**.  
- Recharge the powerbank before use.

---

### 🛰️ No Fix Showing in Overlay

Make sure your camera has **direct sky exposure on all four sides**:  
- Nearby buildings, trees, or obstructions may block satellite visibility.  
- The GPS service will continue trying to obtain a reliable fix.

---

### 🚫 False Fix Showing in Overlay

The GT-U7 GPS module may report a false fix:  
- Coordinates show as **0.0 or negative altitude**, though it claims connection.  
- The GPS service will persist until a valid fix is achieved.

---

### 📋 Service Debug Commands

- View service logs:
  ```bash
  journalctl -u [SERVICE NAME]