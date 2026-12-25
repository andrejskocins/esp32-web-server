# ESP32 web server

A small MicroPython web server for the ESP32. The board opens its own Wi-Fi network and serves a page with live pin and sensor readings.

DTU coursework, 2025, based on our [group repository](https://github.com/RKrauja/Assignment_four).

| File | What it does |
|---|---|
| `scan.py` | Lists the devices on the I2C bus |
| `server.py` | Serves a table of pin values |
| `Task_two.py` | Adds a temperature sensor, a button and a potentiometer |

## Run it

1. Set your own network name and password in the `ap.config(...)` lines.
2. Copy the file you want to the board as `main.py` and restart it.
3. Join the board's Wi-Fi network and open http://192.168.4.1/.

There is also a [simulated board](https://andrejskocins.github.io/portfolio/#esp32) in my portfolio.
