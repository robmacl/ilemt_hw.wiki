# About ILEMT

The In-Loop Electro-Magnetic Tracker is a project to develop an open design for an electromagnetic position tracker.  While we are developing this for use in robotic microsurgery, ILEMT-based designs should be useful for a wider range of purposes such as virtual reality and biomedical measurements.  This is a research project funded by the US National Institute of Health.

## What is an Electro-Magnetic Tracker?
Motion trackers measure the position (XYZ) and orientation (roll, pitch, yaw) of a sensor. Like motion capture systems, they are often used to measure human motion, but the emphasis us more on precise measurements of one or a few parts at a smaller scale. You can think of a position tracker as a portable coordinate system. One part is fixed, defining the coordinate system used to measure the moving part (sensor).

Some trackers work optically (using cameras), but they require an unobstructed sight-line, and are not easily scaled to kilosample/second measurement rates. An electromagnetic tracker operates using several magnetic fields created by a fixed assembly of source coils which are measured by the moving sensor.

## What is Different About ILEMT?
Proprietary EMT products have been available since the 1980's. We hope ILEMT will create interest because of its open design, but the main reason for the project is to develop a tracker that has significantly better speed/noise performance than commercial products.  Although commercial EMTs advertise output rates of 100's of samples/sec, the actual bandwidth is often reduced to only a few Hz, in order to reduce noise.

The reference hardware design is performance optimized, not cost-optimized, but it would not be too difficult to create a more cost-optimized version by using cheaper ADCs, etc.
