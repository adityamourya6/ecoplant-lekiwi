# PyBullet team plan

[Choose your role on the signup issue](https://github.com/adityamourya6/ecoplant-lekiwi/issues/1). Read the claims and comment with one open role.

**Three-hour demo:** Park the LeKiwi while the SO-101 grips the scooper by its pink cube, slides it under one packet, and tips the packet into a pot. Use metres and Z-up. Keep both stations within reach. Each person owns a branch. If you use a fork, open your pull request against this repository's main branch.

## Person 1 — Robot arm and gripper

Branch `robot-arm` · Files `robot.py`, `assets/robot/`

- **Hour 1:** Load the LeKiwi URDF with the base fixed. Add shoulder, elbow, wrist, and gripper sliders. Give Person 3 the gripper link name and Person 4 a function that accepts joint targets.
- **Hour 2:** Work with Person 2 in the combined scene. Grip the pink cube, lift the scoop, slide it under the packet, and tip it over the pot. Record the joint values at each successful pose.
- **Hour 3:** Give Person 4 the poses in replay order. Watch the replay and adjust motions that drop the scoop or knock the pot.
- **Done when** Person 4 can replay the movements from the starting pose without touching the sliders.

## Person 2 — Platform, scooper, packet, and pot

Branch `scene-objects` · Files `scene.py`, `assets/scene/`

- **Hour 1:** Build a raised platform, one loose packet, a hollow pot, and a movable scooper with a 3 cm pink cube handle. Give the scoop a bottom, side walls, and an open front. Drop the packet into it to test the collision shapes.
- **Hour 2:** Place the handle within reach and leave room for the scoop to approach. Test with Person 1. Adjust the lip or starting position if the scoop pushes the packet away.
- **Hour 3:** Lock the layout. Give Person 4 the packet ID, the pot’s inside bounds, and a function that resets all loose objects to their starting poses.
- **Done when** the packet rests on the platform, fits in both the scoop and the pot, and returns to its starting position after each reset.

## Person 3 — Front camera, wrist camera, and tags

Branch `camera-vision` · Files `vision.py`, `assets/tags/`

- **Hour 1:** Generate ArUco tags 0 and 1. Render tag 0 in a standalone test scene and verify that the detector reads its ID from the image.
- **Hour 2:** Mount the front camera on the base and the wrist camera on the gripper link from Person 1. Place tag 0 at the platform and tag 1 at the pot. Check that the wrist view shows the jaws approaching the cube.
- **Hour 3:** Save a front image with a detected tag outlined and a wrist image during pickup. Give Person 4 the command to reproduce them.
- **Done when** another teammate can run the command, see both views, and read a detected tag ID. Keep the arm sequence runnable independently of vision.

## Person 4 — Integration, scoring, and presentation

Branch `demo-runner` · Files `demo.py`, `metrics.py`, `README.md`

- **Hour 1:** Create the shared entry point `python demo.py`. Own the simulation clock and reset button. Score a success when the released packet rests inside the pot. Test once inside and once outside.
- **Hour 2:** Merge the robot and scene work at minute 60. Run the combined scene while Persons 1 and 2 tune it. Replay Person 1’s poses and test a complete pickup-to-dump cycle.
- **Hour 3:** Run three attempts from reset. Log the outcome and elapsed time for every attempt. Record one demo video, add Person 3’s images, and put the launch command and measured results in the README.
- **Done when** another teammate can launch the demo with one command and report how many of the three simulated placements succeeded.
