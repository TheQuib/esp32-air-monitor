<p align="center">
  <img src="assets/screen-good.png" alt="Happy Cloud" width="300">
</p>

# ESP32 Air Monitor
Small desk air quality monitor. Shows estimated CO₂, temperature, humidify, and VOCs on a built-in screen. Features a cloud mascot whose face changes based on the air's quality.

Works as a standalone device, with optional Wi-Fi, a web page, and Home Assistnat support.


## Repo Contents
| Path             | Use                     |
|------------------|-------------------------|
| air-monitor.yaml | ESPHome config          |
| assets/          | This repo's assets      |
| case/            | 3D printable case files |
| guide/           | Printable mini guide    |


## Parts List
| Part                           | Notes                                   |
|--------------------------------|-----------------------------------------|
| LilyGO T-Display-S3            | Non-touch version                       |
| ENS160+AHT21 sensor module     | I2C, 3.3V                               |
| 3 short wires                  | Solid or stranded, ethernet cable works |
| USB-C cable and 5V USB charger | Any phone charger works                 |
| 3D printed case                | See `case/`                             |
| Screws                         | Standard M3x5mm                         |


## Wiring
![Wiring Guide](/assets/wire-map.png)

| T-Display-S3 | Sensor |
|--------------|--------|
| 3V           | 3V3    |
| GND          | GND    |
| GPIO43       | SDA    |
| GPIO44       | SCL    |

VIN, ADD, CS and INT on the sensor should be left alone. If the sensor isn't detected, tie CS to 3V3.


## Flash the firmware
Easiest way to flash ESP32 firmware is by using the ESPHome Device builder. You can either install it in Home Assistant, or use [ESPHome Web](https://web.esphome.io/).

The following assumes you have ESPHome installed:

1. Open ESPHome Device Builder
1. Create a new device
1. Choose ESP32-generic as your board
1. Replace the configuration with the contents of `air-monitor.yaml`
1. Add this line to your secrets (replacing the value with your own password):
 ```yaml
ota_password: "fun-password-here"
```
6. Change `greeting` at the top of the config to your name (optional)
1. Connect the board over USB-C and install. If it isn't detected, hold BOOT, tap RST, then release BOOT.
1. Check the logs for the I2C scan. The sensor should show `0x38` (AHT21) and `0x53` (ENS160). If the ENS160 shows `0x52`, change `ens160_address` and flash it again.

One configuration will work for every unit, but if it will continue to be managed by ESPHome, each unit should have its own.


## First-time run burn-in
On first-time boot:
- Leave the unit powered for 24 hours to calibrate properly.
- If it is unplugged within the first 24 hours, next boot starts over again.

## Using the device
### Buttons

| Button | Single click                              | Hold (3 seconds) |
|--------|-------------------------------------------|------------------|
| Top    | Next screen (skips the startup animation) | Flip the display |
| Button | Brightness (3 levels)                     | Wi-Fi on or off  |

Flipping the display also swaps button orientation. It's also available as the **Flip Display** switch on the web page and in Home Assistant.

### Screens
1. Air quality: CO₂, estimate and the cloud's mood
1. Temperature, humidity and VOCs
1. Wi-Fi status
4. Diagnostics: detected I2C devices, sensor status, uptime.

If the device loses power, it will show the last used screen.

### Air quality colors

| Color  | CO₂ (ppm)    |
|--------|--------------|
| Green  | Under 800    |
| Yellow | 800-1,199    |
| Red    | 1,200 and up |


## Wi-Fi (optional)
Wi-Fi is off by default.
1. Hold the bottom button for 3 seconds
1. Join the **Air Monitor Setup** network on a device
1. Let the captive portal open, follow the instructions to connect to your network.
    - If no page opens, go to `192.168.4.1`
1. The Wi-Fi screen shows the device's address. You can navigate to it in a web browser for live readings.

The setup network turns off after 15 minutes if setup isn't finished.


### Home Assistant
Once Wi-Fi is on and connected, the device appears as a discovered ESPHome device in **Settings > Devices & Services**. Select **Add**.

### Reset
Open the device's web page and select **Factory Reset**. This clears the Wi-Fi settings.


## Troubleshooting
| Screen shows                          | What to do                                                          |
|---------------------------------------|---------------------------------------------------------------------|
| "Sensor not found"                    | Chck wiring. The diagnostics creen lists detected I2C addresses.    |
| Diagnostics: I2C `none`               | SDA and SCL may be swapped, or a wire is loose.                     |
| Diagnostics: `0x38` `0x52`            | Set `ens160_address` in the air-monitor.yaml to `"0x52"`.           |
| "Sniffing the air..." for a long time | First power-on takes up to 1 hour. Leave it plugged in.             |
| Temperature reads high                | Increase the temperature offset.                                    |
| Top button changes brightness         | Hold that button for 3 seconds to flip, or toggle **Flip Display**. |


## Building the case
- Solder wires about 5" long to the display contacts.
- Place the display in the shell, USB port in first. The other side will drop into place.
- Pass the wires through the spacer, put the space in place.
  - The rectangle piece should sit on the opposite side of the USB-C port
- Solder the other side of the wires into the sensor.
- Compression-fit the sensor into the cap. Tolerances don't allow it to move once in.
- Push the case together, screw it together from the cap side.


## License
- Code and config: MIT
- Case filesa nd guide: [CC BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/)

The compiled firmware includes ESPHome, which is covered by its own licenses.