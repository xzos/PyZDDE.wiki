## <font color="#FF6347">Using PyZDDE interactively in IPython QtConsole</font>


The following are few screenshots that demonstrates how one may use PyZDDE to interact with ZEMAX from an IPython QtConsole. 

[<font color='red'>UPDATE</font>]
Please note that in the current version of PyZDDE, the files have been reorganized. So the proper way to import `pyzdde` is as follows (and discard In[1] through In[4] in the screen-shots below):

```python
import pyzdde.zdde as pyz
import pyzdde.zcodes.zemaxoperands as zo
import pyzdde.zcodes.zemaxbuttons as zb
# Create an instance of PyZDDE object:
link = pyz.PyZDDE()
```
![InteractiveDemoImg01](https://raw.github.com/indranilsinharoy/PyZDDE/master/Doc/Images/InteractiveDemoImg01.png)
![InteractiveDemoImg02](https://raw.github.com/indranilsinharoy/PyZDDE/master/Doc/Images/InteractiveDemoImg02.png)
![InteractiveDemoImg03](https://raw.github.com/indranilsinharoy/PyZDDE/master/Doc/Images/InteractiveDemoImg03.png)
![InteractiveDemoImg04](https://raw.github.com/indranilsinharoy/PyZDDE/master/Doc/Images/InteractiveDemoImg04.png)
![InteractiveDemoImg05](https://raw.github.com/indranilsinharoy/PyZDDE/master/Doc/Images/InteractiveDemoImg05.png)

The following figures have been updated to show the color coded operand and button code lists.

![InteractiveDemoImg06](https://raw.github.com/indranilsinharoy/PyZDDE/master/Doc/Images/InteractiveDemoImg06.png)
![InteractiveDemoImg07](https://raw.github.com/indranilsinharoy/PyZDDE/master/Doc/Images/InteractiveDemoImg07.png)