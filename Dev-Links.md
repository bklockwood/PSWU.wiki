
These are links that I saved for help with developing PSWU. Not helpful to those of you _using_ it.

* [WUA API](http://msdn.microsoft.com/en-us/library/windows/desktop/aa387292%28v=vs.85%29.aspx)
* [Success and Error Codes](https://msdn.microsoft.com/en-us/library/windows/desktop/hh968413(v=vs.85).aspx) 
* [Networking Error Codes](https://msdn.microsoft.com/en-us/library/windows/desktop/aa387293(v=vs.85).aspx)
* Using wua [from remote](http://msdn.microsoft.com/en-us/library/windows/desktop/aa387288%28v=vs.85%29.aspx)
* [Operation Result Codes](http://msdn.microsoft.com/en-us/library/aa387095(VS.85).aspx)
* [How to view and restore hidden Windows Updates with PowerShell](http://www.powershellmagazine.com/2014/03/19/how-to-view-and-restore-hidden-windows-updates-with-powershell/)
 * [Some blog stuff](http://p0w3rsh3ll.wordpress.com/?s=%22Windows+Update%22&submit=Search) by the guy who wrote the above article
* Simple [workflow](http://blogs.technet.com/b/heyscriptingguy/archive/2013/01/23/powershell-workflows-restarting-the-computer.aspx) remotely (?) restarts computer and finishes script. Workflow out of bounds for me, because need v2 compat.
* [Best Practices for Applying Service Packs, Hotfixes and Security Patches](https://technet.microsoft.com/en-us/library/cc750077.aspx) This may be out of date.
 
 
[Checking](http://stackoverflow.com/a/9216035/2383) for last detect/download/install times.
 
What doesn't work (for remote download/update):
* Invoke WUA remotely for download or install methods (access denied)
  * $Installer = New-Object -ComObject Microsoft.Update.Installer (E_ACCESSDENIED)
  * Tried running it in a scriptblock via invoke-command
  * Tried pushing the entire module to the remote PC and invoking cmdlets remotely. Still fails E_ACCESSDENIED
  * Possible to change security on IUpdateDownloader, IUpdateInstaller?
  