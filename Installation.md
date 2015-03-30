PSWU is tested and working on:

* Windows Vista
* Windows 7
* Windows 2012
* Windows 8 and 8.1
* Windows 2012r2

To install, create a folder called 'PSWU' on your [$PSModulePath](https://msdn.microsoft.com/en-us/library/dd878326(v=vs.85).aspx) and copy these three files to it:

* PSWU.psd1
* PSWU.psm1
* Install-AllUpdates.ps1

There are other files in the Github download, but they are not necessary to run PSWU. Run 

    Import-Module pswu

..and you're all done. You can start [using](https://github.com/bklockwood/PSWU/wiki/Usage) PSWU.

For more help with installing PSWU, check this [reference](https://msdn.microsoft.com/en-us/library/dd878350(v=vs.85).aspx). Or create a 'question' issue here on Github. 