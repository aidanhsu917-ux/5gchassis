**Institution:** The College of New Jersey, Electrical and Computer Engineering Department
**Course:** 1258-ELC470-D2: SPECIAL TOPICS ELEC/COMPUTER ENGINEERING: ANTENNA THEORY AND DESIGN
**Semester:** Fall 2025

# 5G Mobile Phone Antenna Altair FEKO Model
Note: this project is designed for **Altair FEKO 2020**
This project is comprised of a very simple model of a mobile phone, with 2 antennae from families that are commonly seen in mobile phones. 

1. Chassis shares the dimensions of the Samsung Galaxy A26
2. Bluetooth antenna @2.31 GHz
3. WiMax antenna @5.87 GHZ

## Testing Paradigm
Testing for all pairs of antennae used as transmitter or receiver (100 points, see "Future Improvements")

To View Simulation Results: 
1. Open *POSTFEKO* file
2. Select model in 3D view to view signal intensity
3. Open sources in polar plots to view side lobe power

**Sample Results:**

![3d display of signal intensity](docs/btOnly.png)

![reflection coeff vs. hz](docs/reflectCoeff.png)

![wrapped polar plots of singal power](docs/wimaxPolarWrap.png)

## Future Improvements
Hardware limitations played a significant part in adding latency to runs of the simulation, due to unoptimized testing paradigm. 
Tests will be redesigned to use symmetry, and highlight areas of interest. 
Locations of antennae will be adjusted to bring resonant frequency within 5% error margin. 
Chassis model will be updated for more accurate reflection profile. 
