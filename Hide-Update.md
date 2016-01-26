````
PS> Get-Help Hide-Update -Full

NAME
    Hide-Update
    
SYNOPSIS
    Hides or un-hides updates as specified by KB article number (KBID).
    
SYNTAX
    Hide-Update [[-Computername] <String>] [-KBID] <String[]> [[-UnHide]] [[-ISearchResult] <Object>] [<CommonParameters>]
    
DESCRIPTION
    
PARAMETERS
    -Computername <String>
        The target computer. Defaults to the local PC.
        
        Required?                    false
        Position?                    1
        Default value                .
        Accept pipeline input?       true (ByValue)
        Accept wildcard characters?  false
        
    -KBID <String[]>
        One or more KBIDs to hide or un-hide.
        
        Required?                    true
        Position?                    2
        Default value                
        Accept pipeline input?       false
        Accept wildcard characters?  false
        
    -UnHide [<SwitchParameter>]
        Switch parameter. If used, the specified KBID(s) will be UN-hidden.
        
        Required?                    false
        Position?                    3
        Default value                False
        Accept pipeline input?       false
        Accept wildcard characters?  false
        
    -ISearchResult <Object>
        ISearchResult is delivered from Get-UpdateList and is a COM object.
        (http://goo.gl/pvnUSM)
        
        Required?                    false
        Position?                    4
        Default value                
        Accept pipeline input?       true (ByValue)
        Accept wildcard characters?  false
        
    <CommonParameters>
        This cmdlet supports the common parameters: Verbose, Debug,
        ErrorAction, ErrorVariable, WarningAction, WarningVariable,
        OutBuffer, PipelineVariable, and OutVariable. For more information, see 
        about_CommonParameters (http://go.microsoft.com/fwlink/?LinkID=113216). 

NOTES
        Hiding updates is a protected action which cannot be performed remotely,
        per Microoft: https://goo.gl/Afi70J ... so, when a remote computer is 
        specified, this cmdlet will create a Scheduled Task on the remote 
        system, and wait for its completion.
    
    -------------------------- EXAMPLE 1 --------------------------
    
    PS C:\>Hide-Update -Computername t7 -KBID 2483139 -Verbose
    VERBOSE: Task was created
    VERBOSE: PSWU task started on t7, waiting for completion.
    ...
    VERBOSE: PSWU task on t7 is in READY state.
    VERBOSE: PSWU task on t7 last run state: COMPLETED SUCCESSFULLY
    VERBOSE: Task completed; t7 does NOT need reboot.
    
    The above example hides the KB2483139 update (Language Packs) on a 
    remote computer named "t7" and produces verbose output.

    -------------------------- EXAMPLE 2 --------------------------
    
    PS C:\>Hide-Update -Computername t7 -UnHide -KBID 3012973
    ...

    The above example UN-hides KB3012973 (upgrade to Windows 10)
    on a remote computer named "t7". While waiting for the scheduled 
    task to complete, one dot is printed to console every ten seconds.
