# Noodlr

A class project: a VEX IQ robot built to make instant noodles: take the seasoning packet out of the cup, wait for a kettle to boil, pour the water and count down the cook time.

> Status: the project never completed a full cup of noodles end to end. The individual steps (boil detection, packet removal, kettle pouring) were built and tested separately, and the calibration mode was made to tune them. The write-up below describes the design.

Built by Kadir Alpay, Sidhant Mehra, Alexandre McLenaghen and Andrew Saweras.

## How it works

The program (`Noodlr.iqcpp`, VEXcode IQ C++) runs on a VEX IQ Gen 2 Brain with three motors and an optical sensor:

| Device | Port | Job |
|---|---|---|
| `gripMotor` | 1 | opens and closes the gripper |
| `circMotor` | 2 | swings the gripper into and out of the cup |
| `kettleMotor` | 12 | tips the kettle to pour |
| `optic` | 11 | watches the kettle's indicator light (blue or cyan while heating) |

One run:
1. **`waitBoil()`**: the user turns the kettle on and presses the check button. The optical sensor must see the heating light, then wait until it disappears (checked three times in a row, 180 s timeout).
2. **`removePacket()`**: the gripper swings into the cup, opens, closes until motor stall detection says it is holding the packet, and swings out.
3. **`pourWater()`**: tips the kettle to a set angle, holds, then raises it again. If the kettle sticks, it retries at full speed and asks for manual help.
4. A 3 minute cook timer runs, then the menu offers another run.

Each step returns success or failure, so one failure stops the whole sequence.

## Menu and calibration

The Brain's left, right and check buttons drive an on-screen menu. A **calibration mode** lets you test steps on their own, read the optical sensor live, and adjust the gripper and rotation angles and speeds and the stall threshold without reflashing.

## Run

Open `Noodlr.iqcpp` in VEXcode IQ (text mode, Gen 2 Brain), match the device ports above, and download it to the Brain.
