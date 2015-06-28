##Summary

This article describes how to trace large number of rays in Zemax OpticStudio using PyZDDE.

Note: _Although the DDE extension has been superseded by the new .NET based extension, Zemax will most likely retain the DDE interface for the foreseeable future._

##Introduction

The array tracing module provides an easy interface to the user for tracing large number of rays as specified in the OpticStudio manual. This module, called ``arraytrace``, is rather independent of the other parts of PyZDDE, and it can be used as a “standalone” module on its own. One can achieve significant speed improvements for tracing large number of rays via extensions using the array ray tracing feature provided by OpticStudio. Figure 1 compares the execution time for tracing a large set of rays using array ray tracing with the total execution time for tracing the same number of rays using single trace per DDE call. We have observed over 200x speed improvements for tracing around 10,000 rays. The factor of improvement in execution time also seems to increase with increase in the number of rays.
 
The next section briefly explains the interface functions provided by the module. Following the interface section we demonstrate the performance gains we observed in our experiments using array ray tracing.  We then provide four examples that demonstrate the use these functions. A short description about the implementation of the array tracing module is provided at the end of the article. 

##Interface

The OpticStudio manual describes five modes of operation for tracing large number of rays. Essentially, array ray tracing involves creating a data structure that specifies the rays and passing it to OpticStudio in a single DDE call. OpticStudio traces the rays and sends the traced data back to the client using the same data structure. For details, please refer to the section “Tracing large number of rays” under the “Extensions” chapter of the manual. The ``arraytrace`` module in PyZDDE supports all the five modes of array ray tracing using two core functions and five additional helper functions. They are briefly described here.
  
The two core functions in ``arraytrace`` module are as follows:

1. ``zArrayTrace()`` – function for passing an array of ray data structures to OpticStudio  
2. ``getRayDataArray()`` – function to create the ray data structure array (the array of DDERAYDATA structure as described in the OpticStudio manual).

We can use the above two functions in a Python script for tracing rays in any of the five modes. In order to do so, we create the ray data structure array (DDERAYDATA) using ``getRayDataArray()``, fill up the ray data structure array with the appropriate parameters of the rays, and pass the array to OpticStudio using ``zArrayTrace()``. Once the function returns, we need to parse the appropriate data from the array based on the mode. Although the above functions are available to the user, the additional helper functions in the ``arraytrace`` module (described below) make the above process easier by hiding the complexity of ray data array creation and parsing. Each of these functions accept ray specifications as Python lists and returns the appropriate traced data as Python lists. The helper functions are as follows:

1. ``zGetTraceArray()`` – traces an array of rays defined by normalized field and pupil coordinates, similar to ``zGetTrace()`` that traces one ray per DDE call. 
2. ``zGetTraceDirectArray()`` – traces an array of rays defined by the coordinates and direction cosines at a starting surface, similar to ``zGetTraceDirect()`` that traces one ray per DDE call. 
3. ``zGetPolTraceArray()`` – for tracing polarized rays defined by normalized field and pupil coordinates, which is similar to ``zGetPolTrace()`` that traces one ray per DDE call. 
4. ``zGetPolTraceDirectArray()`` – for tracing polarized rays defined by the coordinates and direction cosines at a starting surface, which is similar to ``zGetPolTraceDirect()`` that traces one ray per DDE call. 
5. ``zGetNSCTraceArray()`` – traces a single ray inside a non-sequential group. Rays may split or scatter into multiple paths. The function returns the entire tree of ray data containing split and/or scattered rays. 

Please review the examples below to see how the above functions work. 

##Performance

As a measure of performance gain, Figure 1 compares the execution time for tracing large set of rays using array ray tracing with the total time required for tracing the corresponding set of rays that were traced using ``zGetTrace()`` (i.e. using a DDE call for every ray) for multiple sets of rays.  We have used the standard Cooke Triplet 40 degree field lens file for this experiment. Please note that execution times will vary depending upon the specific system’s hardware and software configuration.  

[placeholder for Figure 1]

The y-axis, which represents the execution time in milliseconds, is logarithmically scaled. The x-axis denotes the number of rays traced. The solid lines represent the execution times on a 64-bit Win 7 running on 1.30GHz Intel® Core™ i5 (2 physical cores,  4 processors with HTT) with 16.0GB RAM and solid state memory. The dashed lines show execution times on a 64-bit Win 7 running on 1.73 GHz Intel® Core™ i7 (4 physical cores,  8 processors with HTT) with 8.0GB RAM and traditional HDD. The better performance in the dual-core i5 machine over the quad-core i7 machine is (most likely) due to the larger RAM and solid-state memory in the former. ``zGetTrace()`` makes a DDE call from Python to OpticStudio for every single ray traced. ``zGetTraceArray()``, which is the array-based equivalent of ``zGetTrace()``, accepts lists of ray parameters, creates the appropriate ray data structure and request OpticStudio to trace the rays in a single DDE call. As described earlier, ``zArrayTrace()`` is the core function that passes the ray data structure array to OpticStudio. It is used by ``zGetTraceArray()`` and other helper functions such as ``zGetTraceDirectArray()``, ``zGetPolTraceArray()``, etc. in the ``arraytrace`` module. The helper functions tend to be are slightly slower compared to ``zArrayTrace()`` because of the use of Python lists for passing ray parameters. The plot shows that there is a significant advantage of using array tracing functions for tracing large number of rays. For example, in our experiments, tracing 10609 rays using ``zArrayTrace()`` took about 0.53 seconds compared to 1 minute 52 seconds required for tracing the same number of rays using ``zGetTrace()``. That is over 200x improvement in performance. The graph also shows that while the execution time linearly increases with the number of rays for ``zGetTrace()`` function (traces a single ray per call), it remains quite steady with increase in the number of rays using the array ray tracing feature. Also, it must be kept in mind that speed is especially not a forte of Python. An extension using pure C-language (e.g. the ``ArrayDemo.c`` extension sample that is shipped with OpticStudio) takes under 50 milliseconds to trace 10500 rays. However, code development in Python is much faster, easier, and arguably much less error prone than writing code in C.

##Examples
Here we present few examples of the array ray tracing functions from the ``arraytrace`` module in PyZDDE. 

###Example 1

The first example we consider emulates the “ArrayDemo.c” demo provided by OpticStudio. This will also allow us to verify the output of the core function with the reference provided by OpticStudio. Additionally, it demonstrate the use of the two core functions – ``zArrayTrace()`` and ``getRayDataArray()``. Note that the ``arraytrace`` module is standalone that can be used without creating an explicit DDE link. This is because the ``zArrayTrace()`` function creates a separate DDE link for passing and retrieving ray data to/from OpticStudio. The ray tracing is performed on a lens file present in the lens-data-editor (LDE) in OpticStudio. In this example, we use the zdde module only for loading and pushing the lens file into the LDE, which could have been done manually as well.  The Python script for tracing 441 rays is shown below. Several of the ray traced data are outputted to a text file called ``arrayTraceOutput.txt``.   

```python
from __future__ import print_function, division
import pyzdde.arraytrace as at  # Module for array ray tracing
import pyzdde.zdde as pyz       # PyZDDE
from os import path
from math import sqrt as sqrt

# load Cooke triplet zmx file
zmxfile = 'Cooke 40 degree field.zmx'
ln = pyz.createLink()
filename = path.join(ln.zGetPath()[1], "Sequential\Objectives", zmxfile)
ln.zLoadFile(filename)
ln.zPushLens(1) 
numRays = 21**2  # 441 rays will be traced
radius = int(sqrt(numRays)/2)

# create the ray data structure array
rd = at.getRayDataArray(numRays, tType=0, mode=0, endSurf=-1)

# fill the rest of the ray data array
k = 0
for i in range(-radius, radius + 1, 1):
    for j in range(-radius, radius + 1, 1):
        k += 1
        rd[k].z = i/(2*radius)   # px
        rd[k].l = j/(2*radius)   # py
        rd[k].intensity = 1.0
        rd[k].wave = 1

# trace the rays
ret = at.zArrayTrace(rd, timeout=5000)

# write the ray trace data into a file
outputfile = "C:\\tmp\\arrayTraceOutput.txt"
if ret==0:
    k = 0
    with open(outputfile, 'w') as f:
        f.write("Listing of Array trace data\n")
        f.write("{:^7} {:^7} {:^7} {:^15} {:^15} {:^9} {:^9} {:^9} {:^6}"
                " {:^7} {:^7} {:^7} {:^7} {:^7} {:^7} {:^7}\n"
                .format('px', 'py', 'error', 'xout', 'yout', 'l', 'm', 'n', 
                        'opd', 'Exr', 'Exi', 'Eyr', 'Eyi', 'Ezr', 'Ezi', 'trans'))
        for i in xrange(-radius, radius + 1, 1):
            for j in xrange(-radius, radius + 1, 1):
                k += 1
                line = ("{:7.3f} {:7.3f} {:5d} {:15.6E} {:15.6E} {:9.5f} "
                        "{:9.5f} {:9.5f} {:7.3f} {:7.3f} {:7.3f} {:7.3f} "
                        "{:7.3f} {:7.3f} {:7.3f} {:7.4f}\n"
                        .format(i/(2*radius), j/(2*radius), rd[k].error,
                                rd[k].x, rd[k].y, rd[k].l, rd[k].m, rd[k].n,
                                rd[k].opd, rd[k].Exr, rd[k].Exi, rd[k].Eyr,
                                rd[k].Eyi, rd[k].Ezr, rd[k].Ezi, rd[k].intensity))
                f.write(line) 
else:
    print("There was some problem in ray tracing")
# cleanup and close
ln.zNewLens(); ln.zPushLens()
ln.close()
```

Here is a partial output from the file ``arrayTraceOutput.txt``:

```
Listing of Array trace data
 px       py     error       xout          yout           l        m           n     opd      Exr      Exi     Eyr     Eyi     Ezr   Ezi   trans 
 -0.500  -0.500     0   -2.985686E-03   -2.985686E-03   0.05014   0.05014   0.99748  64.711   0.000   0.000   0.000   0.000  -1.000   0.000  1.0000
 -0.500  -0.450     0   -3.529811E-03   -3.176830E-03   0.05013   0.04511   0.99772  64.711   0.000   0.000   0.000   0.000  -1.000   0.000  1.0000
 -0.500  -0.400     0   -4.037443E-03   -3.229955E-03   0.05012   0.04009   0.99794  64.711   0.000   0.000   0.000   0.000  -1.000   0.000  1.0000
 -0.500  -0.350     0   -4.501208E-03   -3.150846E-03   0.05011   0.03508   0.99813  64.711   0.000   0.000   0.000   0.000  -1.000   0.000  1.0000
 -0.500  -0.300     0   -4.914870E-03   -2.948922E-03   0.05010   0.03006   0.99829  64.711   0.000   0.000   0.000   0.000  -1.000   0.000  1.0000

```

We have compared the above output to that produced by “ArrayDemo.c” and found them to match. 




      