# Multicopter Flight Controller

An open-source, Arduino-based flight controller for a quadcopter, inspired by J. Brokking's YMFC-AL design.

## Features
- Flight stabilization using an MPU6050 gyro/accelerometer
- PID control for roll, pitch and yaw, with auto-level mode
- Guided setup for the receiver and gyro orientation
- ESC calibration and motor/vibration checks

## Project Structure
```
├── Setup/               # Step 1: detects the gyro, learns transmitter ranges, saves settings to EEPROM
├── ESC_Caliberation/    # Step 2: calibrates ESCs and tests each motor
├── Flight_Controller/   # Step 3: the main flight program (PID gains at the top of the file)
├── Schematics.pdf       # Wiring diagram
├── LICENSE
└── README.md
```

## How to Use
1. Clone this repository.
2. Open the Arduino IDE.
3. Upload and run the sketches in order: `Setup`, then `ESC_Caliberation`, then `Flight_Controller`.
4. Use the serial monitor (57600 baud) to follow the setup and calibration steps.

**Safety:** always remove the propellers when testing on the bench.

## Credits
Special thanks to **J. Brokking** for his flight controller lessons and inspiration. This project is based on and uses code from his work. Check it out [here](https://www.youtube.com/@Joop_Brokking).

## License
This project is licensed under the MIT License. See the [LICENSE](LICENSE) file for details.
