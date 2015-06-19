Welcome to the Wiki page of PyZDDE.

## Index

* [Getting started](https://github.com/indranilsinharoy/PyZDDE/wiki#getting-started)
* [Using PyZDDE interactively](https://github.com/indranilsinharoy/PyZDDE/wiki/Using-PyZDDE-interactively)
* [Using PyZDDE with IPython notebook] (https://github.com/indranilsinharoy/PyZDDE/wiki/IPython-notebook)
* [Array ray tracing examples](https://github.com/indranilsinharoy/PyZDDE/wiki/Array-ray-tracing-examples)
* [Why Python, and what if I have never coded in Python?](https://github.com/indranilsinharoy/PyZDDE/wiki/Why-Python,-and-what-if-I-have-never-coded-in-Python%3F)
* [List of helper functions in PyZDDE](https://github.com/indranilsinharoy/PyZDDE/wiki/List-of-helper-functions-in-PyZDDE)
* [Ways of using ipzCaptureWindow functions for embedding graphic analysis window from Zemax into IPython notebook](http://nbviewer.ipython.org/github/indranilsinharoy/PyZDDE/blob/master/Examples/IPNotebooks/WaysOfUsing_ipzCaptureWindow_functions.ipynb?create=1)
* [News and updates](https://github.com/indranilsinharoy/PyZDDE/wiki/News-and-updates)
* [Contributors](https://github.com/indranilsinharoy/PyZDDE/wiki/Contributors)
* [Projects using PyZDDE](https://github.com/indranilsinharoy/PyZDDE/wiki/Projects-using-PyZDDE)
* [TO DOs](https://github.com/indranilsinharoy/PyZDDE/wiki/TO-DOs)

***

## Getting started
[**Please note** _The amount of text in this page is not proportional to the amount of work required for getting started. The instructions here are as detailed as possible; the actual time of getting started is just a small fraction of the amount of text you see here_.]

### Downloading the PyZDDE Code

Currently, the PyZDDE toolbox is NOT in the form of a conventional Python package. In order to use it, please download the toolbox to a local directory. See the following set of instructions on how to quickly start using PyZDDE.

1. Link to PyZDDE repository @ GitHub https://github.com/indranilsinharoy/PyZDDE

2. Download a zipped copy of PyZDDE from the above link by clicking on "DOWNLOAD ZIP" as shown in the following figure:

  or just click here: [**DOWNLOAD**] 
(https://github.com/indranilsinharoy/PyZDDE/archive/master.zip)

  ![Github download panel](https://raw.github.com/indranilsinharoy/PyZDDE/master/Doc/Images/Image.png)

3. For the purpose of this example, we are going to unzip the PyZDDE toolbox under <font color='blue'><b>C:\ </b></font> drive. You may unzip it to any other directory of your choice. 

4. Rename "PyZDDE-master" to "PyZDDE"
 
  ![Rename folder](https://raw.github.com/indranilsinharoy/PyZDDE/master/Doc/Images/Image01.png)


  The unzipped directory structure of <font color='blue'><b>C:\PyZDDE</b></font> looks similar to the following picture (please note that few more files might have been added since this note was created):

  ![folder structure](https://raw.github.com/indranilsinharoy/PyZDDE/master/Doc/Images/Image02.png) 
     


### Using PyZDDE

In order to use PyZDDE in with your scripts, you need to import the ``zdde`` module. This requires that the Python interpreter is able to find PyZDDE (the folder ``PyZDDE``) in its search path. Normally when python packages are installed, they are added to the site-packages directory inside the main python directory (for example, in <font color='blue'>C:\Python27\Lib\site-packages\ </font>). Since the current version of PyZDDE toolbox is not "distributable" (something for the future), you need to tell the Python interpreter about its whereabouts. This can be done in several different ways. I have described three here; please use the one suitable for you (I have used option 1 along with EPD distribution, Anaconda, and WinPython 2.7.x, 64-bit): 


* [<font color='red'>Option 1</font>]: If you are using any of the Scientific Python distribution EPD/Canopy, Anaconda or WinPython, then create a Windows environment variable (under the "USER VARIABLES"!!) called 'PYTHONPATH' and set its value to the directory where the PyZDDE folder resides (for example, C:\PyZDDE;). Note that you can add more than one value to this variable separated by semi-colons. If you have any doubt please see this [stackoverflow](http://stackoverflow.com/questions/3701646/how-to-add-to-the-pythonpath-in-windows-7/4855685#4855685) answer. To verify whether or not the Python interpreter is able to see this path, open IPython QtConsole (or any other Python shell), import the systems module (``import sys``) and list the path (``sys.path``).   

* [<font color='red'>Option 2</font>]: If you are using an IDE such as [Spyder IDE](https://code.google.com/p/spyderlib/), [PyScripter IDE](https://code.google.com/p/pyscripter/), etc., you should be able to add the path-to-the-PyZDDE directory to the Python Path. For example, in PyScripter, select <font color='blue'>Tools -> Python Path ...</font> Then add the path (which is C:\PyZDDE, if you downloaded and unzipped PyZDDE here) to the list of file paths as shown in the following two figures.

  ![Python Path in PyScripter1](https://raw.github.com/indranilsinharoy/PyZDDE/master/Doc/Images/Image03.png)
          
  Add the path to the list of paths in PyScripter. 

  ![Python Path in PyScripter2](https://raw.githubusercontent.com/indranilsinharoy/PyZDDE/master/Doc/Images/Image04.png)
          
  Similarly, in Spyder, you can do the same by selecting <font color="blue">Tools -> PYTHONPATH manager</font>. Then add the path as shown in the following two figures.

    ![Python Path in Spyder1](https://raw.github.com/indranilsinharoy/PyZDDE/master/Doc/Images/Image05.png)

  ![Python Path in Spyder2](https://raw.github.com/indranilsinharoy/PyZDDE/master/Doc/Images/Image06.png)


* [<font color='red'>Option 3</font>]: If for any reason, you are unable to add the PyZDDE path to the Python search-path in you editor, use the following boilerplate code (shown below within the starred lines) to add the PyZDDE path at the beginning of each of your script files. You need to add this bit of code to each file as the PyZDDE path is not added permanently to the Python search-path. 

```python
#**************** Add PyZDDE to Python search path **********
import sys
PyZDDEPath = 'C:\PyZDDE'  # Assuming PyZDDE was unzipped here!
  
if PyZDDEPath not in sys.path:
    sys.path.append(PyZDDEPath)
#************************************************************
   
import pyzdde.zdde as pyz
#Create a PyZDDE object
link = pyz.createLink()


```
   
Note that this process of manually adding the PyZDDE path is temporary. Once the first "distribution" version is ready, the path need not be added explicitly.   

### Other settings

1. PUSH LENS PERMISSION: All operations through the DDE affect the lens in the DDE server (except for array ray tracing). In order to copy the lens from the DDE server to the Zemax application window/LDE, you need to "push" the lens from the server to the LDE. TO do so, please enable the option "Allow Extensions to Push Lenses", under File->Preferences->Editors tab.
2. ANSI/UNICODE TEXT ENCODING: PyZDDE supports both ANSI and UNICODE text from Zemax. Please set the appropriate text encoding in PyZDDE to by calling module function `pyz.setTextEncoding(text_encoding)` (assuming that PyZDDE was imported as `import pyzdde.zdde as pyz`). By default, UNICODE text encoding is set in PyZDDE. You can check the current text encoding by calling `pyz.getTextEncoding()` function. Please note that you need to do this only when you change the text setting in Zemax and not for every session.
3. PURE NSC MODE: If want to work on an optical design in pure NSC mode, please start ZEMAX in pure NSC mode before initiating the communication with PyZDDE. There is no way to switch the ZEMAX mode using external interfaces.

### Brief description about the communication process
Zemax maintains a separate copy of a lens in the DDE server and all processing/modifications using any external application (including Python/PyZDDE) is done to the lens residing in the DDE server. The lens (if any) in the LDE is not modified by the DDE calls. One can of course move the lens in the DDE server to the LDE (using `zPushLens`) or move the lens in the LDE to the DDE server (using `zGetRefresh`).

The basic sequence of steps for accessing ZEMAX (the DDE server) from Python (the DDE client) are as follows:

1. Start the ZEMAX application.

2. Import the `zdde` module (`import pyzdde.zdde as pyz`)

3. Create a DDE communication link object (`link = pyz.createLink()`) in a Python script, IPython QtConsole (interactive environment) or IPython notebook.

4. Now, if you want to work with a lens in the LDE, use `link.zGetRefresh` to copy the lens from the LDE to the DDE server. Else, load a ZEMAX lens file directly into the DDE server using the function `link.zLoadFile`. You can of course build an optical system from scratch entirely through PyZDDE.

5. Once all calculations (depending on the application) have completed, use `link.close()` to terminate the DDE communication.

The figure below illustrates the above process.

![schematic of DDE communication](https://raw.githubusercontent.com/indranilsinharoy/PyZDDE/master/Doc/Images/DDEComm.png)
 
#### <font color="#1E90FF">Example</font>

Once the PyZDDE path has been added to the Python search-path, please <b>start Zemax</b>.

We will quickly run an example present in the PyZDDE/Examples/Scripts directory called the `plotSpiralSpot.py`. It is a similar to the example that one sees when using [MZDDE](http://kb-en.radiantzemax.com/Knowledgebase/How-to-Talk-to-Zemax-from-MATLAB) (the Matlab Zemax Dynamic Data Exchange Toolbox written by Derek Griffith) for the first time. 

The example, for which the code is shown below, demonstrate the `zSpiralSpot()` convenience function in PyZDDE. The `zSpiralSpot()` produces a series of x, y values of rays traced in a spiral over the entrance pupil to any other surface specified (the image surface in this example).

```python
import sys
import os
import matplotlib.pyplot as plt
import pyzdde.zdde as pyz

# file path
zDir = "Documents\\ZEMAX\\Samples\\Sequential\\Objectives" 
zmxfile = 'Cooke 40 degree field.zmx'
filename = os.path.join(os.path.expanduser('~'), zDir, zmxfile)

ln = pyz.createLink()
ln.zLoadFile(filename)

hx, hy = 0.0, 0.4
spirals, rays = 10, 600  # 100, 6000
xb, yb, _, _ = ln.zSpiralSpot(hx, hy, 1, spirals, rays)
xg, yg, _, _ = ln.zSpiralSpot(hx, hy, 2, spirals, rays)
xr, yr, _, _ = ln.zSpiralSpot(hx,hy,3,spirals,rays)

fig = plt.figure(facecolor='w')
ax = fig.add_subplot(111)
ax.set_aspect('equal')
ax.scatter(xr, yr, s=5, c='red')
ax.scatter(xg, yg, s=5, c='lime')
ax.scatter(xb, yb, s=5, c='blue')
ax.set_xlabel('x')
ax.set_ylabel('y')
fig.suptitle('Spiral Spot')
ax.grid(color='lightgray', linestyle='-', linewidth=1)
ax.ticklabel_format(scilimits=(-2,2))

pyz.closeLink()
plt.show()

```

Note that it may take about 15 seconds (depending on your system) to generate the plot shown below, in which 18000 rays (6000 for each wavelength) are plotted, one ray per DDE call. You may consider plotting fewer rays for the first try (change "rays = 6000" in the code to something fewer.)


Running the code show generate a plot as shown below:

  ![spiral spot](https://raw.github.com/indranilsinharoy/PyZDDE/master/Doc/Images/Image07.png)


     