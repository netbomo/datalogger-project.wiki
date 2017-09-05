# Output data


## Wifi

### Firmware

The WiFi module is the HUZZAH ESP8266 board. Is connected to the Atmega 1284p on the USART 1.
To use the module you need to have the [emonESP](https://github.com/openenergymonitor/EmonESP "https://github.com/openenergymonitor/EmonESP") firmware on it. This permit to use the ESP 8266 as a serial to WiFi transmiter for emoncms.
If your module come without EmonESP, install it before to solder it.

[Adafruit Huzzah breakout board website.](https://learn.adafruit.com/adafruit-huzzah-esp8266-breakout/overview)

### Connexion

| Huzzah board | Usart to USB with cp2102 |
| ------------ | ------------ |
| V+           | +5V          |
| GND          | GND          |
| RX           | TX           |
| TX           | RX           |

### Test??