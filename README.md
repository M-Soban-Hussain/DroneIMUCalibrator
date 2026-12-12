# Drone IMU Calibrator

### A tiny flight-test lab for the sensors that keep your drone pointed the right way.

My drone sometimes drifted left and reported trouble too late. I wanted a clearer way to compare the flight controller’s MPU6050 readings with a phone IMU, so I built this live calibration bench. The plots do the detective work; the drone still does the flying.

Drone IMU Calibrator is a Windows desktop tool that compares six-axis IMU readings from an STM32 flight controller and the Phyphox app on a phone. It displays live values, plots both devices, calculates differences, and runs a guided calibration routine that suggests axis mapping, signs, scale, and bias values.

> The app analyzes sensor data. It does not change firmware, write calibration values to the STM32, or make flight decisions.

## Download the ready-to-run application

Release **Version 1.0** includes one Windows executable: [`DroneIMUCalibrator.exe`](https://github.com/M-Soban-Hussain/DroneIMUCalibrator/releases/download/v1.0/DroneIMUCalibrator.exe).

- [Open the Version 1.0 release page](https://github.com/M-Soban-Hussain/DroneIMUCalibrator/releases/tag/v1.0).
- File size: about 129.6 MB. It bundles the Python application and GUI/plotting dependencies.
- The release is a Windows GUI build. You do not need to install Python to run this executable.
- The app still needs a connected STM32 and a reachable Phyphox experiment to show live comparison data.
- SHA-256: `795a2e64060a87d30cf6264364fbdd184e2de9a6df68550fe373ae3c7d278c1f`.

To check the downloaded file in PowerShell:

```powershell
Get-FileHash .\DroneIMUCalibrator.exe -Algorithm SHA256
```

## What it does

- Detects an STM32 USB CDC serial port by searching device descriptions for STM32, Virtual COM, or CDC.
- Scans the computer’s local IPv4 `/24` subnet for a Phyphox service on port 8080.
- Reads accelerometer and gyroscope values for X, Y, and Z from both devices.
- Shows live readings, absolute per-axis differences, and a percentage difference.
- Plots separate live charts for STM32 acceleration, phone acceleration, STM32 gyroscope, and phone gyroscope.
- Displays measured sample rates and a summary mean absolute error for acceleration and gyroscope.
- Offers a two-stage calibration wizard: move and rotate the assembly, then place it flat and still.
- Estimates axis correspondence, sign, scale, and bias from the captured samples.
- Shows the resulting calibration data as JSON, with a button to copy it.
- Lets you pause live display updates and switch live plotting off.

## How the comparison works

Live values start at zero until data arrives. Once connected, the GUI compares each same-named axis directly:

- `Difference = abs(STM32 value - phone value)`.
- If the phone reading magnitude is above `0.05`, percentage difference is relative to that phone reading.
- Near zero, percentage difference uses a reference full-scale range to avoid enormous percentages from tiny denominators.
- The fallback assumes an accelerometer range of ±2 g (`19.62 m/s²`) and a gyroscope range of ±250 degrees/s (`4.36 rad/s`).
- Acceleration and gyro summary errors are means of the three absolute axis differences.

The live table does not apply the axis mapping, sign, bias, or scale inferred by the calibration wizard. Those appear as suggested values in the results dialog. Review them and decide how to apply them in your own firmware.

The live status color is based on mean absolute acceleration error: below `0.10 m/s²` is shown as Excellent, below `0.30 m/s²` as Good, and higher values as Needs Calibration. Gyroscope error is displayed separately.

Percent difference and the status light are comparison aids, not certified accuracy measurements. Sensor ranges, mounting orientation, noise, timing, and firmware filtering all affect the result.

## Prepare the hardware and Phyphox

### STM32 flight controller

1. Connect the flight controller to the PC over USB as a serial/USB CDC device.
2. Stream one newline-terminated CSV row containing exactly six numeric values, in this order:

```text
Ax,Ay,Az,Gx,Gy,Gz
```

3. The app opens the detected port at `115200` baud and reads the six values from each row.
4. Match units before comparing. The app does not convert units for you.

Use accelerometer values in `m/s²` and gyroscope values in `rad/s` on the STM32 side, matching Phyphox. If your firmware currently sends acceleration in g and angular speed in degrees per second, convert before sending:

```text
acceleration in m/s² = acceleration in g × 9.80665
angular speed in rad/s = angular speed in degrees/s × 0.017453293
```

Do not convert a value twice. Keep the X, Y, and Z axis directions consistent with the way you mount the phone and flight controller.

### Phone running Phyphox

1. Install and open Phyphox on the phone.
2. Use an experiment that exposes accelerometer and gyroscope buffers named `accX`, `accY`, `accZ`, `gyrX`, `gyrY`, and `gyrZ`.
3. Enable remote access for that experiment and start its measurement.
4. Connect the phone and PC to the same local network, or use a phone hotspot that allows both devices to communicate.
5. In the desktop app, click **Scan Network**. The app looks for a service responding at `/config` on port `8080`, then reads the six sensor buffers.

The scan checks addresses on the local `/24` subnet inferred from the computer’s IPv4 address. Guest Wi-Fi, client isolation, VPNs, multiple network adapters, or a different subnet mask can prevent discovery. The current GUI has automatic network scanning; it does not include a manual IP-entry field.

## Guided calibration

Connect both devices and confirm their live values are changing before starting. Follow the on-screen prompts:

1. **Dynamic motion:** wave and rotate the phone and drone setup through varied orientations. The program records 250 paired samples at about 20 ms intervals.
2. **Static baseline:** place the setup flat and keep it still while another 250 paired samples are collected.
3. **Review:** the wizard compares correlated motion to estimate axis mapping and sign, then estimates scale and static bias.
4. **Apply manually:** the results dialog displays JSON values and lets you copy them. The tool does not write them to your flight controller or edit your firmware.

The correlation mapping is estimated separately for each STM32 axis. It may select the same phone axis more than once. Treat the output as a calibration aid: verify axes, signs, units, and sensor configuration before using the numbers.

## Run from source

### Requirements

- Windows 10 or 11.
- Python 3.11 (64-bit) and the `py` launcher.
- STM32 firmware streaming the six values described above.
- A phone with Phyphox remote access enabled, on a network reachable by the PC.

The source uses **PyQt6** for the GUI, plus NumPy and Matplotlib for analysis and plots, PySerial for the STM32 link, and Requests for Phyphox. The desktop GUI uses PyQt6 and connects to Phyphox, the mobile sensor app, over your local network.

### Install and launch

Open PowerShell in the cloned repository:

```powershell
git clone https://github.com/M-Soban-Hussain/DroneIMUCalibrator.git
cd DroneIMUCalibrator
py -3.11 -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
python DroneIMUCalibrator.py
```

Python packages are installed in `.venv`; activate that environment again in a new PowerShell window before running the source.

## Build the Windows executable

The checked-in `DroneIMUCalibrator.spec` configures a one-file, windowed PyInstaller build and collects the Matplotlib and PyQt6 files it needs. From the activated environment:

```powershell
python -m pip install pyinstaller
python -m PyInstaller --noconfirm --clean DroneIMUCalibrator.spec
```

The executable is written to `dist\DroneIMUCalibrator.exe`. The spec already includes the Matplotlib and PyQt6 collection rules; no duplicate `--collect-all` flags are needed.

## Repository files

| File | Purpose |
| --- | --- |
| `DroneIMUCalibrator.py` | Main PyQt6 application, data collection, live comparison, plots, and calibration wizard |
| `DroneIMUCalibrator.spec` | PyInstaller one-file/windowed build configuration |
| `requirements.txt` | Python packages for the source application |
| `app.py` | Earlier terminal prototype that compares printed STM32 and Phyphox readings |
| `serial_reader.py` | Earlier STM32 serial-reading prototype |
| `phyphox_reader.py` | Earlier Phyphox network-reading prototype |

The three small reader scripts are earlier development tools. The GUI application is `DroneIMUCalibrator.py`.

## Troubleshooting

### STM32 shows Not Found

Check the USB cable and Windows Device Manager. Confirm the device appears as a USB CDC/Virtual COM port. Close other serial monitor programs that may already have opened the port, then click **Auto Detect** again.

### Phyphox shows Not Found

Start the Phyphox experiment and enable remote access. Confirm the phone and PC can reach each other on the same local network. If the app cannot find the phone, check the phone’s remote-access URL and whether the network blocks device-to-device traffic.

### Values stay at zero or never update

Check both connection indicators. Confirm the STM32 sends six comma-separated numeric values in the correct order, with a newline at the end of each row. Confirm Phyphox exposes all six expected buffer names and that its measurement is running.

### Differences look unexpectedly large

Check units first: accelerometer values must use `m/s²`, and gyroscope values must use `rad/s`. Then check axis orientation, sign, mounting, and whether the firmware applies filtering that differs from the phone.

### Calibration output looks odd

Move through varied orientations during the dynamic step, then keep the setup still and flat during the static step. Make sure both streams are live and use matching units. The tool estimates correction values; it does not automatically change the sensor or firmware.

## Scope and safety

This is a bench comparison and calibration aid, not a flight controller, flight stabilizer, or safety certification tool. Validate any firmware changes on the bench and follow your normal safe testing process before flying.

Sensor measurements stay on the local PC, STM32 serial connection, and Phyphox device over the local network. The application code requests sensor data from the phone’s local HTTP endpoint; it does not need a cloud service.