# Undercarriage

## Motor Driver

### Arduino

Motordriver used

[Arduino Code](https://github.com/hackffm/SpaceShuttle/tree/master/stacks/undercarriage/src/SpaceShuttleDrive) on the motor driver recieves through Serial over USB the commands directly from the drivery.py

### Websocket

on a Raspperry Pi 3 runs [driverpy](https://github.com/hackffm/SpaceShuttle/tree/master/stacks/undercarriage/src/raspi/python) to offer a websocket and forwards the messages to the arduino motor driver-

Listening on port 9090

## Webui

the [webui](https://github.com/hackffm/SpaceShuttle/tree/master/stacks/undercarriage/src/webui) does provide a simple interface to directly control the Undercarriage