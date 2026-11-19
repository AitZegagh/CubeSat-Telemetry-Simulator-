# CubeSat Telemetry Simulator

A small CubeSat simulator written in C, for Linux. A fake satellite sends telemetry to a ground station over TCP, and you can send commands back.

I made it over the summer to practice C, Linux and TCP sockets. All the data is simulated, there are no real sensors (yet).

## How it works

- **Satellite**: generates fake sensor data (temperature, battery, orientation), checks for faults, and sends a packet to the ground station.
- **Ground station**: receives the packets, displays them, saves them in `telemetry_log.csv`, and lets you type commands.

## Modes

- **ACTIVE**: normal mode.
- **LOW_POWER**: uses less battery and sends telemetry less often.
- **SAFE**: starts automatically if the battery is too low or the temperature too high. The satellite stays in it until things are back to normal.
- **IDLE**: telemetry is stopped.

## Commands

Type these in the ground station:

- `START`: start telemetry (ACTIVE mode)
- `STOP`: stop telemetry
- `ACTIVE`: normal mode
- `LOW_POWER`: low power mode
- `QUIT`: close everything

## Telemetry packet

Each packet is a line of comma-separated values: sequence number, timestamp, mode, temperature, battery, voltage, X/Y/Z orientation and fault status.

Example: `12,1786812345,ACTIVE,27.40,73.00,7.75,1.25,-2.10,184.30,0,0`

## Build and run

```
gcc -Wall -o ground_station ground_station.c ground_station_functions.c
gcc -Wall -o satellite satellite.c satellite_functions.c
```

Start the ground station first (it listens on port 5000), then the satellite in a second terminal:

```
./ground_station
./satellite
```

## Files

- `satellite.c`, `satellite_functions.c`, `satellite.h`: the satellite
- `ground_station.c`, `ground_station_functions.c`, `ground_station.h`: the ground station

## TODO

- Ground control UI: right now incoming packets mess up the command you're typing.
- Use real sensors and hardware.
- Add a solar charging feature when in the right orientation
