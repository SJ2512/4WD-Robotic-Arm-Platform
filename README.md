# 4WD Car with a Robot Arm

> Early learning build, August 2025. A team project of three; I did the build and wiring.

A bought 4WD chassis and arm kit that I wired together, meant to drive around and pick things up.

![Complete setup](images/4wdcomplete%20setup.jpeg)

**Video:** https://youtu.be/FyKLOA-0i6s

## What the demo does

1. An object comes near the distance sensor.
2. The arm picks it up.
3. The car turns 180°.
4. The arm puts it down.

It is a fixed sequence. The code was AI-written and has since been deleted, so it is not in this repo.

## Parts

| Part | Qty |
|---|---|
| Arduino Mega 2560 | 1 |
| 4WD chassis kit with BO motors | 1 kit, 4 motors |
| Robot arm kit (generic) | 1 |
| MG90S servos | 4 |
| PCA9685 servo driver | 1 |
| TCA9548A I2C multiplexer | 1 |
| VL53L1X time-of-flight distance sensor | 1 |
| L298N motor driver | 2 |
| XL4015 buck converter | 2 |
| 3S Li-ion battery pack, 11.1 V, 5200 mAh | 1 |
| Lever connectors and fasteners | |

A wiring diagram is in `schematics/`.

## What worked and what didn't

- The arm servos were too weak to lift the arm reliably. I added rubber supports to take some of the load, and with them it lifted reliably.
- It picked up a 10 g cube.
- The drive motors did not follow the code properly. I suspect a floating ground somewhere in the wiring, but I never confirmed it.
- The car drove and the arm moved, but not together.

## What I learned

- Check that the servos can actually lift the arm.
- With this many wires, I could not check every connection, and faults were very hard to find.

![Arm close-up](images/4wd%20arm%20closeup.jpeg)
