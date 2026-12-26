<div align="center">

# All-Ways

**A small robot that drives a route first and marks where a wheelchair would get stuck.**

![Board](https://img.shields.io/badge/board-Raspberry_Pi_4B-C51A4A?style=flat-square&logo=raspberrypi&logoColor=white)
![Model](https://img.shields.io/badge/steering-PyTorch_CNN-EE4C2C?style=flat-square&logo=pytorch&logoColor=white)
![Sensors](https://img.shields.io/badge/sensors-3×_distance_+_tilt-3F74F2?style=flat-square)

[Project page](https://seoseohee.github.io/allways.html) · [한국어 README](README.ko.md)

<br>

<img src="assets/robot_check.gif" alt="Seen from above, the robot drives along a passage. It marks a wide part green, a tight part amber, and a narrow part, a steep ramp and steps red" width="860">

<sub>A made-up passage, judged by the real code in this repository. The dashed box is the width the code asks for.</sub>

</div>

## Why

A map app may say "five minutes on foot" for a route that a wheelchair cannot take. Width, slope and steps are missing from the map, so people find out only when they get there.

**For most robots, stopping is a safety feature. For All-Ways, it is the answer.** Where the robot has to stop or measures too little space, a wheelchair would be stuck too.

## What It Checks

| ↔️ Width | ⛰️ Slope | 🚧 In front |
|:---:|:---:|:---:|
| **900 mm** | **8%** | **30 cm** |
| Narrower is marked red, and up to 950 mm amber | Steeper is marked red | Steps or obstacles closer than this are marked red |

These are the default limits in the code. They are not yet tuned to real wheelchairs. If a sensor gives no valid reading, the spot is marked "check again" instead of passable. The sensors see up to 2 m. If nothing is within that range, the space counts as open and the value is shown as "2000+".

## How It Works

```mermaid
flowchart LR
    A["Drive<br/>camera and steering model,<br/>or by hand in the browser"] --> B["Measure<br/>left, right, front, tilt"] --> C["Judge<br/>pass, tight or blocked"] --> D["Record<br/>web dashboard and CSV"]
```

<div align="center">

<img src="assets/dashboard.png" alt="The results page of the dashboard: a coloured line of five measured points, counts per result, and a table with distances, width and slope" width="820">

<sub>The results page, with sample data. The interface is in Korean: green is passable, amber is tight, red is blocked, gray needs another check.</sub>

</div>

The dashboard runs on the robot. In the browser you can:

- watch the camera and the sensor values
- drive the robot, and save camera images with their steering angles
- train the steering model on those images, stop, and continue later
- record a run and download it as CSV

## The Robot

<div align="center">

<img src="assets/robot.jpg" alt="Render of the robot: a white round head with a camera in its blue crest, on a blue four-wheeled body" width="560">

<sub>The final design, as a 3D render.</sub>

</div>

| Part | Job |
|:---|:---|
| Raspberry Pi 4B | Runs driving, measuring and the model |
| 3 × VL53L0X distance sensors | Left and right for width, front for steps and obstacles |
| MPU-6050 | Slope |
| TCA9548A | Lets the three identical distance sensors share one connection |
| CSI camera | Input for the steering model |
| 4 × MG90S servos | Wheels. The robot turns by driving left and right at different speeds |

## Learning to Steer

A small network looks at the camera image (200 × 66 pixels) and outputs a steering angle. It copies how a person drove. Stopping is left to the distance sensors, not to the network.

First, we compared five ways to train such a network on a public simulator drive:

<div align="center">

<img src="assets/steering_models.png" alt="Steering error of five training recipes. In curves the error falls as steps are added; on straight road it rises" width="820">

</div>

**What helped in curves cost accuracy on straight road.** With side cameras and fewer straight-road images, the error in curves fell from 0.164 to 0.140, but the error on straight road rose. Looking only at the overall average would have been misleading: a car that never steers scores best there, because 312 of the 400 test images show a straight road.

<sub>Tested on recorded images, not by driving. The robot's own model is trained separately, on images from our track.</sub>

## Status

| Part | State |
|:---|:---|
| Width, slope and obstacle checks | Work, covered by the tests |
| Sensors, browser driving, image collection, training | In this repository |
| Self-driving with the trained model | `ar.py`, run on the robot itself. Press D to turn on the front sensor, and it stops when something is closer than 11 cm |
| Stopping by the 30 cm rule above | Used for marking only, not connected to the motors yet |
| Starting self-driving from the browser, detours, routes for each type of user | In [branches of the team repository](https://github.com/SMWUAllWays/allways-robot/branches), not merged yet |
| Accuracy on real routes | Not measured yet. Our targets are ±20 mm for width and ±2° for slope |

The robot does not know its position yet. The coloured line shows the order of the measurements, not a place on a map.

## Run It

**See the dashboard without a robot:**

```bash
python -m http.server 8000
# then open http://localhost:8000/webapp/?demo=1
```

**Run the tests:**

```bash
pip install pytest
python -m pytest
```

**On the robot,** after the setup in [`webapp/README.md`](webapp/README.md):

```bash
sudo -E env HEADLESS=1 .venv/bin/python -u robot/gi.py
# then open http://<robot address>:8080
```

> [!WARNING]
> Anyone on the same network can open this page and drive the robot. Use it only on a private Wi-Fi. For the first test, lift the wheels off the floor.

## Files

| Path | What it does |
|:---|:---|
| [`robot/width.py`](robot/width.py), [`imu.py`](robot/imu.py), [`safety.py`](robot/safety.py) | Judge width, slope and obstacles |
| [`robot/tca9548a_sensors.py`](robot/tca9548a_sensors.py) | Reads the four sensors ([wiring](docs/tca9548a.md)) |
| [`robot/gi.py`](robot/gi.py), [`robot/camera_web.py`](robot/camera_web.py) | Driving, image collection and the web server |
| [`dl.py`](dl.py), [`robot/dl_web.py`](robot/dl_web.py) | Train the steering model |
| [`ar.py`](ar.py) | Self-driving. Needs driver files from the car kit that are not included here |
| [`webapp/`](webapp) | The dashboard |
| `1차 모델.zip` | Code, results and one trained model of the comparison above |

The documents inside the folders are in Korean. `gi.py`, `dl.py` and `ar.py` are based on the car kit code by SAMPLE Electronics.

## Team

Built by four students in the course Machine Learning with Python, September to December 2026. This is seoseohee's fork of the [team repository](https://github.com/SMWUAllWays/allways-robot).

My part: the idea, building the robot, the steering model, and the final presentation.
