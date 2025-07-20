# 🧠 SCRIPTS

## 🧰 Step 1: Loading Custom Scripts for Allsky GO via Terminal

To set up your Raspberry Pi for Allsky GO custom scripting:

### 📁 Create the scripts folder

```bash
mkdir /home/pi/scripts
cd /home/pi/scripts

## 📦 List of Scripts to Copy from GitHub

These scripts support core Allsky GO functions including GPS updates, button input, buzzer feedback, and WPS connectivity.

| Script Name         | Description                                          |
|---------------------|------------------------------------------------------|
| `button_a+b.py`     | Monitors and controls button press actions          |
| `update_gps.py`     | Monitors and updates overlay data (GPS + temperature) |
| `buzzer_melody_X.py`| Drives buzzer response on button press (7 variations) |
| `wps_connection.py` | Enables WPS guest connection after button press     |

> 🧪 Note: Connected hardware can be tested using Python script commands found in the `Test` folder.

---

## 📝 How to Create a Script File with Nano

1. Open a new file in nano (example shown for `button_script.py`):
   ```bash
   nano button_script.py
2. Copy script into nano
3. Save and Exit with Ctl-X + Y to save.