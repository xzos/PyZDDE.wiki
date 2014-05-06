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