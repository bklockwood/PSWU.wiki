The following PSWU cmdlets/functions have remoting:

* Install-AllUpdates (via Scheduled Task)
* Install-Update (via Scheduled Task)
* Get-UpdateList
* Get-UpdateHistory
* Install-RemotePSWU


##### Remoting prerequisites

* Admin privs on target system
* Easiest when both local and remote system are in same domain
* possible cross-domain or workgroup, but need trustedhosts
* enable-psremoting
* set-executionpolicy
* examples of above manually, and with group policy (pref via powershell!)

##### Remoting via Scheduled Task
This probably isn't what the seasoned PowerShell user would normally think of as remoting. 

PSWU depends on the Windows Update Agent API ([WUA API](https://msdn.microsoft.com/en-us/library/windows/desktop/aa387099(v=vs.85).aspx)) to do much of its work. And for reasons I have yet to find out, WUAPI simply will not allow certain actions to be invoked remotely, no matter what permissions you have. Believe me, I've tried; see inline comments (in the Install-Update cmdlet source code) for a list of my failures. 

But it was still worthwhile to be able to perform these actions remotely. So I fell back to a rather brute mechanism: the entire module is copied to the remote system, and then a scheduled task is created. This scheduled task then runs the same cmdlet locally on the target machine, with whatever parameters you supplied. It works, but it is clumsy and slow.

(write about how this complicates communication. can't get status back from the remote cmdlet)