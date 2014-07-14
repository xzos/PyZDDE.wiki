***

### July 13, 2014: Updated to version 0.8.0

The following functions (27) were added in this release:

##### Analysis functions:
* ``zGetPSFCrossSec()``,
* ``zModifyFFTPSFSettings()``,
* ``zSetFFTPSFCrossSecSettings()``,
* ``zSetHuygensPSFCrossSecSettings()``,
* ``zModifyHuygensPSFCrossSecSettings()``,
* ``zGetPSF()``, 
* ``zSetFFTPSFSettings()``,
* ``zModifyFFTPSFSettings()``,
* ``zSetHuygensPSFSettings()``,
* ``zModifyHuygensPSFSettings()``,
* ``zGetMTF()``,
* ``zSetFFTMTFSettings()``,
* ``zModifyFFTMTFSettings()``,
* ``zSetHuygensMTFSettings()``,
* ``zModifyHuygensMTFSettings()``,
* ``zGetImageSimulation()``,
* ``zSetImageSimulationSettings()``,
* ``zModifyImageSimulationSettings()``,

##### Other functions:
* ``readBeamFile()`` [thanks to @CatherineH ([github](https://github.com/CatherineH))],
* ``writeBeamFile()`` [(thanks to @CatherineH [github](https://github.com/CatherineH))],
* ``zGetNumField()``, 
* ``zGetNumSurf()``, 
* ``zGetNumWave()``, 
* ``zGetImageSpaceNA()``, 
* ``zGetIndexPrimWave()``, 

These functions (more shall be added in future) are utility functions to quickly create simple optical systems
* ``zMakeIdealThinLens()`` (in ``pyzdde.systems module``),
* ``zMakeIdealCollimator()`` (in ``pyzdde.systems module``),

##### Function name changes:
``zCalculateHiatus()`` to ``zGetHiatus()``

##### Other changes
* long parameter names for some functions were shortened for better interactivity.
* several internal helper functions (in addition to the above) were added to support the above functions.   

***

### June 21, 2014: Updated to version 0.7.7
* Added 3 functions for Physical Optics Propagation (POP) analysis. Big thanks to @CatherineH [[github](https://github.com/CatherineH)]. The functions added are `zGetPOP()`, `zSetPOPSettings()`, and `zModifyPOPSettings()`.  
* Although there were no API changes, there is a slight chance that code using earlier versions of PyZDDE may break. This is because of the code clean-up that has happened. Specifically, the parameter names of the following functions were shortened:
    * `zGetMetaFile()` :: `settingsFileName` to `settingsFile`
    * `zGetTextFile()` :: `settingsFileName` to `settingsFile`
    * `zCalcuateHiatus()` :: `txtFileName2Use` to `txtFile`
    * `zGetSeidelAberration()` :: `txtFileName2Use` to `txtFile`
    * `ipzCaptureWindow()` :: `settingsFileName` to `settingsFile`

***

### May 11, 2014: Updated to version 0.7.6
* Added helper functions to easily and quickly create and close DDE communication link objects. Interface functions added include pyz.createLink(), pyz.closeLink() and link.close(). 
So now, instead of calling `ln = pyz.PyZDDE()` and then `ln.zDDEInit()`, the user can just call `pyz.createLink()` which will instantiate a PyZDDE object, initialize it and return the object. For closing communication the user can either call `ln.close()` (which is a method bound to the particular DDE link instance) or call `pyz.closeLink(link=None)`. This method allows the user to close a particular link (if there are 2 simultaneous links) or close all live links. It is recommended to use these methods for creating and closing links as they are easy and quick to use and manages all the creation and cleaning of link objects for you.
Note that existing programs will not break because internally these helper functions use the existing API for creating and closing DDE links.
* Renamed `ipzCaptureWindow2()` to `ipzCaptureWindow()` because `ipzCaptureWindow2()` is a better function and was used most often. Again, as above, existing code using `ipzCaptureWindow2()` will not break because the function remains defined and just re-directs calls to `ipzCaptureWindow()`. Renamed the low quality image capture function (originally named as `ipzCaptureWindow()`) to `ipzCaptureWindowLQ()`.
* Code re-factoring in several places to make the logic better and more Pythonic.
* Several `zGetxxx` functions were modified to return namedtuples instead of tuples for better human understanding. (Not all functions are converted; this will be an ongoing process for some time)
* Bug fix. A bug was introduced in the previous version (v0.7.5) in function `spiralSpot()` when the list comprehensions were converted to generator expressions for better memory efficiency. The generated values of 'theta' were getting consumed at twice the rate of consumption of 'r' since both 'r' and 'pXY' were requesting for 'theta' from the same source. It has been fixed. 

***

### May 05, 2014: Updated to version 0.7.5
* Added support for using Unicode text encoding in Zemax (using two module level functions `setTextEncoding` and `getTextEncoding`)
* Fixed issue #24 [link](https://github.com/indranilsinharoy/PyZDDE/issues/24) to support extended ASCII characters.
* API change of the function `zPushLens`: The argument "updateFlag" was changed to just "update". Less tying is good for interactive programming. 

***

### Apr 19, 2014: Updated to version 0.7.4
* Added support for Python 3.3 and above along with Python 2.7
* Removed using PyWin32 for DDEML communication. PyZDDE will only use ddeclient. 

***

### Apr 16, 2014: Updated to version 0.7.3
* Bug fix in functions `zGetSystemProperty` and `zGetPolTraceDirect`.

***

### Mar 21, 2014: Updated to version 0.7.2
* Added ability to set timeout value both globally to all functions for communicating with ZEMAX and individually for some functions which may require higher value of timeout.
* Moved dde request handling from PyWin32 to `dde_backup` module in pyzdde (this is now the default behavior) as PyWin32 dde requests didn't allow to change dde timeout value.  
* Couple of figure handling utility functions added for quick handling of image arrays.

***

### Feb 16, 2014: Updated to version 0.7.0
* Added backup `dde` module that can be used by PyZDDE if pywin32's `dde` module results in import error.   

***

### Feb 14, 2014: Updated to version 0.6.0
* Feature addition - option to return pixel array of graphical analysis windows using `ipzCaptureWindow2` instead of embedding figure into an IPython notebook or QtConsole.
* Couple of bug-fixes. 

***

### Jan 22, 2014: 
* Published Zemax knowledge-base article "[Talking to ZEMAX from Python using PyZDDE](http://kb-en.radiantzemax.com/KnowledgebaseArticle50298.aspx)"

***