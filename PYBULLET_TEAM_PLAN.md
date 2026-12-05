# EcoPlant | Three-hour simulation and hardware plan

[Claim one role on GitHub](https://github.com/adityamourya6/ecoplant-lekiwi/issues/1). Persons 1 and 2 own PyBullet. Persons 3 and 4 deploy on the physical LeKiwi SO-101.

**Demo:** Park the base, grasp the scooper by its pink cube, slide the scoop under one packet, carry it over the pot, tip, and return home. Use inverse kinematics (IK) to find joint targets for the scoop path and forward kinematics (FK) to check the resulting tool pose. Control the gripper separately. ACT training is outside this three-hour plan.

**Agree in the first 10 minutes:** Persons 1 and 3 define the arm-base frame, axes, joint names and signs, and units (metres and radians in shared code). Define the tool frame at the scoop lip and measure its offset from the gripper when grasped. Use the gripper frame for approach and grasp. For scooping and pouring, target the lip position and the tilt needed for each phase. Leave unnecessary orientation components free. Persons 2 and 4 agree on station locations relative to the parked base and a shared sequence: home, pre-grasp, grasp, lift, scoop, carry, tip, return. Each pair validates its own waypoints.

## Person 1 | Simulation: robot model and FK/IK

Branch `sim-kinematics`. Own the PyBullet robot loader and kinematics.
- **Hour 1:** Load the fixed-base URDF, identify the arm joints and gripper link, and check joint limits. With Person 3, confirm what positive motion means at each joint. Show the gripper frame at home.
- **Hour 2:** Give Person 2 a function that takes a tool target and returns arm joint targets or an unreachable result. Seed IK from the current pose and check limits and FK position/tilt error before accepting a solution.
- **Hour 3:** Inspect missed targets with Person 2. Record the failed phase and achieved pose so the hardware pair knows which targets need local checks.
- **Done when** the simulation reaches the approach, scoop and tip targets from home and flags an out-of-reach test target.

## Person 2 | Simulation: scene and planting sequence

Branch `sim-task`. Own the PyBullet scene, sequence runner and simulation score.
- **Hour 1:** Build the platform, packet, pink-handled scoop and hollow pot. Use Person 4’s measurements as they arrive. Verify that the packet settles on the platform and fits in the scoop.
- **Hour 2:** Connect Person 1’s IK to the named phases, with explicit gripper open/close commands. Watch the approach, scoop and carry in the viewer. Share base-relative target poses and tool-frame names with Person 4.
- **Hour 3:** Reset and attempt three cycles. Record packet-in-pot outcomes, elapsed times and any failed phase. Save one simulation clip. Add camera views only if the cycle is already repeatable.
- **Done when** one command runs the simulated sequence and reports observed simulation outcomes.

## Person 3 | Hardware: deployment and arm control

Branch `hw-control`. Own connection, calibration, joint mapping, and all motor commands during tests.
- **Hour 1:** Connect to the SO-101 with the team’s working controller, verify calibration, and read the resting joint positions. Check joint direction and units one joint at a time. Confirm how to stop motion before testing the sequence.
- **Hour 2:** Implement the hardware adapter for reading joints, moving to a validated target, and opening the gripper. Check FK against measured tool positions. Test short IK moves in clear space, with joint limits and small motion increments, before approaching the props.
- **Hour 3:** Run Person 4’s locally measured targets one phase at a time, then chain the verified phases. Stop on unexpected motion or an unreachable target and record the phase.
- **Done when** the real arm can move from home to a measured pre-grasp pose and return repeatably, and you can report which later phases ran on hardware.

## Person 4 | Hardware: workstation, waypoints and live demo

Branch `hw-demo`. Own physical layout, measured targets, trial log and demo recording.
- **Hour 1:** Park the base, mark repeatable starting locations, and measure platform height, handle pose, scoop offset and pot opening relative to the arm base. Send dimensions to Person 2 and tool offsets to Persons 1 and 3.
- **Hour 2:** With Person 3 operating the arm, validate clearance above each prop and adjust local pre-grasp, scoop, carry and pour targets. Check that the handle seats consistently and the lip gets under the packet.
- **Hour 3:** Reset the props between runs. Aim for three physical trials; log actual attempts, successes, time, and failed phase. Count success when the released packet settles inside the pot. Record the demo and label physical and simulated results separately.
- **Done when** another teammate can recreate the layout from the measurements and the team can show what the physical robot achieved.

**Checkpoints:** At minute 60, compare coordinate frames, tool offsets and layout. At minute 120, each pair demonstrates its furthest working phase and identifies the first failure. Use the final hour to repeat working cycles and capture results. If hardware is behind, demonstrate the verified physical phases alongside the full simulated attempt.
