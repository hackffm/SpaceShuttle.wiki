# Undercarriage

## Motor Driver

[Makerbase](https://github.com/makerbase-mks/MKS-GEN_L) MKS GEN L 1.0

[Arduino Code](https://github.com/hackffm/SpaceShuttle/tree/master/stacks/undercarriage/src/SpaceShuttleDrive) on the motor driver recieves through Serial over USB the commands directly from the drivery.py

### Websocket

on a Raspperry Pi 3 runs [driverpy](https://github.com/hackffm/SpaceShuttle/tree/master/stacks/undercarriage/src/raspi/python) to offer a websocket and forwards the messages to the arduino motor driver-

Listening on port 9090

BOM

- 1x [Makerbase](https://github.com/makerbase-mks/MKS-GEN_L) MKS GEN L 1.0
- 4x Pololu DRV8825 Stepper Motor Driver Carrier, High Current
- 1x Raspberry PI 3
- 1x DC/DC Step-Down to 5V for Raspberry PI
- 2x Aluminumprofil 20x20 B-type 265mm
- 2x Aluminumprofil 20x20 B-type 365mm
- 4x Aluminumprofil 20x40 B-type 305mm
- 4x Cube connector 20 B-type
- 8x Bracket 20x20 B-type
- 4x Nexusrobot 100mm Mechanum Wheels
- 8x Kugellager für 8mm Axis
- 2x 8mm Axis

Screws, Nuts


## Webui

the [webui](https://github.com/hackffm/SpaceShuttle/tree/master/stacks/undercarriage/src/webui) does provide a simple interface to directly control the Undercarriage