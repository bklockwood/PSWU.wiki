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

#####Watching PSWU In Action
You can execute any PSWU command with the ````-Verbose```` parameter, but this provides little information for those commands which execute [remotely via scheduled tasks](https://github.com/bklockwood/PSWU/wiki/Remoting-PSWU-Commands). For these, it is best to check the eventlog on the remote system. 

PSWU logs most of its actions in the Event Log. Here it is in the GUI, on a Windows 8.1 system. Note that PSWU logs events to its own self-named event log:

![PSWU in Event Viewer](http://i.imgur.com/89VJ7ZB.png)

Some events appear to be out of order. I think this is a bug in Event Viewer (events that happen in the same clock second are not sorted by their RecordID). Here is the same log shown with a PowerShell query that orders events correctly:

````
PS> get-winevent -ComputerName t81 -logname pswu | sort-object recordid | format-table recordid, timecreated, Providername, ID, message -AutoSize  

RecordId TimeCreated           ProviderName       Id Message                                                                          
-------- -----------           ------------       -- -------                                                                          
       1 3/9/2016 5:33:01 PM   Install-AllUpdates  2 Starting locally with params: -Computername t81 -SkipOptional -Verbose  ...      
       2 3/9/2016 5:35:57 PM   Get-UpdateList     52 211 update(s) found in 53 seconds.                                               
       3 3/9/2016 5:35:58 PM   Install-AllUpdates  6 204 update(s) will be installed. ...                                             
       4 3/9/2016 5:35:59 PM   Install-Update     27 204 eligible updates found. ...                                                  
       5 3/9/2016 6:13:55 PM   Install-Update     29 Downloaded successfully; beginning install of 204 updates                        
       6 3/9/2016 10:32:59 PM  Install-Update     31 Installed updates successfully.                                                  
       7 3/9/2016 10:32:59 PM  Install-Update     33 Updates installed; please reboot soon.                                           
       8 3/9/2016 10:32:59 PM  Install-AllUpdates  7 Returning to start.                                                              
       9 3/9/2016 10:33:00 PM  Install-AllUpdates  2 Starting locally with params: -Computername t81  ...                             
      10 3/9/2016 10:33:00 PM  Install-AllUpdates  4 Restart needed. Creating startup task and rebooting.                             
      11 3/9/2016 10:33:02 PM  New-PSTask         61 Task PSWU Install-AllUpdates (AtBoot) was created on T81                         
      12 3/9/2016 10:33:02 PM  Install-AllUpdates  4 Restart commence NOW                                                             
      13 3/9/2016 10:44:41 PM  Install-AllUpdates  2 Starting locally with params: -Computername t81  ...                             
      14 3/9/2016 10:48:09 PM  Get-UpdateList     52 14 update(s) found in 24 seconds.                                                
      15 3/9/2016 10:48:09 PM  Install-AllUpdates  6 14 update(s) will be installed. ...  
````
You can also see that I made the above query from a remote system. 

You many find yourself wondering if any PSWU scheduled jobs are still running on a remote system. Using standard PowerShell this is easy to find out:

````
PS> invoke-command -ComputerName t81 {Get-ScheduledTask | where-object Taskname -like "PSWU*" | ft -AutoSize}

TaskPath TaskName                             State  
-------- --------                             -----  
\        PSWU Install-AllUpdates (AtBoot)     Running
\        PSWU Install-AllUpdates (FromRemote) Ready
````

To find out a little more about the task which is still running:

````
PS> invoke-command -ComputerName t81 {Get-ScheduledTaskInfo -TaskName "PSWU Install-AllUpdates (AtBoot)" | format-table -AutoSize}

LastRunTime          LastTaskResult NextRunTime NumberOfMissedRuns TaskName                         TaskPath PSComputerName
-----------          -------------- ----------- ------------------ --------                         -------- --------------
3/11/2016 9:36:36 PM         267009                              0 PSWU Install-AllUpdates (AtBoot)                        
````