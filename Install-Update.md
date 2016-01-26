````
PS> Get-Help Install-Update -Full

NAME
    Install-Update
    
SYNOPSIS
    Downloads and installs updates.
    
SYNTAX
    Install-Update [[-Computername] <String>] [[-SkipOptional]] [[-Reboot]] [[-ISearchResult] <Object>] [[-OneByOne]] 
    [<CommonParameters>]
    
DESCRIPTION

PARAMETERS
    -Computername <String>
        The target computer. Defaults to the local PC.
        
        Required?                    false
        Position?                    1
        Default value                .
        Accept pipeline input?       true (ByPropertyName)
        Accept wildcard characters?  false
        
    -SkipOptional [<SwitchParameter>]
        If this switch parameter is given, "Optional" updates will not be installed.
        
        Required?                    false
        Position?                    3
        Default value                False
        Accept pipeline input?       true (ByValue)
        Accept wildcard characters?  false
        
    -Reboot [<SwitchParameter>]
        If this switch parameter is provided, the system will be rebooted - but *only*
        if the update(s) installed left the system in a 'needs reboot' state.
        
        Required?                    false
        Position?                    4
        Default value                False
        Accept pipeline input?       true (ByValue)
        Accept wildcard characters?  false
        
    -ISearchResult <Object>
        An ISearchResult returned by the Get-UpdateList cmdlet.
        If not provided, that cmdlet will be run to fetch one.
        
        Required?                    false
        Position?                    2
        Default value                
        Accept pipeline input?       true (ByValue)
        Accept wildcard characters?  false
        
    -OneByOne [<SwitchParameter>]
        Used for debugging. Allows only one update to be downloaded and installed.
        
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
        Uses IUpdateDownloader http://goo.gl/hPK49j
        and IUpdateInstaller http://goo.gl/jeDijU
        WU error codes: http://goo.gl/cSWDY8
    
    -------------------------- EXAMPLE 1 --------------------------
    
    PS C:\>Install-Update -Computername BensPC -Reboot

    Installs outstanding (non-hidden) updates and reboots the computer if needed.
