
for all our autonomous driving progress


https://docs.stereolabs.com/docs

https://docs.stereolabs.com/docs/products/cameras/zedx/specifications

# Autonomous Road Following

Jimny can follow an unpaved road on its own at walking speed (tested up to 15 km/h). A
ZED X camera captures images of the road. Two stage image processing (TODO link Documentation) detects the road and the road's centerline is extracted and a pure pursuit controller turns that centerline into steering commands.

This page explains which part of the system does what, how the parts talk to each other, and
which safety mechanisms can stop the car.

---

## 1. Overview

The system has three layers:

| Layer | What it does | Where it runs |
|---|---|---|
| **Perception** | Camera → road mask → centerline → path on the ground. Also checks for obstacles in front of the car (auto-stop). | `Documents/Jelco/final/yolo-efficientvit-sam/main.py` (a standalone Python program that also acts as a ROS 2 node) |
| **Planning / control** | Path on the ground → steering command (pure pursuit) | `jimny_ws/src/centerline_follower` (ROS 2 node `centerline_follower`) |
| **Arbitration and actuation** | Decides whether the command is allowed to reach the car, combines it with the RC speed, and enforces all safety stops. Sends steering to the steering board and speed/brake to the sterfBoard. | `jimny_ws/src/mode_switching` (`mode_switch`), `jimny_ws/src/to_vehicle` (`to_vehicle`), `ackermann_to_steering_serial/ackermann_to_steering_serial_final.py`, `jimny_ws/src/cuberos` (`cuberos_node`) |

All parts communicate over **ROS 2 topics**. `main.py` runs in its own Python virtual
environment (TensorRT, ZED SDK), but with ROS sourced it publishes and subscribes like any
other node.

### Data flow

```mermaid
flowchart LR
    subgraph Perception["Perception (main.py)"]
        CAM[ZED X camera] --> SEG[YOLO + EfficientViT-SAM<br/>road mask]
        SEG --> CL[Centerline extraction<br/>+ Kalman filter]
        CL --> GP[Ground projection<br/>+ path memory]
        CAM --> AS[Auto-stop<br/>depth ROI check]
        GP -. bends ROI along road .-> AS
    end

    subgraph Control["centerline_follower"]
        PP[Pure pursuit<br/>20 Hz]
    end

    subgraph Arbitration["mode_switch"]
        MS[Mode logic<br/>dead-man<br/>safety latches]
    end

    CUBE[cuberos_node<br/>CubePilot + Herelink RC]
    TV[to_vehicle<br/>sterfBoard: throttle/brake]
    ST[steering bridge<br/>steering board]

    GP -- "/centerline/path<br/>/centerline/status" --> PP
    PP -- "/centerline_follower/cmd" --> MS
    AS -- "/stop_request" --> MS
    CUBE -- "/heartbeat, /rc_inputs" --> MS
    CUBE -- "/imu_attitude" --> PP
    CUBE -- "/imu_attitude" --> GP
    TV -- "/feedback_data (speed)" --> PP
    TV -- "/feedback_data (speed)" --> GP
    TV -- "/feedback_data, /sterfboard_emergency" --> MS
    ST -- "/steering_feedback, /steering_status" --> MS
    MS -- "/ackermann_cmd, /signal_error" --> TV
    MS -- "/ackermann_cmd, /signal_error" --> ST
```

1. `main.py` turns each camera frame into a **path on the ground** in front of the car and
   publishes it on `/centerline/path`, together with how reliable it is (`/centerline/status`).
   In parallel, it checks the depth image for obstacles and publishes `/stop_request`.
2. `centerline_follower` picks a point on that path 6 m ahead (later on a dynamic lookahead distance will make sense) and computes the steering
   wheel angle that steers the car. It publishes this at 20 Hz on
   `/centerline_follower/cmd`.
3. `mode_switch` forwards the steering command to `/ackermann_cmd`, but only in **ACRO** mode,
   only when everything is healthy, and with the **speed taken from the RC throttle stick**.
   It also publishes the safety flag `/signal_error` (0 = disarmed, 1 = armed and OK,
   2 = emergency / full brake).
4. The steering bridge sends the steering angle to the steering board over USB. `to_vehicle`
   sends speed and the safety flag to the sterfBoard, which drives the throttle and brake
   over CAN.

---

## 2. Perception (`main.py`)

`main.py` runs one loop per camera frame. The heavy neural network part runs at about
4–8 Hz on the Jetson; the camera itself runs at 30 fps.

### 2.1 Camera

- ZED X, SVGA (960 × 600) at 30 fps, depth mode `NEURAL` (depth is needed for the
  auto-stop only).
- With `AUTO_STOP_THREADED = True` the camera is grabbed in its **own thread**
  (`utils/camera_thread.py`). That thread runs the auto-stop on **every** frame (30 Hz), so
  obstacle detection is not slowed down by the neural networks for road detection. The perception loop always
  takes the newest frame and skips the ones it was too slow for.
- `INPUT_MODE = "svo"` replays a recorded drive instead of the live camera (for offline
  testing).

### 2.2 Road segmentation

1. The frame is downscaled once to the processing resolution (640 × 400).
2. **YOLOv8** (TensorRT, one class: `dirt road`) looks at the top 80 % of the image (the
   bonnet is cut off), after histogram equalisation for varying light. Output: bounding
   boxes with confidences.
3. **EfficientViT-SAM** (TensorRT) turns each box into a pixel-accurate **road mask**. The
   image encoder runs once per frame, the mask decoder once per box.
4. For the centerline only the **most confident** detection with confidence ≥ 0.25 is used
   (`CENTERLINE_DETECTION_SELECTION = "best"`). This keeps weak detections of grass or
   side tracks out of the path.

**For more information on the road segmentation have a look at the linked Documentation on page (TODO). So far the road segmentation is only trained on data from one afternoon. We strongly recommend to train the model on more diverse training data in the future.**

### 2.3 Centerline extraction (`utils/centerline.py`)

`extract_centerline()` turns the road mask into a line:

1. Clean the mask: close small holes and drop blobs smaller than 100 px.
2. For every image row, find the left and right road edge and take the **midpoint**.
3. Fit a **2nd-degree polynomial** (x as a function of the row) through the midpoints. Outliers
   are removed and the curve is fitted again, up to three times.
4. Compute a **confidence**: the share of rows that contain road, multiplied by the share of
   midpoints that fit the curve.

### 2.4 Temporal filtering: Kalman filter

Single frames can be noisy or missing, so the centerline is tracked over time by
`TemporalCenterlineKalmanFilter`:

- The state is the centerline's x position at **three fixed image rows** (47.5 %, 60 % and
  72.5 % of the image height). Three points define the same quadratic curve.
- A new measurement that is too far from the prediction is rejected (statistical gate).
  If three rejected measurements in a row agree with each other, the road really moved and
  the filter **re-locks** onto it.
- Measurements are ignored if their confidence is below 0.25, they cover less than 25 % of
  the image height, or the curve leaves the image.

The filter reports a **status** for every frame:

| Status | Meaning | Colour in preview |
|---|---|---|
| `observed` | The current frame confirmed the centerline | green |
| `coasting` | No valid measurement this frame; the filter predicts (at most 1 s, and only while its uncertainty stays below 35 px) | orange |
| `remembered` | The filter has lost the road; the path comes from path memory (see 2.6) | cyan |
| `lost` | No usable centerline | red |

The filter runs `visual_only`: it does not use the vehicle motion, because the yaw rate turned
out to predict the image movement poorly (in a curve the road stays in front of the car).

### 2.5 Ground projection (`utils/path_memory.py`, `GroundProjector`)

The filtered image line is projected onto a **flat ground plane** using the camera
calibration and the mounting position (1.78 m above ground, pitched 8.5° down, 1.27 m ahead
of the rear axle). Points further than 25 m away are dropped.

The result is a list of points in metres in **`base_link`**: origin at the centre of the rear
axle on the ground, x forward, y left. This is the coordinate frame everything downstream
works in.

### 2.6 Odometry, path memory and path fusion

With `CENTERLINE_MOTION_SOURCE = "live"`, `main.py` subscribes to:

- `/feedback_data`: measured vehicle speed (data[1], m/s, ~5 Hz) from the sterfBoard
- `/imu_attitude`: yaw rate from the CubePilot IMU (sign flipped, the cube reports
  positive = right turn)

From these it dead-reckons the vehicle pose in a local **odometry frame** (`PlanarOdometry`).
This lets the system remember the road in world-fixed coordinates:

- **Path fusion**: each new observation is blended 50/50 into the stored path. An observation
  that is more than 0.8 m off is treated as a glitch, unless four in a row agree (then the
  road really changed, e.g. at a fork, and the stored path is replaced). This makes the path
  much steadier from frame to frame.
- **Path memory**: when the Kalman filter loses the road, the stored path is replayed (status
  `remembered`) for up to **3 s or 8 m** of driving, and only while at least 5 m of it is
  still ahead of the rear axle.

### 2.7 Outputs of `main.py`

| Output | Type | Content |
|---|---|---|
| `/centerline/status` | `std_msgs/String` | `observed`, `coasting`, `remembered` or `lost`. Sent first, so the follower already has it when the path arrives. |
| `/centerline/path` | `nav_msgs/Path` | Ground path in `base_link` at the moment the **image was taken** (`header.stamp` = image time). Empty while `lost`. |
| `/stop_request` | `std_msgs/Bool` | `True` while an obstacle is in the ROI (see 5.1). Published at camera rate. |
| `/safety_stop/roi`, `/safety_stop/roi_points` | RViz marker / point cloud | ROI outline and obstacle points, for debugging. |
| MJPEG preview | HTTP, port 8765 | Camera image with mask, centerline (status colour), shadow follower command, auto-stop ROI and timings. Forward the port over SSH and open it in a browser. |
| Run recording | Files | With `RECORD_RUN_ENABLED`, an SVO2 of the processed frames plus a matching rosbag in `RECORD_RUN_DIR/run_<date>_<time>/`, for offline replay with `tools/shadow_follower.py`. |

`main.py` also contains a copy of the follower (`utils/follower.py`) that runs only for the
preview overlay ("Follower (shadow)"). It never commands the car.

---

## 3. Control: `centerline_follower`

Package `jimny_ws/src/centerline_follower`, node `centerline_follower`, started with
`ros2 launch centerline_follower shadow_follower.launch.py`. Parameters are in
`config/shadow_follower.yaml`.

**Subscribes:** `/centerline/path`, `/centerline/status`, `/imu_attitude`, `/feedback_data`
**Publishes:** `/centerline_follower/cmd` (`ackermann_msgs/AckermannDrive`, 20 Hz) and
`/centerline_follower/debug` (JSON string per cycle).

### 3.1 Delay compensation

Perception takes some time, so by the time a path arrives the car has already moved. The
node keeps its own odometry (same speed + yaw rate as above) and a short history of poses.
When a path arrives, it looks up **where the car was when the image was taken** and stores
the path in the odometry frame from there. At each control cycle the path is transformed back
to where the car is **now**. This also lets the controller run at 20 Hz although new paths
arrive only at 4–8 Hz.

### 3.2 Plausibility checks

A new path is **rejected** (the previous one is kept) if, at the lookahead distance:

- it lies more than **1.5 m** to the side of the car (`max_lateral_offset`), or
- it jumped sideways by more than **1.0 m** compared to the current path (`max_path_jump`).

If bad paths keep coming, the current path becomes stale and the follower stops tracking
(see 3.4).

### 3.3 Pure pursuit

1. Find the point on the path **6 m ahead** of the rear axle (lookahead point).
2. Curvature of the arc through that point: κ = 2·y / d².
3. Road-wheel angle = atan(wheelbase · κ), with wheelbase 2.27 m.
4. Steering-wheel angle = −20 × road-wheel angle (measured steering ratio ~20; positive =
   right turn, the same convention as `/ackermann_cmd`).
5. Clamp to ±620° (full lock) and limit the change to 120°/s, because the steering actuator
   is slow.

The commanded **speed** is 1.39 m/s (5 km/h) while tracking. `mode_switch` does not use this
value as a speed; it only reads `speed > 0` as "the follower is tracking". The real speed
comes from the RC stick.

### 3.4 When the follower stops tracking

The follower sends **speed 0 and holds the steering wheel where it is** when:

| Reason (`debug.reason`) | Cause |
|---|---|
| `no_path` | No path received yet, or the last path was empty (`lost`) |
| `stale_path` | The newest accepted path is older than 1 s |
| `no_odometry` | Speed or IMU data missing or too old, so the path cannot be moved to the current pose |
| `path_too_short` | The path does not reach the lookahead distance |

The follower itself does not decide about an emergency. It only reports "not tracking";
`mode_switch` turns that into a stop.

---

## 4. Arbitration and actuation

### 4.1 `cuberos_node`: RC and vehicle state

Bridges the CubePilot (MAVLink) to ROS. Relevant outputs:

- `/heartbeat`: flight mode (`MANUAL`, `ACRO`, `LOITER`) and armed state, set from the
  Herelink controller
- `/rc_inputs`: RC stick and button channels
- `/imu_attitude`: IMU data, including the yaw rate used for odometry

### 4.2 `mode_switch`: who is allowed to drive

`mode_switch` is the single place that decides what goes to the car. It publishes
`/ackermann_cmd` (steering + speed) and the safety flag `/signal_error`.

| Mode | Who steers | Who sets the speed |
|---|---|---|
| `MANUAL` | RC steering stick | RC throttle stick. The road follower runs in **shadow mode**: commands are computed but ignored. |
| `ACRO` (with `acro_source = follower`, the default) | **Road follower** (`/centerline_follower/cmd`) | **RC throttle stick as dead-man**: centred = 0, full forward = 1.39 m/s |
| `LOITER` | Excitation commands (system identification), not used for road following | |

**Engaging the follower in ACRO.** The follower takes over only from a safe state. Until all
of the following are true, `mode_switch` holds the steering, sends speed 0 and reports
"Follower mode waiting" (flag 2, brake on):

- the follower command is fresh (< 0.3 s old) and tracking (speed > 0),
- the car is stopped (measured speed < 0.1 m/s),
- the throttle stick is centred.

Once engaged, the steering command is clamped to `follower_max_steering_deg` and forwarded
together with its steering rate; the speed comes from the throttle stick.

**Dead-man.** The first push of the stick after engaging arms the dead-man. From then on,
releasing the stick (back to the centre) for more than **0.2 s** latches a stop. To drive
again you have to disarm and re-arm.

### 4.3 The safety flag `/signal_error`

`mode_switch` publishes a `KeyValue` at 10 Hz; `key` is the flag, `value` the reason in plain
text:

| Flag | Meaning | sterfBoard (throttle/brake) | Steering board |
|---|---|---|---|
| `0` | Disarmed | not driving | `OFF` (PID off) |
| `1` | Armed, signal OK | follows speed commands | `TRACK` (follows target angle) |
| `2` | Armed, error or latched stop | **full brake** | `HOLD` (holds the current angle) |

`ros2 topic echo /signal_error` is the quickest way to see why the car is not driving.

### 4.4 Steering bridge (`ackermann_to_steering_serial_final.py`)

Lives outside `jimny_ws` in `ackermann_to_steering_serial/`. It subscribes to
`/ackermann_cmd` and `/signal_error` and talks to the **steering board** (own USB serial
link, not on CAN).

- Sends steering targets (`s<deg>`, clamped to ±620°) **only** while the flag is 1, there is
  no steering fault, and the board confirms it is in `TRACK`.
- Sends a keep-alive every 100 ms. The board itself goes to `HOLD` after 300 ms without
  messages.
- Publishes `/steering_feedback` (measured and target angle) and `/steering_status`
  (`True` = link healthy and no fault).

### 4.5 `to_vehicle`: speed and brake

Subscribes to `/ackermann_cmd` and `/signal_error` and talks to the **sterfBoard** (Arduino
on USB serial, which drives throttle and brake over CAN).

- Forwards speed, acceleration and jerk. The steering fields are always sent as 0, because
  the steering goes through the steering bridge.
- Sends the heartbeat `H,<flag>` every 200 ms, and immediately when the flag changes.
- Publishes `/feedback_data` (measured speed) and `/sterfboard_emergency` (the sterfBoard's
  own emergency latch).

---

## 5. Safety mechanisms

The design rule: **any problem latches a stop, and only a human can clear it**. A latched stop
means flag 2 (full brake), speed 0 and the steering held at its last angle. It stays latched
until the e-stop button is released, the car is **disarmed**, and the steering and sterfBoard
links are healthy again. Then the driver arms again to continue.

### 5.1 Auto-stop: obstacle detection (in `main.py`, `utils/auto_stop.py`)

- Uses the ZED X depth point cloud (640 × 360) on every camera frame.
- Checks a 3D box ("ROI") in front of the car: from **6.5 m to 9.5 m** ahead, **2.2 m** wide,
  from 0.15 m to 1.65 m above the ground.
- While the centerline is available (< 1 s old), the ROI is **bent along the road**
  (`curved` mode), so in a curve the box covers the road and not the field next to it.
  Without a centerline it falls back to a straight box ahead (`straight` mode).
- A point counts as an obstacle if it is at least **0.20 m above the ground**. If at least
  **140** such points are in the ROI in **2 frames in a row**, `/stop_request` becomes `True`.
- `mode_switch` latches a stop on `/stop_request = True` **only while software is driving**
  (armed in `ACRO` or `LOITER`). In `MANUAL` it only logs a warning, so perception can run
  during manual and recording drives without braking the car.

### 5.2 All stop triggers

| # | Trigger | Detected by | Active when | Reaction |
|---|---|---|---|---|
| 1 | **RC e-stop button** pressed (Herelink, channel 7, PWM > 1700) | `mode_switch` | Always | Latched stop |
| 2 | **E-stop channel not received** (missing or invalid value) | `mode_switch` | Always | Latched stop (no driving without a working e-stop) |
| 3 | **Obstacle** in the ROI (`/stop_request`) | `main.py` → `mode_switch` | Armed in `ACRO` / `LOITER` | Latched stop |
| 4 | **Dead-man**: throttle stick released > 0.2 s after it was pushed | `mode_switch` | Follower engaged | Latched stop |
| 5 | **Follower not tracking** (no/stale/short path, no odometry; see 3.4) | `centerline_follower` → `mode_switch` | Follower engaged | Latched stop |
| 6 | **Follower command timeout**: no `/centerline_follower/cmd` for > 0.3 s (node crashed) | `mode_switch` | Follower engaged | Latched stop |
| 7 | **RC input lost**: no `/rc_inputs` for > 0.3 s | `mode_switch` | ACRO + follower, armed | Latched stop |
| 8 | **Steering does not follow**: measured vs target angle differ by > 100° for > 1 s | `mode_switch` (from `/steering_feedback`) | Follower engaged | Latched stop |
| 9 | **Lost cube connection**: no `/heartbeat` for > 2 s | `mode_switch` | Armed | Latched stop |
| 10 | **Steering bridge not running**: no `/steering_status` for > 0.5 s | `mode_switch` | Armed | Latched stop |
| 11 | **Steering board fault** (`/steering_status = False`: no data from the board for 0.3 s, or the board left `TRACK` on its own) | Steering bridge → `mode_switch` | Armed | Steering bridge puts the board in `HOLD`; `mode_switch` latches a stop |
| 12 | **Lost sterfBoard feedback**: no `/feedback_data` for > 1 s | `mode_switch` | Armed | Latched stop |
| 13 | **sterfBoard emergency** (its own e-button, or a CAN board missing) | sterfBoard → `to_vehicle` → `mode_switch` | Armed | Latched stop |
| 14 | **`mode_switch` silent**: no `/signal_error` for > 0.5 s | `to_vehicle` | Not disarmed | `to_vehicle` sends flag 2 (full brake) to the sterfBoard itself |
| 15 | **Steering bridge silent** for > 300 ms | Steering board firmware | Always | Board holds the current angle |
| 16 | **Feedback out of bounds** (speed ≥ 12 m/s or steering ≥ 630°) | `mode_switch` | Armed | Flag 2 (brake) while it lasts; not latched |
| 17 | **Follower mode waiting** (engage conditions not met, see 4.2) | `mode_switch` | ACRO + follower, armed, not engaged | Flag 2 (brake), steering held; not latched |
| 18 | **Mode change** | `mode_switch` | On every change of mode | Follower disengages; it has to engage again from a standstill |

### 5.3 Layers of protection on the perception side

These do not stop the car directly, but they make sure a bad perception result turns into
"not tracking" (and therefore trigger 5) instead of a wrong steering command:

- Detection: only the most confident road detection with confidence ≥ 0.25 is used.
- Kalman filter: gate against implausible jumps; coasting for at most 1 s; reset when the
  uncertainty grows too large.
- Path memory: limited to 3 s / 8 m and only while ≥ 5 m of path remain ahead.
- Follower: rejects paths more than 1.5 m to the side or with a jump > 1.0 m; stops tracking
  with a path older than 1 s.
- Steering limits: ±620° clamp and 120°/s rate limit in the follower, a second clamp in
  `mode_switch`, and a ±620° clamp in the steering bridge.

### 5.4 Clearing a stop

1. Release the e-stop button (if it was pressed) and make sure the cause is gone (e.g. the
   obstacle has been removed).
2. **Disarm.** The stop clears only if the steering bridge and the sterfBoard are reporting
   healthy again. Otherwise `mode_switch` logs `Stop not cleared: <reason>`.
3. Arm again. In ACRO the follower engages again only from a standstill with the stick centred.

---

## 6. Running it

Start order (car standing, disarmed, `MANUAL`; use the same `ROS_DOMAIN_ID` in every terminal):

1. **Vehicle nodes** (`cuberos_node`, `mode_switch`, `to_vehicle`):
   `ros2 launch to_vehicle do_jimny.launch.py`
   (`mode_switch` should log `ACRO source: follower`).
2. **Steering bridge:**
   `python3 ackermann_to_steering_serial_final.py /dev/serial/by-id/<steering board>`
3. **Perception:** in `yolo-efficientvit-sam`, with ROS sourced,
   `.venv_yolo_efficientvit_sam/bin/python main.py`.
   Before a live drive, check in `utils/config.py`: `INPUT_MODE = "live"`,
   `CENTERLINE_MOTION_SOURCE = "live"`, `CENTERLINE_ROS_PUBLISH_ENABLED = True`,
   `AUTO_STOP_ENABLED = True`.
4. **Follower:** `ros2 launch centerline_follower shadow_follower.launch.py`
5. Check the rates: `ros2 topic hz /centerline/path` ≈ 4–8 Hz,
   `ros2 topic hz /centerline_follower/cmd` = 20 Hz.

Then drive in `MANUAL` first and watch the shadow follower in the preview. Switch to `ACRO`
only when its commands look right.

### Useful topics for debugging

| Topic | What to look for |
|---|---|
| `/signal_error` | Current flag and the reason for a stop |
| `/centerline/status` | Whether perception sees the road |
| `/centerline_follower/debug` | Tracking state, reason, lookahead point, path age, rejected paths |
| `/stop_request` | Auto-stop output |
| `/steering_feedback` | Measured vs target steering angle |

### Offline tools (`yolo-efficientvit-sam/tools/`)

- `shadow_follower.py`: replays a recorded SVO + rosbag through perception and the follower,
  and compares the follower's steering with the human driver's.
- `analyze_follower_bag.py`: evaluates the `centerline_follower` node from a rosbag (tracking
  share, timing statistics, comparison with the human steering).
- `render_overlay_video.py`, `record_run.py`: rendering and recording helpers.

---

## 7. Important parameters

| Parameter | Value | Where |
|---|---|---|
| Processing resolution | 640 × 400 | `config.py` `PROCESSING_WIDTH/HEIGHT` |
| Detection confidence threshold | 0.25 | `config.py` `CONF_THRESHOLD`, `CENTERLINE_MIN_DETECTION_CONFIDENCE` |
| Kalman max coasting time | 1.0 s | `config.py` `CENTERLINE_KALMAN_MAX_COAST_SECONDS` |
| Path memory | 3 s / 8 m / ≥ 5 m ahead | `config.py` `CENTERLINE_PATH_MEMORY_*` |
| Camera mounting | 1.78 m high, 8.5° down, 1.27 m ahead of rear axle | `config.py` `CENTERLINE_CAMERA_*` |
| Lookahead distance | 6.0 m | `shadow_follower.yaml` `lookahead_distance` |
| Steering ratio / wheelbase | 20 / 2.27 m | `shadow_follower.yaml` |
| Steering limit / rate | ±620° / 120°/s | `shadow_follower.yaml`, `mode_switch` `follower_max_steering_deg` |
| Max path age | 1.0 s | `shadow_follower.yaml` `max_path_age_seconds` |
| Path rejection | 1.5 m offset / 1.0 m jump | `shadow_follower.yaml` |
| Max speed in follower mode | 1.39 m/s (5 km/h) | `mode_switch` `follower_max_speed` |
| Follower command / RC timeout | 0.3 s / 0.3 s | `mode_switch` `follower_cmd_timeout`, `rc_timeout` |
| Dead-man release time | 0.2 s | `mode_switch` `deadman_release_time` |
| Auto-stop ROI | 6.5–9.5 m ahead, 2.2 m wide | `config.py` `ROI_*` |
| Auto-stop threshold | ≥ 140 points ≥ 0.20 m high, 2 frames in a row | `config.py` `MIN_OBSTACLE_*`, `AUTO_STOP_MIN_CONSECUTIVE_FRAMES` |

> **Keep in sync:** `centerline_follower/pure_pursuit.py` and `odometry.py` are copies of
> `utils/follower.py` and `utils/motion_inputs.py` in the perception code, and the follower
> parameters exist both in `config.py` (`FOLLOWER_*`, preview only) and in
> `shadow_follower.yaml` (used on the car). Change both together.
