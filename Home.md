# About ILEMT

The In-Loop Electro-Magnetic Tracker is a project to develop an open design for an electromagnetic position tracker.  While we are developing this for use in robotic microsurgery, ILEMT-based designs should be useful for a wider range of purposes such as virtual reality and biomedical measurements.  This is a research project funded by the US National Institute of Health.

## What is an Electro-Magnetic Tracker?
Motion trackers measure the position (XYZ) and orientation (roll, pitch, yaw) of a sensor. Like motion capture systems, they are often used to measure human motion, but the emphasis us more on precise measurements of one or a few parts at a smaller scale. You can think of a position tracker as a portable coordinate system. One part is fixed, defining the coordinate system used to measure the moving part (sensor).

Some trackers work optically (using cameras), but they require an unobstructed sight-line, and are not easily scaled to kilosample/second measurement rates. An electromagnetic tracker operates using several magnetic fields created by a fixed assembly of source coils which are measured by the moving sensor.

## What is Different About ILEMT?
Proprietary EMT products have been available since the 1980's. We hope ILEMT will create interest because of its open design, but the main reason for the project is to develop a tracker that has significantly better speed/noise performance than commercial products.  Although commercial EMTs advertise output rates of 100's of samples/s, the actual bandwidth is often reduced to only a few Hz, in order to reduce noise.  The current prototype is getting 20 microns peak-to-peak noise at 1500 samples/s (300 Hz bandwidth), and we plan to reduce this noise level 2-3x.

The In-Loop part of ILEMT comes from the goal of supporting easy integration into real-time control loops where latency (time delay) is crucial. The open design is very valuable here because it enable application code to run on the same compute hardware as the tracker signal processing.

The reference hardware design is performance optimized, not cost-optimized, but it would not be too difficult to create a more cost-optimized version by using cheaper ADCs, etc. Also, our source and sensor coil designs are aimed at measurement distance of 150-200 mm, but the measurement distance can be increased to the meter range by using larger source coils.
