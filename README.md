<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/social_preview_dark.png" />
    <source media="(prefers-color-scheme: light)" srcset="docs/social_preview_light.png" />
    <img src="docs/social_preview_light.png" alt="NAO Ball Pickup" width="880" />
  </picture>
</p>

# NAO Ball Pickup

> Ball detection, head tracking, and a fixed-pose pickup motion for the SoftBank NAO 6 humanoid robot: HSV colour segmentation, proportional head control, and a 23-joint Choregraphe keyframe sequence.

[![Code: no licence](https://img.shields.io/badge/Code-no%20licence-1D4ED8?style=flat)](NOTICE) [![Files of 2026: MIT](https://img.shields.io/badge/Files%20of%202026-MIT-1D4ED8?style=flat)](LICENSES/MIT.txt) [![Status: Inactive](https://img.shields.io/badge/Status-Inactive-1D4ED8?style=flat)](https://www.repostatus.org/#inactive)

> **Archived.** A record of a completed student team project, kept for reference and not developed further. See [`SECURITY.md`](SECURITY.md) for scope and known limitations.

---

## Overview

This project implements a perception-action pipeline for the SoftBank NAO 6 humanoid robot: it detects a coloured ball on the ground, tracks it with head movements, and executes a full-body pickup motion. The system combines computer vision with proportional head control and a choreographed multi-joint animation on a 25-DOF bipedal platform. Its scope is deliberately narrow: the ball is hand-placed within a fixed reachable zone and the robot neither searches for nor walks towards it; the project report (co-authored coursework, not included in this archive) frames the outcome as a working but limited first attempt.

The vision pipeline operates on VGA frames (640×480) streamed from the robot's bottom camera via the NAOqi SDK [3]. Each frame undergoes Gaussian blur, BGR-to-HSV conversion [2], [6], `inRange` thresholding, and morphological filtering (erosion + dilation) to isolate the target ball. Contour extraction followed by minimum-enclosing-circle computation yields the ball's pixel-space position and apparent radius. A proportional feedback term then drives the head yaw and pitch angles and is meant to centre the ball in the field of view.

Once the ball is centred and the head angles fall within fixed thresholds, an event-driven observer (`EventHook`) triggers a 9-keyframe pickup animation spanning 23 joints. The motion is interpolated via `ALMotion.angleInterpolation()`, after which the robot returns to a standing posture.

Because all image processing runs on a remote PC rather than on the robot, end-to-end throughput is bounded by the NAOqi image-transfer rate: the camera is subscribed at 30 fps, but the project report records a measured effective rate of roughly 1 fps over wireless and 2–4 fps over a wired link.

The sources are kept as they came from the project, with the edits listed in [`NOTICE`](NOTICE). They target Python 2.7 and the NAOqi SDK and carry the defects listed below, so they do not run unmodified; they are archived for reference rather than as a runnable package.

### Known defects

Each defect below was found by reading the sources as kept in this repository; they were not run for this archive, since running them would need a NAO robot and the NAOqi SDK.

- **Starting the robot fails.** `main.py` calls `Robot.start`, which passes `self.motion_speed` to `goToPosture`; no code sets `motion_speed`, so the call raises `AttributeError`.
- **The camera thread cannot unpack a frame.** `VideoStream.run` unpacks four values from `__getImage__`, which returns three, so the first frame raises `ValueError`.
- **The frame event passes one argument too many.** `VideoStream.run` fires `ImageEvent` with four arguments, and its handler `Recognition.checkBallInImage` takes three.
- **The PD controllers are never used.** `Recognition.__init__` builds `controller_x` and `controller_y`, and no code calls them; `followBall` applies its own proportional term.
- **The head turns away from the ball.** By the maker's convention for the joints, a positive `HeadYaw` turns the head to the left and a positive `HeadPitch` tilts it down [7]. `followBall` raises the yaw for a ball to the right of the centre and lowers the pitch for a ball below it, so both corrections move the ball further from the centre.
- **The log prints x as y.** `checkBallFound` prints the horizontal position under the label `y`.

## Context

| Dimension | Detail |
| :--- | :--- |
| **Institution** | TH Köln (Technische Hochschule Köln) |
| **Programme** | Computer Science & Engineering, M.Sc. |
| **Course** | Special Aspects of Mobile Autonomous Systems |
| **Semester** | Winter 2021/22 |
| **Type** | Team of two |

The project was carried out by a student team of two; Mert Torun, who keeps this archive, was one of them. The other member is not named here, because that is not for this archive to decide. A member who wants to be named, objects to the publication or wants a part removed can write to Mert Torun; the [Contact](https://mtorun0x7cd.com/contact) page of his website says how.

## Features

- **Threaded camera streaming**: A dedicated `VideoStream` thread subscribes to the NAOqi `ALVideoDevice` API at VGA resolution and a requested 30 fps, dispatching each frame as an event; both cameras are subscribed, but only the bottom camera's acquisition thread is started, since the reachable floor area lies outside the top camera's field of view
- **HSV colour-space ball detection**: Gaussian blur → HSV conversion → `inRange` thresholding → erosion/dilation → contour extraction → minimum-enclosing-circle computation, with committed thresholds (`HSV_MIN = (165, 130, 116)`, `HSV_MAX = (255, 255, 255)`) that admit only hue 165–179 on OpenCV's 0–179 scale, the red end of the spectrum, although the source names the target colour as orange
- **Proportional head tracking**: An inline proportional correction (`Δangle = 0.007 · pixel_error`) drives the head yaw and pitch and is meant to centre the ball on pixel coordinate `(320, 240)`, with a ±10 px dead zone per axis to suppress jitter
- **23-joint keyframe animation**: A 9-keyframe pickup sequence across both arms, both legs, and the hip joints, authored in Choregraphe's animation mode and interpolated via `angleInterpolation` for smooth full-body motion
- **Event-driven architecture**: An `EventHook` observer (with `+=` / `-=` syntax) decouples camera frames from detection (`ImageEvent`) and detection from the pickup trigger (`CanPickup`)
- **HSV calibration utility**: An interactive trackbar tool (`checkHSV.py`) for tuning colour thresholds on a live webcam or a static image in either RGB or HSV colour space
- **Threshold-gated pickup**: The pickup motion fires only when the ball's horizontal pixel position and the head yaw and pitch simultaneously fall within fixed threshold windows; the vertical-pixel check is computed for logging but excluded from the firing condition

## Architecture

The system follows a pipeline architecture with event-driven data flow between decoupled components:

```text
┌─────────────┐     ImageEvent      ┌─────────────────┐    followBall()    ┌───────────────┐
│ VideoStream │ ──────────────────► │   Recognition   │ ─────────────────► │ Head Tracking │
│  (Thread)   │      fire(...)      │  HSV + Contours │   setHeadAngle()   │ (P, Yaw/Pitch)│
└─────────────┘                     └────────┬────────┘                    └───────────────┘
       ▲                                     │
       │                                     │ CanPickup.fire()
       ▼                                     ▼
  NAOqi Camera                       ┌───────────────┐
  ALVideoDevice                      │     Robot     │
                                     │ initPickup()  │
                                     │ 23-joint, 9KF │
                                     └───────────────┘
```

### Signal Flow Diagram

```mermaid
%%{init: {'theme': 'base', 'themeVariables': { 'primaryColor': '#EFF6FF', 'edgeColor': '#2563EB', 'primaryBorderColor': '#2563EB', 'lineColor': '#2563EB', 'textColor': '#0F172A' }}}%%
graph LR
    Camera[NAO bottom camera] --> OpenCV[OpenCV circle detection]
    OpenCV --> Error[pixel-error computation]
    Error --> P[proportional correction]
    P --> JointCmds[head yaw/pitch commands]
    JointCmds -->|Actuation| Camera
```

### Component Breakdown

| Module | Responsibility |
| -------- | --------------- |
| `main.py` | Entry point: instantiates `Robot` and `Recognition`, starts the pipeline |
| `robot.py` | NAOqi proxy management, head angle control, 23-joint pickup keyframe sequence |
| `VideoStream.py` | Threaded camera subscription via `ALVideoDevice`, frame acquisition, event dispatch |
| `recognition.py` | HSV masking, contour detection, ball position extraction, proportional head tracking; the detection follows a public tutorial (see [`NOTICE`](NOTICE)) |
| `Controller.py` | Generic PD controller class with configurable gains and output clamping (see [Head Tracking](#head-tracking)) |
| `EventHook.py` | Observer pattern for decoupled event propagation (`+=` / `-=` syntax), taken from a public answer on Stack Overflow (see [`NOTICE`](NOTICE)) |
| `tools/checkHSV.py` | Standalone HSV/RGB calibration utility with OpenCV trackbars, adapted from the imutils range-detector (see [`NOTICE`](NOTICE)) |

### Head Tracking

Head tracking is meant to keep the detected ball centred on `(320, 240)` in the 640×480 VGA frame; the signs of the correction work against it (see [Known defects](#known-defects)). When the ball leaves the dead zone, `recognition.py::followBall` applies an inline proportional correction to the head angles:

- **Target**: ball centred on `(320, 240)`
- **Dead zone**: ±10 px on each axis, which suppresses jitter when the ball is approximately centred
- **Correction**: `Δyaw = 0.007 · (x − 320)`, `Δpitch = −0.007 · (y − 240)` (purely proportional, with no output clamping in the shipped path)
- **Update rate**: tied to the effective camera throughput (≈1–4 fps under the remote-processing setup, not the nominal 30 fps subscription)

A generic proportional-derivative controller [1] is provided separately in `Controller.py`:

$$u = K_p\,e + K_d\,(e_{t-1} - e_t)$$

Its derivative term is the reverse of the usual form, $K_d\,(e_t - e_{t-1})$, and would amplify a change of the error instead of damping it.

`Recognition.__init__` constructs two `PD` instances (`P = 0.005`, `D = 0`, output clamp `0.15`), and the project report describes the angle correction as PD control. In the committed source, however, those instances are not invoked by `followBall`, so the executed controller is the proportional term above (gain `0.007`); with `D = 0` the class would in any case reduce to proportional control.

### Keyframe Animation

The pickup motion is a 9-keyframe sequence across 23 joints (both arms, both legs, hip), authored in Choregraphe's animation mode [5] by recording intermediate poses and reading out their joint angles:

- **Timeline**: keyframes at `t = [4, 8, 12, 16, 20, 22, 26, 30, 34]` s (`angleInterpolation` takes its time list in seconds, so the sequence spans 34 s)
- **Joints**: `LHand`, `RHand`, `L/RAnklePitch`, `L/RAnkleRoll`, `L/RElbowRoll`, `L/RElbowYaw`, `L/RHipPitch`, `L/RHipRoll`, `LHipYawPitch`, `L/RKneePitch`, `L/RShoulderPitch`, `L/RShoulderRoll`, `L/RWristYaw`
- **Execution**: interpolated via `ALMotion.angleInterpolation()` [4]
- **Post-motion**: the robot transitions to a `Crouch` posture, then back to `Stand`

Design-time intermediate poses are tabulated in [the joint-positions reference](docs/Project_JointPositions%20-%20Project_JointPositions.pdf); the shipped keyframe arrays were further hand-tuned and diverge from it (the reference lists five poses to the code's nine, and several joints, including the hand open/close states, differ).

## Tech Stack

| Category | Technologies |
| ---------- | ------------- |
| Language | Python 2.7 |
| Vision | OpenCV 4.2.0, NumPy, Pillow, imutils |
| Robot SDK | NAOqi (`ALMotion`, `ALVideoDevice`, `ALRobotPosture`, `ALMemory`) |
| Motion authoring | Choregraphe (animation mode) |
| Robot | SoftBank NAO 6 |
| Control | Inline proportional head tracking; generic PD controller class |
| Pattern | Observer (`EventHook`) |

## Project Structure

```text
nao-ball-pickup/
├── src/
│   ├── main.py            # Entry point
│   ├── robot.py           # NAOqi proxy management and keyframe animation
│   ├── recognition.py     # HSV detection and proportional head tracking
│   ├── Controller.py      # Generic PD controller class
│   ├── EventHook.py       # Observer pattern implementation
│   ├── VideoStream.py     # Threaded camera stream
│   └── tools/
│       └── checkHSV.py    # HSV calibration utility
├── docs/
│   ├── social_preview.svg          # Repository header graphic (theme-adaptive)
│   ├── social_preview_light.png    # Header render (light theme)
│   ├── social_preview_dark.png     # Header render (dark theme)
│   ├── social_card.png             # Social-share card
│   ├── render.sh                   # SVG-to-PNG render script
│   └── Project_JointPositions*.pdf # Joint-position reference for keyframe design
├── .github/               # CI workflows, funding
├── CITATION.cff
├── CONTRIBUTING.md
├── LICENSES/
│   └── MIT.txt            # MIT License of the files written in 2026
├── NOTICE                 # Terms of each path, third-party code, edits
├── requirements.txt
├── SECURITY.md
└── README.md
```

(Repository dotfiles and tooling configuration are omitted from this view.)

## Getting Started

### Prerequisites

- A SoftBank NAO 6 robot accessible on the local network
- Python 2.7 with the NAOqi Python SDK installed ([pynaoqi installation guide](http://doc.aldebaran.com/2-8/dev/python/install_guide.html))
- OpenCV with Python bindings, plus NumPy, Pillow, and imutils

### Installation

```bash
pip install -r requirements.txt
```

The file pins versions with published vulnerabilities, critical ones among them; [`SECURITY.md`](SECURITY.md) counts them. Install them only in an isolated environment.

### Configuration

1. Set the robot IP address in `src/main.py`:

   ```python
   robot = Robot("<robot-ip>", 9559)
   ```

2. (Optional) Calibrate ball colour thresholds using the HSV tool:

   ```bash
   python src/tools/checkHSV.py -f HSV -w -p
   ```

   Then update `HSV_MIN` and `HSV_MAX` in `src/recognition.py`.

### Run

```bash
export PYTHONPATH=/path/to/pynaoqi-python2.7-<version>-linux64/lib/python2.7/site-packages:$PYTHONPATH
python src/main.py
```

These steps record the original invocation; the archived source does not run unmodified (see [Overview](#overview)).

## Documentation

| Document | Description |
| ---------- | ------------- |
| [Joint Positions Reference](docs/Project_JointPositions%20-%20Project_JointPositions.pdf) | NAO joint-position data used for keyframe design |

The project report, presentation and proposal are co-authored coursework and are not part of the present state of this archive.

## References

[1] K. J. Åström and R. M. Murray, *Feedback Systems: An Introduction for Scientists and Engineers*, Princeton University Press, 2008.

[2] OpenCV Documentation, "Color Space Conversions," [https://docs.opencv.org/4.x/de/d25/imgproc_color_conversions.html](https://docs.opencv.org/4.x/de/d25/imgproc_color_conversions.html)

[3] SoftBank Robotics, "NAOqi Developer Guide," [http://doc.aldebaran.com/2-8/index_dev_guide.html](http://doc.aldebaran.com/2-8/index_dev_guide.html)

[4] SoftBank Robotics, "ALMotion API: angleInterpolation," [http://doc.aldebaran.com/2-8/naoqi/motion/control-joint-api.html](http://doc.aldebaran.com/2-8/naoqi/motion/control-joint-api.html)

[5] SoftBank Robotics, "Choregraphe Suite," [http://doc.aldebaran.com/2-8/software/choregraphe/index.html](http://doc.aldebaran.com/2-8/software/choregraphe/index.html)

[6] R. Szeliski, *Computer Vision: Algorithms and Applications*, Springer, 2010. Chapter 2.3: Color Spaces (HSV).

[7] SoftBank Robotics, "Joints (NAO V6)," [http://doc.aldebaran.com/2-8/family/nao_technical/joints_naov6.html](http://doc.aldebaran.com/2-8/family/nao_technical/joints_naov6.html)

## Citation

Citation metadata is provided in [`CITATION.cff`](CITATION.cff); GitHub renders a *Cite this repository* action from it.

## Security

This is an archived academic project and is not actively maintained. It connects to a NAO robot over the local network via the NAOqi protocol with no application-level authentication in this configuration, and its source carries a placeholder robot IP, not live credentials. It has not undergone a security review and must not be exposed beyond a trusted lab network. See [`SECURITY.md`](SECURITY.md) for details.

## Licence

The sources under `src/` and the joint-position table under `docs/` are the work of the student team, with three exceptions: `src/EventHook.py` comes from an answer on Stack Overflow and stays under CC BY-SA 3.0, the lines of `src/tools/checkHSV.py` taken from imutils keep the MIT License of imutils, and `src/recognition.py` follows a public tutorial in part. The copyright in the team's files lies with those who wrote them, and this repository gives no licence for them. The first public states of this repository and the release v1.0.0 carried the MIT License in the name of Mert Torun alone; it gave no right to the work of others, which only those who wrote it can license. The files written for this repository in 2026, this README among them, are under the [MIT License](LICENSES/MIT.txt). [`NOTICE`](NOTICE) lists them, maps each path to its terms and names the sources of the code taken from others.

## Contact

**Mert Torun, M.Sc.**: Verification of Safety-Critical Systems · Information Security

The [Contact](https://mtorun0x7cd.com/contact) page of my website says how to reach me.
