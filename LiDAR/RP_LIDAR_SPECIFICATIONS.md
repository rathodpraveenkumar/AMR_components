# RP LIDAR A1

## SPECIFICATIONS 
- LIDAR Developed by SLAMTEC
- 360 deg Horizontal Range of view 
- 6m Radius Range or 12m Diameter range
- 5.5hz scanning rate and can be configured to 10hz maximum 
- - 5.5 Hz Is the scanning frequency of the Rp LiDAR
- 1450 sampling points each round at a frequency 5.5hz
- - 1450 LiDAR Beams per Rotation
- Laser Trinagulation measurement system
- 


## SYSTEM CONNECTION
- Clock Wise Rotation
- LIDAR Digital System power supply - 5V
- Motor System Power power supply - (5 - 10)V
- If the scanning Frequency is increased to 5.5hz ~ 10hz then the motor has to be supplied with a 9V   
- Clock wise scanning 
- communication interface - Serial port/USB or UART
- 

## MECHANISM
- RPLIDAR emits modulated infrared laser signal and the laser signal is then reflected by the object to be detected
- The RPLIDARS Vision Acquisition system samples the Returning signal 
- The DSP Is Responsible for Data Processing and returning the Distances and the Angle between the Lidar and the Obstacle
- 


## DATA OUTPUT 
- The RPLIDAR A1 will output the information of the scan in the following format  
    - Distance (mm) - Distance between the RPLIDAR and the sampling point
    - Heading (degree) - heading angle of the measurement with respect to the lidar heading
    - Quality (level) - Quality of the measurement
    - Start Flag (Boolean) - Flag of a new Scan
    - Contact SLAMTEC for further requirements
    - 


## MEASUREMENT PERFORMANCE 
- Distance Range (m) -  (0.15 - 6) RADIUS or (0.15 - 12) Diameter
- Angular Range (deg)
    - Horizantal - 0 - 360
    - Vertical/Scan Field flatness - (-1.5 - 1.5)  
- Angular Resolution (degree) - 1  
- sample duration (ms) - 0.125