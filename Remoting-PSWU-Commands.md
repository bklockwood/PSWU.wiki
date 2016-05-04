The following PSWU cmdlets/functions have remoting:

* Install-AllUpdates _(via Scheduled Task)_
* Test-RebootNeeded
* Hide-Update _(via Scheduled Task)_
* Get-UpdateHistory
* Get-UpdateList
* Install-Update _(via Scheduled Task)_
* Install-PSWU

By _remoting_, I mean that you can specify a _-Computername_ parameter, and the specified computer will execute the command. However, the indicated commands do what I call 'remoting via Scheduled task', which isn't what an experienced PowerShell user would expect. See the section below for more discussion.

##### Remoting prerequisites

* Admin privs on target system
* Easiest when both local and remote system are in same domain
 * Possible cross-domain or workgroup, but need trustedhosts. See [this article](https://blogs.technet.microsoft.com/heyscriptingguy/2013/11/29/remoting-week-non-domain-remoting/)
* The remote target must have remoting enabled. [Enable-PSRemoting](https://technet.microsoft.com/en-us/library/hh849694.aspx)
* The remote target must have its execution policy changed; the default ````restricted```` policy blocks PSWU remoting . 
 * see [Get-ExecutionPolicy](https://technet.microsoft.com/en-us/library/hh849821.aspx) and [Set-ExecutionPolicy](https://technet.microsoft.com/en-us/library/hh849812.aspx)
* TO DO: examples of above manually, and with group policy (pref via powershell!)

##### Remoting via Scheduled Task
PSWU depends on the Windows Update Agent API ([WUA API](https://msdn.microsoft.com/en-us/library/windows/desktop/aa387099(v=vs.85).aspx)) to do much of its work. And for reasons I have yet to find out, WUAPI simply will not allow certain actions to be invoked remotely, no matter what permissions you have. Believe me, I've tried; see inline comments (in the Install-Update cmdlet source code) for a list of my failures. 

But it was still worthwhile to be able to perform these actions remotely. So I fell back to a rather brute mechanism: the entire module is copied to the remote system, and then a scheduled task is created. This scheduled task then runs the same cmdlet locally on the target machine, with whatever parameters you supplied. It works, but it is clumsy and slow.

Commands which work this way are at some disadvantage when it comes to reporting their status back to the person who invoked them. To see what work has been done on remote systems, check eventlogs and scheduled task status as demonstrated in the _Watching PSWU_ section of [Using PSWU](https://github.com/bklockwood/PSWU/wiki/Using-PSWU). 