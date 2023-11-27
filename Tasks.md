Tasks that need to be done during the project:

## Quadcopter

### Choose Hardware
> - drone frame
> - flight controller (directly connected to motor)
> - additional computer (connected to flight controller)

### Hardware assembly
> - general wiring (connect battery to escs and flight controller)
> - first step: without additional computer
> - second step: include additional computer with camera

## Analyzing Software

### Visualize body pose
> - switch between video inputs
> - perform pose detection on videos
> - save annotated videos

### Analyze video frames
> - calculate parameters (knee / arm angle, ground contact yes/no, etc.)

### Save paramters
> - calculate parameters (knee / arm angle, ground contact yes/no, etc.)
> - save thoe parameters frame-wise

### Load evaluated videos
> - load videos that were already analyzed
> - read in related parameter file
> - visualize data in GUI