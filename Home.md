
These are links that I saved for help with developing PSWU. Not helpful to those of you _using_ it.
WUA API
Using wua from remote
A vbs example ..which may suck
A c# example
Result codes http://msdn.microsoft.com/en-us/library/aa387095(VS.85).aspx
Scripting Guy really nails the issue
$MyInvocation.PipelineLength $MyInvocation.PipelinePosition
Exemplified here
How to view and restore hidden Windows Updates with PowerShell
Some blog stuff by the guy who wrote the above article
Switch parameters
Implicit Remoting
Example-based text parsing.
Simple workflow remotely (?) restarts computer and finishes script
Using ps3's restart-computer remotely to run a script that needs a reboot, wait for the boot, and complete script
SOLVED - WUA PREMOTE
 
Here may be a way to invoke WUA on remote computers: http://stackoverflow.com/a/24041732/2383
http://stackoverflow.com/questions/7639439/using-wua-remotely-using-c-sharp
http://wuaremote.codeplex.com/
 
Determine Pending Reboot Status with PowerShell 1, 2
 
Continure PS Script after restart
 
Checking for last detect/download/install times.
 
What doesn't work:
Invoke WUA remotely for download or install methods (access denied)
$Installer = New-Object -ComObject Microsoft.Update.Installer (E_ACCESSDENIED)
Tried running it in a scriptblock via invoke-command
Possible to change security on IUpdateDownloader, IUpdateInstaller?
List of WUA interfaces remoteable, not remotable.
 
jaykul started us off at http://goo.gl/8VAUT7
Jeff Patton's script http://goo.gl/zK92PM
James O'Neill's script http://goo.gl/aZiKv ... discussion http://goo.gl/mS2uk6
Jan Ring's script http://poshcode.org/1932
some wua links
http://msdn.microsoft.com/en-us/library/windows/desktop/aa385815(v=vs.85).aspx
http://msdn.microsoft.com/en-us/library/windows/desktop/aa387102(v=vs.85).aspx
WUA searcher http://goo.gl/q2Q29b
WUA API http://goo.gl/7JI7u1
iUpdate object props and methods http://goo.gl/O7nezS
some basic powershell
http://goo.gl/bs7MiU management cmdlets