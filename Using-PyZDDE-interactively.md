## <font color="#FF6347">Interacting with ZEMAX from QtConsole</font>


The following are few screenshots that demonstrates how one may use PyZDDE to interact with ZEMAX from an IPython QtConsole interactive console. 

Note that the process of creating and closing DDE link objects has been simplified. Instead of calling `link = pyz.PyZDDE()` and then `link.zDDEInit()` (as shown in the example below), you can just call `link = pyz.createLink()` and start using the functions related to the data items. For closing you can either use `link.close()` or `pyz.closeLink()`. 


![InteractiveDemoImg01](https://raw.github.com/indranilsinharoy/PyZDDE/master/Doc/Images/InteractiveDemoImg01.png)
![InteractiveDemoImg02](https://raw.github.com/indranilsinharoy/PyZDDE/master/Doc/Images/InteractiveDemoImg02.png)
![InteractiveDemoImg03](https://raw.github.com/indranilsinharoy/PyZDDE/master/Doc/Images/InteractiveDemoImg03.png)
![InteractiveDemoImg04](https://raw.github.com/indranilsinharoy/PyZDDE/master/Doc/Images/InteractiveDemoImg04.png)
![InteractiveDemoImg05](https://raw.github.com/indranilsinharoy/PyZDDE/master/Doc/Images/InteractiveDemoImg05.png)

The following figures have been updated to show the color coded operand and button code lists.

![InteractiveDemoImg06](https://raw.github.com/indranilsinharoy/PyZDDE/master/Doc/Images/InteractiveDemoImg06.png)
![InteractiveDemoImg07](https://raw.github.com/indranilsinharoy/PyZDDE/master/Doc/Images/InteractiveDemoImg07.png)