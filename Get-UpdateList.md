````
PS> Get-help Get-UpdateList -full

NAME
    Get-UpdateList
    
SYNOPSIS
    Gets list of updates from Windows Update.
    
SYNTAX
    Get-UpdateList [[-Computername] <String>] [[-Criteria] <String>] [[-SearchObject]] [<CommonParameters>] 
    
DESCRIPTION
    By default, output is columnized as shown in example 1.
    The abbreviated column headers are:
    
     I O T H D R E MB
     | | | | | | |  |- Maximum download size, in megabytes
     | | | | | | |---- "E" if EULA accepted, "-" if not
     | | | | | |------ "R" if reboot required, "-" if not (frequently wrong!)
     | | | | |-------- "D" if the update has been downloaded, "-" if not
     | | | |---------- "H" if the update is hidden, "-" if not
     | | |------------ "S" if software, "D" if driver
     | |-------------- "O" if optional, "*" if not
     |---------------- "I" if installed, "-" if not    

PARAMETERS
    -Computername <String>
        The target computer. Defaults to the local PC.
        
        Required?                    false
        Position?                    1
        Default value                .
        Accept pipeline input?       true (ByValue)
        Accept wildcard characters?  false
        
    -Criteria <String>
        The search criteria, see http://goo.gl/7nZSPs
        Left at default, it will return all software updates that have not yet
        been installed. Driver updates are ignored, but Hidden updates are shown
        with the "H" flag set.
        
        Required?                    false
        Position?                    2
        Default value                IsInstalled=0 and Type='Software'
        Accept pipeline input?       false
        Accept wildcard characters?  false
        
    -SearchObject [<SwitchParameter>]
        This switch is used when an ISearchResult object (http://goo.gl/pvnUSM) must be 
        returned. For most manual uses you can ignore this; the module will provide it 
        when needed internally.
        
        Required?                    false
        Position?                    3
        Default value                False
        Accept pipeline input?       false
        Accept wildcard characters?  false
        
    <CommonParameters>
        This cmdlet supports the common parameters: Verbose, Debug,
        ErrorAction, ErrorVariable, WarningAction, WarningVariable,
        OutBuffer, PipelineVariable, and OutVariable. For more information, see 
        about_CommonParameters (http://go.microsoft.com/fwlink/?LinkID=113216). 
    
NOTES   
        Returns an IUpdateCollection (http://goo.gl/8C2dbb) named IUpdateCollection
        IUpdateCollection is type System.__ComObject#{c1c2f21a-d2f4-4902-b5c6-8a081c19a890}
        WU error codes: http://goo.gl/cSWDY8
    
    -------------------------- EXAMPLE 1 --------------------------
    
    PS C:\>Get-UpdateList    
    
    KB      T H D R E MB Severity  Published  Title
    --      - - - - - -- --------  ---------  -----              
    3107998 S - - - E 2            11/10/2015 Update for Windows Server 2012 R2 (KB3107998)
    3081320 S - - - E 4  Important 11/10/2015 Security Update for Windows Server 2012 R2 (KB3081320)
    3101246 S - - - E 1  Important 11/10/2015 Security Update for Windows Server 2012 R2 (KB3101246)
    3102939 S - - - E 2  Important 11/10/2015 Security Update for Windows Server 2012 R2 (KB3102939)
    3092601 S - - - E 0  Important 11/10/2015 Security Update for Windows Server 2012 R2 (KB3092601)
    
    
    
    
    
    -------------------------- EXAMPLE 2 --------------------------
    
    PS C:\>(Get-UpdateList).Count
    
    
    5
    
    Shows that there are 5 updates available.