````
PS> Get-Help Get-UpdateHistory -Full

NAME
    Get-UpdateHistory
    
SYNOPSIS
    Gets update history for the target computer.
    
SYNTAX
    Get-UpdateHistory [[-Computername] <String>] [<CommonParameters>]
    
PARAMETERS
    -Computername <String>
        The target computer. Defaults to the local PC.
        
        Required?                    false
        Position?                    1
        Default value                .
        Accept pipeline input?       true (ByValue)
        Accept wildcard characters?  false
        
    <CommonParameters>
        This cmdlet supports the common parameters: Verbose, Debug,
        ErrorAction, ErrorVariable, WarningAction, WarningVariable,
        OutBuffer, PipelineVariable, and OutVariable. For more information, see 
        about_CommonParameters (http://go.microsoft.com/fwlink/?LinkID=113216). 
 
    
    -------------------------- EXAMPLE 1 --------------------------
    
    PS C:\>get-updatehistory t7 
    01/23/2016 04:09:16, Install, Success, Security Update for Windows 7 for x64-based Systems (KB3108664)
    01/23/2016 04:04:09, Install, Success, Security Update for Windows 7 for x64-based Systems (KB3069762)
    01/23/2016 04:02:27, Install, Success, Windows Malicious Software Removal Tool x64 - January 2016 (KB890830)
    01/23/2016 04:00:50, Install, Success, Update for Windows 7 for x64-based Systems (KB2970228)
    01/23/2016 04:00:35, Install, Success, Security Update for Windows 7 for x64-based Systems (KB2965788)
    
