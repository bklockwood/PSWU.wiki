[WUA](https://msdn.microsoft.com/en-us/library/windows/desktop/aa387292(v=vs.85).aspx), the Windows Update Agent API, is written as a COM interface in Windows. You may not care about this, but it shapes the way we must use PSWU. We must always be working on an [IUpdateCollection](https://msdn.microsoft.com/en-us/library/windows/desktop/aa386107(v=vs.85).aspx) object, and so far, the only way I have found to create one is to invoke Get-UpdateList, which fetches the most recent list of updates from MS and filters out all the ones that have already been applied.

So this is Rule One, then: **all pipelines must start with a Get-UpdateList function, or an object created by one**.

If we import the PSWU module and run *Get-UpdateList*, the result is:

    ResultCode RootCategories                  Updates                         Warnings                       
    ---------- --------------                  -------                         --------                       
             2 System.__ComObject              System.__ComObject              System.__ComObject             

That's pretty unappealing. But now let's run *Get-UpdateList | Show-UpdateList* and see what we get:

    4 updates available:
    
    KB      T H D R E MB  Severity  Published  Title                                   
    --      - - - - - --  --------  ---------  -----                                   
    2901128 S - - - E 5   Important 2/28/2014  Security Update for Microsoft .NET Fr...
    3012199 S - - - E 10            12/9/2014  Update for Windows Server 2012 R2 (KB...
    2920189 S - - - E 10            11/11/2014 Security Update for Windows Server 20...
    2977218 S - - - - 12            7/23/2014  Microsoft Silverlight (KB2977218)      

Ah. Better. (The columns are documented [here](https://github.com/bklockwood/PSWU/wiki/Show-UpdateList-columns) and in *get-help get-updatelist*.)

But every time we run *Get-UpdateList*, we must wait 30 secs or more (sometimes several minutes) for WUA to go get the latest list of patches. You'll save time by assigning the result of *Get-UpdateList* to a variable, like so: 

    PS C:\Windows\system32> $myupdates = Get-UpdateList
    PS C:\Windows\system32> $myupdates | Show-UpdateList
    4 updates available:

    KB      T H D R E MB  Severity  Published  Title                                   
    --      - - - - - --  --------  ---------  -----                                   
    2901128 S - - - E 5   Important 2/28/2014  Security Update for Microsoft .NET Fr...
    3012199 S - - - E 10            12/9/2014  Update for Windows Server 2012 R2 (KB...
    2920189 S - - - E 10            11/11/2014 Security Update for Windows Server 20...
    2977218 S - - - - 12            7/23/2014  Microsoft Silverlight (KB2977218)       

    PS C:\Windows\system32> $myupdates | Hide-Updates -KBID 2977218, 2920189
    PS C:\Windows\system32> $myupdates | Show-UpdateList
    4 updates available:

    KB      T H D R E MB  Severity  Published  Title                                   
    --      - - - - - --  --------  ---------  -----                                   
    2901128 S - - - E 5   Important 2/28/2014  Security Update for Microsoft .NET Fr...
    3012199 S - - - E 10            12/9/2014  Update for Windows Server 2012 R2 (KB...
    2920189 S H - - E 10            11/11/2014 Security Update for Windows Server 20...
    2977218 S H - - - 12            7/23/2014  Microsoft Silverlight (KB2977218)
    
Now I have hidden some updates, and they won't be installed when I run *Install-Updates*.

A typical workflow, without stopping to *Show-UpdateList* every time, might look like this:

    PS C:\Windows\system32> $myupdates = Get-UpdateList
    PS C:\Windows\system32> $myupdates.Updates.Count
    4
    
    PS C:\Windows\system32> $myupdates | Hide-Update -KBID 2977218
    PS C:\Windows\system32> $myupdates | Install-Update; if (Test-RebootNeeded) {Restart-Computer -force}

The above commands will get the update list, hide the Silverlight pack, then install non-hidden updates and reboot. 

You can also UN-hide updates. Here's how:

    PS C:\Windows\system32> $myupdates | Hide-Update -KBID 2483139, 2977218 -UnHide

If you just want to install all available updates, run *Install-AllUpdates*. It will keep installing updates, rebooting as necessary, until there are no more left. It puts a log of its actions on the desktop.