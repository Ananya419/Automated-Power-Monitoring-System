# Automated Power Monitoring System

A smart-room system that uses a camera and YOLOv3 to detect whether people are present, and switches room appliances on or off through an Arduino to cut wasted electricity.

**Won the Intra-Institutional Start-up Competition (2024).** Team project of 4; I owned the UI/UX and documentation. Team repository: [shri-ram07/Backend-Battalion](https://github.com/shri-ram07/Backend-Battalion)

## How it works
1. **Power Consumption Calculator:** enter how many fans, coolers, ACs and lights the room has. The app estimates hourly consumption from average ratings and shows a chart.
2. **Zone setup:** click corner points on the live camera feed to mark the room zones that each switch controls.
3. **Smart Room Monitoring:** every frame is passed through YOLOv3 (OpenCV DNN). People are detected with a 0.5 confidence threshold and non-maximum suppression. When a zone is empty, its appliances are switched off through the Arduino; when someone enters, they are switched back on.
4. The dashboard shows the live feed, the state of each switch, a manual override mode, and the estimated electricity saved.

## Tech
Python, OpenCV (DNN module), YOLOv3 (COCO), PyQt5, Matplotlib, Arduino via pyFirmata

## Files
| File | Purpose |
| :--- | :--- |
| `app.py` | Full application: calculator, zone setup, detection and Arduino control |
| `yolov3.cfg`, `yolov3.weights` | YOLOv3 model configuration and pretrained weights |
| `coco.names` | COCO class labels (class 0 is "person") |

## Run
1. Flash the **StandardFirmata** sketch onto an Arduino and connect it over USB, with relays or LEDs on digital pins 10 to 13.
2. `pip install opencv-python numpy PyQt5 pyfirmata matplotlib`
3. `python app.py` (the Arduino COM port is detected automatically on Windows)