#####List available updates
If we import the PSWU module and run ````Get-UpdateList```` on a Windows 8.1 system, the result might look like this:

````
PS> get-updatelist | ft -Autosize

KB      I O T H D R E MB  Severity  Published Title                                                                                   
--      - - - - - - - --  --------  --------- -----                                                                                   
3004394 - * S H D - E 1             12/9/2014 Update for Windows 8.1 for x64-based Systems (KB3004394)
3004361 - * S - D - E 0   Important 2/10/2015 Security Update for Windows 8.1 for x64-based Systems (KB3004361)                       
3000483 - * S - D - E 6   Critical  2/10/2015 Security Update for Windows 8.1 for x64-based Systems (KB3000483)                                
3013769 - O S - - - E 56            4/14/2015 Update for Windows 8.1 for x64-based Systems (KB3013769)
3012973 - O S - - - - 2,6           11/25/... Upgrade to Windows 10 Pro, version 1511, 10586 
````
The columns are documented [here](https://github.com/bklockwood/PSWU/wiki/Get-UpdateList).

Some things to notice about the above output:
* KB3004394 has an "H" in the 5th column. That's because it is *Hidden*, and will **not** be installed by the ````Install-Update```` command. Hiding updates is easy, as I will show in a moment.
* The first 3 updates have a "D" in the 6th column; they have already been downloaded.
* The last two updates have an "O" in the 3rd column, indicating that Microsoft considers them optional. I have yet to learn their criteria for this designation!

#####Hide/Unhide Updates To Control Which Ones Will Be Installed
Suppose I know that [KB3004394](https://support.microsoft.com/en-us/kb/3004394) will be harmful to my systems - in fact an earlier version of this patch [did have problems](http://www.infoworld.com/article/2858738/microsoft-windows/microsoft-recommends-that-you-uninstall-botched-patch-kb-3004394.html). So for this example, I hid it, like this:

````
PS>Hide-Update -KBID 3004394

PS>
````

No output was given because that's how PowerShell rolls: if there's nothing interesting to say, then say nothing! 

To **unhide** the same update, we would just run:

````
PS>Hide-Update -KBID 3004394 -UnHide

PS>
````

By the way, MS have fixed KB3004394 - I know of no current reason to keep it hidden.

A few updates that sysadmins like to hide:
* 2977218 Silverlight
* 2483139 All Language Packs (Windows 7)
* 3012973 Upgrade to Windows 10 

#####Install Updates
If we now wanted to install all non-hidden updates, and reboot the system if needed, we would run the ````Install-Update```` command like so:

````
PS C:\> Install-Update -Reboot
WARNING: Updates installed; rebooting.
````

If you'd rather reboot manually, you can leave off the ````-Reboot```` parameter.

You can skip all Optional updates with the ````-SkipOptional```` parameter

#####List Installed Updates
````
PS> Get-UpdateHistory
01/26/2016 06:40:12, Install, Success, Security Update for Windows 8.1 for x64-based Systems (KB3023266)
01/26/2016 06:18:48, Install, Success, Update for Windows 8.1 for x64-based Systems (KB3004394)
01/23/2016 13:21:33, Install, Success, Definition Update for Windows Defender - KB2267602 (Definition 1.213.3995.0)
01/23/2016 08:30:00, Install, Success, Update for Windows 8.1 for x64-based Systems (KB3013410)
01/23/2016 02:21:07, Install, Success, Update for Windows 8.1 for x64-based Systems (KB2989930)
````

#####Doing it Remotely
All four of these commands can be invoked on remote systems, by providing the *-Computername* parameter. 
Or give the name of the remote system as the **first** argument:

````
Get-UpdateList -Computername AnnaPC
Hide-Update BobPC -KBID 3012973
Install-Update -Computername CathyPC
Get-UpdateHistory DavePC
````