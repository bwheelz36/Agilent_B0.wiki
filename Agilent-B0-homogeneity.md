This article attempts to summarize and comapre different sources of information on the Agilent magnet.
We have three measurement sources: 

1. Simulation data (FEM of the expected field)
2. Shimming data from when Agilent first installed the magnet, which was measured with a field camera
3. Data from the Siemens B0 mapping sequence

The current status of each of these is summarized below. 

# 1. Simulation data

This is the data from the coil data provided by Agilent.  In general, magnets as designed do not perfectly match magnets as built. Nevertheless, this gives a good indication of the theoretical B0. In particular the higher order harmonics are fairly inherent to the design, and represent an upper limit on the achievable homogeneity.

![](https://github.com/bwheelz36/Agilent_B0/tree/master/_resources/SimulatedHarmonics.png)


# 2. Shimming data from Agilent

This is data taken with a field camera by Agilent.

![](https://github.com/bwheelz36/Agilent_B0/tree/master/_resources/ProbePositions.png)
_field camera probe positions_

There are 12 points in each direction. I think in principle this means I should be able to do a 6th order fit, but I have only been able to do a 5th order successfully. The 5th order harmonics are below:

![](https://github.com/bwheelz36/Agilent_B0/tree/master/_resources/5thOrderBar.png)
_Harmonic fit_

![](https://github.com/bwheelz36/Agilent_B0/tree/master/_resources/5thOrder.png)

![](https://github.com/bwheelz36/Agilent_B0/tree/master/_resources/5thOrder_3D.png) 

# 3. B0 mapping data

Although we have taken this data, I have not yet completed an analysis in terms of spherical harmonics. 
My efforts so far are in the script [AnalyseB0MappingSequence](https://github.com/bwheelz36/Agilent_B0/blob/master/AnalyseB0MappingSequence.m)
I need to still construct a coordinate system from the dicom so I know the physical location of each data point.