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






      
