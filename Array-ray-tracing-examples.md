The array ray tracing module ``pyzdde.arraytrace`` provides useful functions for performing bulk ray tracing as described in the Zemax manual. 


## Examples: 

Please note that if the example is present in the *PyZDDE/Examples* directory, only a link to the source code is provided here. 

***

#### Example 1: Basic array tracing example 

##### Code 
[Code in PyZDDE/Examples/Scripts/ directory](https://github.com/indranilsinharoy/PyZDDE/blob/master/Examples/Scripts/arrayTraceSimple.py)

Description: A simple example that demonstrates the use the functions ``getRayDataArray()`` and ``zArrayTrace()`` in the module pyzdde.arraytrace -- the former function helps in creating a ray data structure array, and the later function sends the ray data to Zemax (through c) for tracing. This example emulates the "ArrayDemo.c" example provided by Zemax/OpticStudio.

##### Output

The traced data is put into text file named "arrayTraceOutput.txt". A partial output from the text file is shown below:

```
Listing of Array trace data
     px      py error            xout            yout         l         m         n    opd    Exr     Exi     Eyr     Eyi     Ezr     Ezi    trans
 -0.500  -0.500     0   -2.985686E-03   -2.985686E-03   0.05014   0.05014   0.99748  64.711   0.000   0.000   0.000   0.000  -1.000   0.000  1.0000
 -0.500  -0.490     0   -3.097035E-03   -3.035095E-03   0.05013   0.04913   0.99753  64.711   0.000   0.000   0.000   0.000  -1.000   0.000  1.0000
 -0.500  -0.480     0   -3.207192E-03   -3.078905E-03   0.05013   0.04813   0.99758  64.711   0.000   0.000   0.000   0.000  -1.000   0.000  1.0000
 -0.500  -0.470     0   -3.316087E-03   -3.117121E-03   0.05013   0.04712   0.99763  64.711   0.000   0.000   0.000   0.000  -1.000   0.000  1.0000
 -0.500  -0.460     0   -3.423649E-03   -3.149757E-03   0.05013   0.04612   0.99768  64.711   0.000   0.000   0.000   0.000  -1.000   0.000  1.0000
 -0.500  -0.450     0   -3.529811E-03   -3.176830E-03   0.05013   0.04511   0.99772  64.711   0.000   0.000   0.000   0.000  -1.000   0.000  1.0000
...
```

***

#### Example 2: Non sequential array trace demo 

Description: This example demonstrates the function ``zGetNSCTraceArray()`` in the module ``pyzdde.arraytrace`` for performing NSC ray tracing. It emulates the "NSCTraceDemo.c" external program that is shipped with Zemax/OpticStudio. 

##### Code 
[Code in PyZDDE/Examples/Scripts/ directory](https://github.com/indranilsinharoy/PyZDDE/blob/master/Examples/Scripts/arrayTraceNSCdemo.py)

##### Output
(The program assumes that an appropriate lens design file is already loaded into the LDE)


***

#### Example 3: SpiralSpot plot 

##### Code 
[Code in PyZDDE/Examples/Scripts/ directory](https://github.com/indranilsinharoy/PyZDDE/blob/master/Examples/Scripts/plotSpiralSpotUsingArrayTrace.py)

##### Output