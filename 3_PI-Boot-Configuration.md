# 🛠️ Raspberry Pi Boot Configuration

## 🎯 Optimising Raspberry Pi Boot Setup for Minimal Power Consumption

To modify your Raspberry Pi's boot configuration, run the following command:

```bash
sudo nano /boot/firmware/config.txt

dtoverlay=pwm-2chan
# Enables dual-channel PWM (Pulse Width Modulation), used to drive the buzzer.

hdmi_blanking=2
# Disables HDMI output, preventing unnecessary power usage if no display is connected.
# Perfect for off-grid or headless operation.

dtoverlay=disable-bt
# Disables onboard Bluetooth, freeing system resources and reducing power draw.
# Smart move if you don’t need wireless peripherals.

dtparam=audio=off
# Turns off the onboard sound system, specifically the snd_bcm2835 driver.
# Prevents the audio hardware from loading—saving resources.

# Disable ACT LED (green)
dtparam=act_led_trigger=none
dtparam=act_led_activelow=off

# Disable PWR LED (red)
dtparam=pwr_led_trigger=default-on
dtparam=pwr_led_activelow=off

