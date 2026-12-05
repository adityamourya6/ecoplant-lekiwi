# LeKiwi Scooper Task in MuJoCo: Step-by-Step Instructions (4-hour build)

**Goal for these 4 hours:** a MuJoCo scene with the **LeKiwi robot** (from its URDF), a
**raised platform with sugar packets**, the **scooper on its 3 cm pink cube** (from your CAD
file), a **pot**, two **ArUco tags**, and the two cameras (`front`, `wrist`). At the end you can
drive the robot and move the arm with sliders, see both camera images, and detect the tags.

**Not in these 4 hours:** training ACT in simulation. That's the next session (see section 12).

> Each step ends with a ✅ **checkpoint**. Don't move on until the checkpoint works.
> If a step takes much longer than planned, use the **fallback** written in that step.

---

## 0. Time plan

| Time | Step | Result |
|---|---|---|
| 0:00 - 0:20 | 1-2. Install + folder | MuJoCo viewer opens |
| 0:20 - 1:15 | 3-4. LeKiwi URDF → MuJoCo + base movement + arm motors | Robot drives and moves arm with sliders |
| 1:15 - 1:45 | 5. World: floor, light, platform, pot, sugar packets | Scene objects in place |
| 1:45 - 2:30 | 6. Scooper + pink cube | Scooper sits on the platform, can be grasped |
| 2:30 - 3:00 | 7-8. ArUco tags + cameras | Tags visible in `front` camera image |
| 3:00 - 3:40 | 9-10. Test the full task by hand + camera/tag test script | Pick, scoop, dump done with sliders |
| 3:40 - 4:00 | 11. Tune, save, write notes | Clean saved scene + list of issues |

---

## 1. Install (Beelink or any PC)

1. Python 3.10 or newer, in a fresh environment (conda or venv).
2. Install:
   ```
   pip install mujoco opencv-contrib-python numpy trimesh
   ```
   (`opencv-contrib-python` includes the ArUco module; `trimesh` converts/inspects meshes.)
3. Test the viewer:
   ```
   python -m mujoco.viewer
   ```
   A window opens; you can drag any `.xml` model into it.

✅ **Checkpoint:** the MuJoCo viewer window opens.

---

## 2. Project folder

```
lekiwi_sim/
├── lekiwi.urdf               ← LeKiwi URDF (original)
├── meshes/                   ← ALL mesh files in ONE folder (robot + scooper)
│   ├── (LeKiwi .stl files)
│   └── scooper.stl
├── textures/
│   ├── aruco_0.png
│   └── aruco_1.png
├── lekiwi.xml                ← converted robot (step 3)
├── scene.xml                 ← full scene: robot + world + objects (steps 4-8)
└── tools/
    ├── convert_urdf.py
    ├── make_aruco.py
    └── test_cameras.py
```

**Why one mesh folder:** MuJoCo's URDF importer ignores folder paths in mesh filenames by
default (it keeps only the file name), so `package://...` paths "just work" if every mesh is in
the one folder that `meshdir` points to.

---

## 3. LeKiwi URDF → MuJoCo (0:20 - 0:50)

### 3.1 Get the URDF
- You already have the LeKiwi URDF. If you need the official one, it's in the LeKiwi repo
  (CAD-exported URDF for simulation): https://github.com/SIGRobotics-UIUC/LeKiwi
- Copy the `.urdf` to `lekiwi_sim/lekiwi.urdf` and **all its mesh files** into `lekiwi_sim/meshes/`.

### 3.2 Tell MuJoCo where the meshes are
Open `lekiwi.urdf` in a text editor. Right after the opening `<robot name="...">` line, add:

```xml
<mujoco>
  <compiler meshdir="meshes/" balanceinertia="true" discardvisual="false"/>
</mujoco>
```

### 3.3 Convert to MuJoCo XML (MJCF)
`tools/convert_urdf.py`:
```python
import mujoco
model = mujoco.MjModel.from_xml_path("lekiwi.urdf")
mujoco.mj_saveLastXML("lekiwi.xml", model)
print("bodies:", model.nbody, "joints:", model.njnt, "meshes:", model.nmesh)
```
Run it from inside `lekiwi_sim/`:
```
python tools/convert_urdf.py
```

### 3.4 Look at it
```
python -m mujoco.viewer --mjcf=lekiwi.xml
```

### 3.5 Write down the names
Open `lekiwi.xml` and list:
- the **arm joint names** (on SO-101 usually like `shoulder_pan`, `shoulder_lift`,
  `elbow_flex`, `wrist_flex`, `wrist_roll`, `gripper`; your URDF may use different names)
- each joint's **range**
- the **wheel joint names**
- the **gripper body name** (for the wrist camera later)
- which direction is the robot's **front** (look in the viewer: +x, -x, +y or -y?)

### Common problems
| Error / symptom | Fix |
|---|---|
| `resource not found` / mesh missing | Mesh not in `meshes/`, or the filename's upper/lower case differs |
| Robot is huge or tiny | Meshes in mm: add `scale="0.001 0.001 0.001"` to each `<mesh>` in `lekiwi.xml` |
| `mass and inertia of moving bodies must be larger than mjMINVAL` | Keep `balanceinertia="true"`; or add `inertiafromgeom="true"` to `<compiler>` |
| Mesh has too many faces / very slow | Simplify that mesh in MeshLab or Blender (Decimate) to ~10-20k faces |

**Fallback (if stuck at 0:50):** use the ready-made SO-101 MuJoCo model
(`so101_new_calib.xml`) from https://github.com/TheRobotStudio/SO-ARM100 (`Simulation/SO101`
folder) for the arm, and make the base a simple box with the LeKiwi base mesh as visual only.
Put the arm inside the base body where it's mounted on the real robot.

✅ **Checkpoint:** `lekiwi.xml` opens in the viewer and the robot looks right (correct size,
all parts in place).

---

## 4. Make the base drive and the arm move (0:50 - 1:15)

### 4.1 Start the scene file
Copy `lekiwi.xml` to `scene.xml`. **From now on, edit only `scene.xml`.**

### 4.2 Simplify the omni wheels (big time-saver)
Real omni wheels (with small rollers) are hard and slow to simulate. Instead, **move the whole
base with 3 joints**: slide in x, slide in y, and rotate (yaw). This behaves like an omni base,
and the policy only needs base velocities anyway.

1. In `scene.xml`, find the robot's base. If the base parts sit directly in `<worldbody>`,
   wrap **everything that belongs to the robot** in a new body:
   ```xml
   <worldbody>
     <body name="base" pos="0 0 0">
       <joint name="base_x"   type="slide" axis="1 0 0" damping="20"/>
       <joint name="base_y"   type="slide" axis="0 1 0" damping="20"/>
       <joint name="base_yaw" type="hinge" axis="0 0 1" damping="5"/>
       <!-- all the robot's existing geoms and child bodies go here -->
     </body>
   </worldbody>
   ```
2. Set the body's `pos` z so the wheels sit **just above** the floor (1-2 mm gap).
3. **Turn off wheel collisions:** on each wheel `<geom>`, add `contype="0" conaffinity="0"`.
   The wheels are now visual only; the 3 joints do the driving.
4. You can delete or ignore the wheel joints.

### 4.3 Add motors (actuators)
Add this before `</mujoco>` (rename the arm joints to **your** names from step 3.5, and copy
`ctrlrange` from each joint's range):

```xml
<actuator>
  <!-- base: velocity control -->
  <velocity name="base_vx"  joint="base_x"   kv="200" ctrlrange="-0.3 0.3"/>
  <velocity name="base_vy"  joint="base_y"   kv="200" ctrlrange="-0.3 0.3"/>
  <velocity name="base_wz"  joint="base_yaw" kv="50"  ctrlrange="-1.5 1.5"/>

  <!-- arm: position control (angles in radians) -->
  <position name="shoulder_pan"  joint="shoulder_pan"  kp="40" ctrlrange="-1.9 1.9"/>
  <position name="shoulder_lift" joint="shoulder_lift" kp="40" ctrlrange="-1.7 1.7"/>
  <position name="elbow_flex"    joint="elbow_flex"    kp="40" ctrlrange="-1.6 1.6"/>
  <position name="wrist_flex"    joint="wrist_flex"    kp="20" ctrlrange="-1.6 1.6"/>
  <position name="wrist_roll"    joint="wrist_roll"    kp="20" ctrlrange="-2.7 2.7"/>
  <position name="gripper"       joint="gripper"       kp="20" ctrlrange="-0.2 1.7"/>
</actuator>
```

Note: `base_vx` / `base_vy` move in **world** x/y. Later, the control code rotates the robot's
forward/sideways command by the current yaw before sending it.

### 4.4 Simulation options
Near the top of `scene.xml` (after `<compiler .../>`), add:
```xml
<option timestep="0.002" cone="elliptic" impratio="10"/>
```
`cone="elliptic"` and `impratio="10"` make grasping much less slippery.

### 4.5 Test
```
python -m mujoco.viewer --mjcf=scene.xml
```
Open the **Control** panel on the right. Each actuator has a slider.

| Symptom | Fix |
|---|---|
| Arm sags or wobbles | Increase `kp` (and add `damping="1"` to arm joints) |
| Arm shakes or explodes | Lower `kp`; check that parts don't overlap at start |
| Base drifts | Increase joint `damping` |
| Base too slow/fast | Change `kv` or `ctrlrange` |

✅ **Checkpoint:** with the sliders the base drives forward, sideways and turns, and every arm
joint and the gripper moves smoothly.

---

## 5. Build the world (1:15 - 1:45)

**Measure your real setup** (platform size and height, pot size, distances) and use those
numbers. Matching reality now makes sim-to-real much easier later. The values below are
placeholders.

### 5.1 Floor and light
Inside `<worldbody>` (outside the robot body):
```xml
<light pos="0 0 3" dir="0 0 -1" directional="true"/>
<geom name="floor" type="plane" size="3 3 0.1" rgba="0.8 0.8 0.8 1"/>
```

### 5.2 Raised platform (packets + scooper station)
```xml
<geom name="platform" type="box" size="0.10 0.15 0.075" pos="0.55 0.0 0.075"
      rgba="0.55 0.55 0.6 1"/>
```
`size` is **half** the length/width/height in metres (this is 20 × 30 × 15 cm).

### 5.3 Sugar packets
Weigh one real packet and use that mass (example: 5 g = 0.005 kg). Measure its size.
```xml
<body name="packet_1" pos="0.55 -0.05 0.155">
  <freejoint/>
  <geom type="box" size="0.025 0.02 0.004" mass="0.005" rgba="1 1 1 1"
        friction="1 0.01 0.001"/>
</body>
<body name="packet_2" pos="0.55 -0.10 0.155">
  <freejoint/>
  <geom type="box" size="0.025 0.02 0.004" mass="0.005" rgba="1 1 1 1"
        friction="1 0.01 0.001"/>
</body>
```

### 5.4 Pot (hollow: a bottom + 4 walls)
```xml
<body name="pot" pos="1.0 0.4 0">
  <geom type="box" size="0.08 0.08 0.005" pos="0 0 0.005"     rgba="0.6 0.3 0.15 1"/>
  <geom type="box" size="0.08 0.005 0.05" pos="0 0.075 0.055"  rgba="0.6 0.3 0.15 1"/>
  <geom type="box" size="0.08 0.005 0.05" pos="0 -0.075 0.055" rgba="0.6 0.3 0.15 1"/>
  <geom type="box" size="0.005 0.08 0.05" pos="0.075 0 0.055"  rgba="0.6 0.3 0.15 1"/>
  <geom type="box" size="0.005 0.08 0.05" pos="-0.075 0 0.055" rgba="0.6 0.3 0.15 1"/>
</body>
```
(16 × 16 cm, 10 cm tall. If your pot is round, a square one is fine for now.)

✅ **Checkpoint:** the viewer shows the platform, packets resting on it (not falling through or
jittering) and the pot. Press **Space** to pause/play and watch the packets settle.

---

## 6. Scooper + pink cube (1:45 - 2:30)

### 6.1 Prepare your scooper file
1. Export the scooper from your CAD tool as **STL** (or OBJ). Export the **scoop part** without
   the cube if possible: the cube will be a simple box in MuJoCo.
2. Check the units: open it with trimesh to see its size:
   ```python
   import trimesh
   m = trimesh.load("meshes/scooper.stl")
   print(m.extents)   # e.g. [80, 40, 20] → millimetres; [0.08, 0.04, 0.02] → metres
   ```
3. Put it in `meshes/` (same folder as the robot meshes).
4. If it has more than ~20k faces, simplify it (MeshLab/Blender Decimate).

### 6.2 Add the scooper as one free-moving object
In `<asset>` (it already exists in `scene.xml`):
```xml
<mesh name="scooper_mesh" file="scooper.stl" scale="0.001 0.001 0.001"/>
```
(Use `scale="1 1 1"` if the file is already in metres.)

In `<worldbody>`:
```xml
<body name="scooper" pos="0.55 0.08 0.17">
  <freejoint name="scooper_free"/>

  <!-- 3 cm pink cube: the part the gripper holds -->
  <geom name="pink_cube" type="box" size="0.015 0.015 0.015"
        rgba="1 0.4 0.7 1" mass="0.01" friction="1.5 0.02 0.001"/>

  <!-- scoop: visual mesh (no collision) -->
  <geom name="scoop_visual" type="mesh" mesh="scooper_mesh" pos="0.05 0 0"
        contype="0" conaffinity="0" rgba="0.9 0.9 0.9 1" mass="0"/>

  <!-- scoop: simple collision shape (bottom + 3 walls); match your real scoop size -->
  <geom name="scoop_bottom" type="box" size="0.035 0.02 0.002" pos="0.05 0 -0.01"  mass="0.01"
        rgba="0 0 0 0"/>
  <geom name="scoop_back"   type="box" size="0.002 0.02 0.01"  pos="0.017 0 0"     mass="0.002"
        rgba="0 0 0 0"/>
  <geom name="scoop_left"   type="box" size="0.035 0.002 0.01" pos="0.05 0.02 0"   mass="0.002"
        rgba="0 0 0 0"/>
  <geom name="scoop_right"  type="box" size="0.035 0.002 0.01" pos="0.05 -0.02 0"  mass="0.002"
        rgba="0 0 0 0"/>
</body>
```

**Line up the mesh with the cube:** change `pos` (and if needed `euler="0 0 90"`) on
`scoop_visual` until the scoop sits on the cube exactly like on the real one. Then move the
4 collision boxes to match the scoop's bottom and walls. While lining them up, set their `rgba`
to e.g. `"0 1 0 0.3"` so you can see them; set it back to `"0 0 0 0"` afterwards.

**Why boxes instead of the mesh for collision:** MuJoCo treats a mesh's collision shape as a
solid convex hull, so a scoop mesh would act like a solid block and packets couldn't sit
*inside* it. Boxes are fast and stable.
*(Later upgrade: split the mesh into convex parts with CoACD or the `obj2mjcf --decompose` tool.)*

✅ **Checkpoint:** the scooper rests on the platform without falling through or shaking, and
the scoop mesh lines up with its collision boxes.

---

## 7. ArUco tags (2:30 - 2:45)

### 7.1 Make tag images
`tools/make_aruco.py`:
```python
import cv2
d = cv2.aruco.getPredefinedDictionary(cv2.aruco.DICT_4X4_50)
for tag_id in [0, 1]:
    img = cv2.aruco.generateImageMarker(d, tag_id, 400)
    img = cv2.copyMakeBorder(img, 60, 60, 60, 60, cv2.BORDER_CONSTANT, value=255)  # white border
    cv2.imwrite(f"textures/aruco_{tag_id}.png", img)
print("done")
```
Print the same images for the real robot, so sim and reality use identical tags.

### 7.2 Put tags in the scene
In `<asset>` (texture paths are relative to the `scene.xml` folder unless `texturedir` is set;
if MuJoCo can't find them, use the full path):
```xml
<texture name="tag0_tex" type="cube" file="textures/aruco_0.png"/>
<material name="tag0_mat" texture="tag0_tex"/>
<texture name="tag1_tex" type="cube" file="textures/aruco_1.png"/>
<material name="tag1_mat" texture="tag1_tex"/>
```
In `<worldbody>`, thin boxes on "posts", at the height of the `front` camera, facing the robot:
```xml
<!-- Tag 0: station (on the platform side facing the robot) -->
<geom name="tag0" type="box" size="0.001 0.06 0.06" pos="0.448 0 0.20" material="tag0_mat"/>
<!-- Tag 1: pot -->
<geom name="tag1" type="box" size="0.001 0.06 0.06" pos="0.915 0.4 0.17" material="tag1_mat"/>
```
`size="0.001 0.06 0.06"` = 12 cm square, 2 mm thick, facing ±x. Rotate with `euler` if your
robot approaches from another side.

✅ **Checkpoint:** both tags are visible in the viewer and look like ArUco tags (black squares,
white border).

---

## 8. Cameras (2:45 - 3:00)

Cameras look along their own −z axis. `xyaxes` sets the camera's right (x) and up (y)
directions.

### 8.1 `front` camera (on the base)
Inside the **`base` body**:
```xml
<camera name="front" pos="0.10 0 0.15" xyaxes="0 -1 0 0 0 1" fovy="70"/>
```
This looks along the base's **+x**. If the robot's front is another direction (step 3.5):
- front = −x: `xyaxes="0 1 0 0 0 1"`
- front = +y: `xyaxes="1 0 0 0 0 1"`
- front = −y: `xyaxes="-1 0 0 0 0 1"`

Set `pos` to where the real camera is mounted (measure it).

### 8.2 `wrist` camera (on the gripper)
Inside the **gripper body** (name from step 3.5), at the real camera's position:
```xml
<camera name="wrist" pos="0 -0.04 0.02" euler="0 0 0" fovy="70"/>
```
Adjust `pos`/`euler` until the view matches the real wrist camera (the jaws visible at the
edge of the image).

**Tip:** in the viewer, the **Rendering** panel lets you switch to each named camera to check it.

Match `fovy` to your real cameras (check the camera's spec sheet; 60-80° is typical for USB cameras).

✅ **Checkpoint:** switching to `front` shows the scene ahead; `wrist` shows the gripper jaws.

---

## 9. Camera + tag test script (3:00 - 3:15)

`tools/test_cameras.py`:
```python
import mujoco, cv2

model = mujoco.MjModel.from_xml_path("scene.xml")
data = mujoco.MjData(model)
mujoco.mj_forward(model, data)

renderer = mujoco.Renderer(model, 480, 640)
aruco = cv2.aruco.ArucoDetector(
    cv2.aruco.getPredefinedDictionary(cv2.aruco.DICT_4X4_50),
    cv2.aruco.DetectorParameters())

for cam in ["front", "wrist"]:
    renderer.update_scene(data, camera=cam)
    img = cv2.cvtColor(renderer.render(), cv2.COLOR_RGB2BGR)
    cv2.imwrite(f"{cam}.png", img)
    corners, ids, _ = aruco.detectMarkers(cv2.cvtColor(img, cv2.COLOR_BGR2GRAY))
    print(cam, "tags found:", None if ids is None else ids.flatten().tolist())
```
Run it with the robot facing tag 0 (set the base start `pos` so it does).

| Problem | Fix |
|---|---|
| Tag seen but not detected | The texture may be mirrored: flip the PNG left-right (`cv2.flip(img, 1)`) and try again |
| Tag too small | Move the robot closer or make the tag bigger |
| Black image (Linux, no screen) | Run with `MUJOCO_GL=egl` |

✅ **Checkpoint:** `front.png` and `wrist.png` are saved, and the script prints `tags found: [0]`.

---

## 10. Do the task by hand with sliders (3:15 - 3:40)

Using the viewer's **Control** sliders:
1. Drive the base so the robot faces tag 0 at the parking distance.
2. Open the gripper, move the arm down to the pink cube, close the gripper.
3. Lift and slide the scoop under a packet, lift it.
4. Drive to tag 1 (pot), tilt the wrist to dump the packet into the pot.
5. Drive back, put the scooper on the platform, open the gripper.

Write down the slider values at key poses (rest, above cube, grasp, scoop, dump). These become
the reference poses for scripted demos later.

| Problem | Fix |
|---|---|
| Cube slips out of the gripper | Raise cube `friction` (e.g. 2.0); check `impratio="10"`; raise gripper `kp` |
| Packet slides off the scoop | Raise packet friction; make the scoop walls taller |
| Packet falls through the scoop | Make collision boxes thicker (≥ 2 mm half-size) |
| Arm can't reach the cube | Platform height or distance doesn't match the real setup: re-measure |

✅ **Checkpoint:** you completed one full cycle by hand in the simulator.

---

## 11. Wrap up (3:40 - 4:00)

1. Save a copy: `scene_v1.xml`.
2. Note the **robot start pose** and the **key arm poses** (from step 10).
3. Write down every issue you saw (slipping, jitter, wrong sizes) for the next session.
4. Take screenshots of the scene and both camera views.

✅ **Final result after 4 hours:** a working MuJoCo scene with LeKiwi, platform, sugar packets,
scooper, pot, ArUco tags and both cameras, tested by hand.

---

## 12. Next session (after the 4 hours)

1. **Gym environment:** wrap `scene.xml` in a Python environment class (`reset`, `step`,
   observations = `front` + `wrist` images + joint angles, actions = arm targets + base velocities).
2. **Sim teleop:** control the sim arm with your real leader arm, or a keyboard/gamepad.
3. **Scripted demos:** use the key poses from step 10 plus ArUco driving to auto-generate
   hundreds of demos with randomized positions, lighting and colours.
4. **Save demos as a LeRobot dataset** (same camera names and action format as the real robot).
5. **Train ACT** on sim data, test in sim, then mix sim + real demos for the real robot.
6. **Optional RL:** reward = packet inside the pot (easy to check in sim from the packet's
   position).

---

## Sources
- LeKiwi repo (URDF from CAD for simulation): https://github.com/SIGRobotics-UIUC/LeKiwi
- SO-101 official models (`Simulation/SO101`): https://github.com/TheRobotStudio/SO-ARM100
- SO-101 MuJoCo model as a Python package: https://pypi.org/project/robot-descriptions
- MuJoCo documentation (MJCF reference, URDF import): https://mujoco.readthedocs.io
