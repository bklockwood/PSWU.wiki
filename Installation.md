PSWU is tested and working on:

* Windows Vista
* Windows 7
* Windows 2012
* Windows 8 and 8.1
* Windows 2012r2

To install:
* create a folder called 'PSWU' on your [$PSModulePath](https://msdn.microsoft.com/en-us/library/dd878326(v=vs.85).aspx)
* copy these three files to the directory you created:
  * PSWU.psd1
  * PSWU.psm1
  * Install-AllUpdates.ps1
* [Unblock](http://www.thewindowsclub.com/fix-windows-blocked-access-file) the files. In PS v3 and above, you can use the Unblock-File cmdlet.
* If you haven't already, run the command _Set-ExecutionPolicy Unrestricted_.
* Run the command: _Import-Module pswu_

There are other files in the Github download, but they are not necessary to run PSWU. 

..and you're all done. You can start [using](https://github.com/bklockwood/PSWU/wiki/Usage) PSWU.

For more help with installing PSWU, check this [reference](https://msdn.microsoft.com/en-us/library/dd878350(v=vs.85).aspx). Or create a 'question' issue here on Github. 

A user (who prefers to stay anonymous apparently) wrote this 'click next' [guide](https://docs.google.com/document/d/1fVaw7YqFHOiVewYvI6feuSJEozpYcVLAHJgojGb1ndo) to installing and using PSWU.