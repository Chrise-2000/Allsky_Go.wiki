<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <title>Raspberry Pi Boot Configuration</title>
</head>
<body>
  <h2>RASPBERRY PI BOOT CONFIGURATION</h2>

  <h3>🎯 Optimising Raspberry Pi Boot Configuration for Minimal Power Consumption</h3>

  <p>Modify the boot configuration with the following command:</p>
  <pre><code>sudo nano /boot/firmware/config.txt</code></pre>

  <p>Add the following lines:</p>
  <ul>
    <li><code>dtoverlay=pwm-2chan</code> – Enables dual-channel PWM for driving a buzzer.</li>
    <li><code>hdmi_blanking=2</code> – Disables HDMI output, ideal for headless setups.</li>
    <li><code>dtoverlay=disable-bt</code> – Disables onboard Bluetooth to reduce power usage.</li>
    <li><code>dtparam=audio=off</code> – Turns off the onboard sound system to save resources.</li>
    <li><strong>Disable ACT LED (green)</strong>
      <ul>
        <li><code>dtparam=act_led_trigger=none</code></li>
        <li><code>dtparam=act_led_activelow=off</code></li>
      </ul>
    </li>
    <li><strong>Disable PWR LED (red)</strong>
      <ul>
        <li><code>dtparam=pwr_led_trigger=default-on</code></li>
        <li><code>dtparam=pwr_led_activelow=off</code></li>
      </ul>
    </li>
  </ul>

  <p>This setup helps minimize light pollution—essential for clean night sky imaging—and reduces battery drain.</p>
  <p><strong>To Exit:</strong> Press <code>Ctrl + X</code>, then <code>Y</code> to save changes.</p>

  <h3>📋 Sample config.txt After Modification</h3>
  <pre><code>#ALLSKY:Enable pwm for Buzzer
dtoverlay=pwm-2chan

#ALLSKY:Disable HDMI Output
hdmi_blanking=2

#ALLSKY Disable bluetooth
dtoverlay=disable-bt

#ALLSKY Disable audio (loads snd_bcm2835) - ALLSKY:Changed to off
dtparam=audio=off

# Disable ACT LED (green)
dtparam=act_led_trigger=none
dtparam=act_led_activelow=off

# Disable PWR LED (red)
dtparam=pwr_led_trigger=default-on
dtparam=pwr_led_activelow=off
</code></pre>
</body>
</html>