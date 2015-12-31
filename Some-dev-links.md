
These are links that I saved for help with developing PSWU. Not helpful to those of you _using_ it.

* [WUA API](http://msdn.microsoft.com/en-us/library/windows/desktop/aa387292%28v=vs.85%29.aspx)
* [Success and Error Codes](https://msdn.microsoft.com/en-us/library/windows/desktop/hh968413(v=vs.85).aspx) 
* [Networking Error Codes](https://msdn.microsoft.com/en-us/library/windows/desktop/aa387293(v=vs.85).aspx)
* Using wua [from remote](http://msdn.microsoft.com/en-us/library/windows/desktop/aa387288%28v=vs.85%29.aspx)
* A vbs [example](http://slecluyse.wordpress.com/2010/09/17/trigger-remote-wua-to-install-updates/) ..which may suck
* A c# [example](http://stackoverflow.com/questions/7639439/using-wua-remotely-using-c-sharp)
* [Operation Result Codes](http://msdn.microsoft.com/en-us/library/aa387095(VS.85).aspx)
* [Scripting Guy really nails the issue](http://blogs.technet.com/b/heyscriptingguy/archive/2009/03/11/how-can-i-search-for-download-and-install-an-update.aspx)
 * $MyInvocation.PipelineLength $MyInvocation.PipelinePosition [Exemplified here] (http://www.get-exchange.info/2012/06/06/using-powershell-myinvocation-pipelineposition-for-script-logic/)
 * [How to view and restore hidden Windows Updates with PowerShell](http://www.powershellmagazine.com/2014/03/19/how-to-view-and-restore-hidden-windows-updates-with-powershell/)
 * [Some blog stuff](http://p0w3rsh3ll.wordpress.com/?s=%22Windows+Update%22&submit=Search) by the guy who wrote the above article
* [Implicit Remoting](http://technet.microsoft.com/en-us/magazine/ff720181.aspx)
* [Example-based text parsing.](http://blogs.msdn.com/b/powershell/archive/2014/10/31/convertfrom-string-example-based-text-parsing.aspx)
* Simple [workflow](http://blogs.technet.com/b/heyscriptingguy/archive/2013/01/23/powershell-workflows-restarting-the-computer.aspx) remotely (?) restarts computer and finishes script
* Using ps3's [restart-computer](http://www.powershellmagazine.com/2012/11/27/better-restart-computer-cmdlet-in-powershell-3-0/) remotely to run a script that needs a reboot, wait for the boot, and complete script
* [SOLVED - WUA PREMOTE](https://social.msdn.microsoft.com/Forums/en-US/1cf25e6d-76a3-4d28-81c3-c04bfb5b6e8b/solved-how-to-create-microsoftupdatesession-microsoftupdatesession-?forum=scripting)
* [Best Practices for Applying Service Packs, Hotfixes and Security Patches](https://technet.microsoft.com/en-us/library/cc750077.aspx) This may be out of date.
 
Here may be a way to invoke WUA on remote computers: 
* http://stackoverflow.com/a/24041732/2383
* http://stackoverflow.com/questions/7639439/using-wua-remotely-using-c-sharp
* http://wuaremote.codeplex.com/
 
[Determine Pending Reboot Status with PowerShell](https://gallery.technet.microsoft.com/scriptcenter/Get-PendingReboot-Query-bdb79542) -  articles [1](http://blogs.technet.com/b/heyscriptingguy/archive/2013/06/10/determine-pending-reboot-status-powershell-style-part-1.aspx), [2](http://blogs.technet.com/b/heyscriptingguy/archive/2013/06/11/determine-pending-reboot-status-powershell-style-part-2.aspx)
 
[Continue PS Script after restart](http://blogs.technet.com/b/heyscriptingguy/archive/2014/11/16/powertip-continue-a-windows-powershell-script-after-restart.aspx)
 
[Checking](http://stackoverflow.com/a/9216035/2383) for last detect/download/install times.
 
What doesn't work:
* Invoke WUA remotely for download or install methods (access denied)
  * $Installer = New-Object -ComObject Microsoft.Update.Installer (E_ACCESSDENIED)
  * Tried running it in a scriptblock via invoke-command
  * Possible to change security on IUpdateDownloader, IUpdateInstaller?
  * [List](http://msdn.microsoft.com/en-us/library/windows/desktop/aa387288%28v=vs.85%29.aspx) of WUA interfaces remoteable, not remotable.

older stuff
 
* jaykul started us off at http://goo.gl/8VAUT7
* Jeff Patton's script http://goo.gl/zK92PM
* James O'Neill's script http://goo.gl/aZiKv ... discussion http://goo.gl/mS2uk6
* Jan Ring's script http://poshcode.org/1932
* some wua links
  * http://msdn.microsoft.com/en-us/library/windows/desktop/aa385815(v=vs.85).aspx
  * http://msdn.microsoft.com/en-us/library/windows/desktop/aa387102(v=vs.85).aspx
* WUA searcher http://goo.gl/q2Q29b
* WUA API http://goo.gl/7JI7u1
* iUpdate object props and methods http://goo.gl/O7nezS
* some basic powershell
  * http://goo.gl/bs7MiU management cmdlets