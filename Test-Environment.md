This documents the test environment I built for PSWU.

* All are VMs on a Windows 2012r2 Hyper-V server. The server specs
 * 16GB of RAM
 * 500GB SSD (samsung 850 EV0).
 * Intel Celeron G1840 CPU
* Each VM is specified as Generation 1, given 4096MB of startup RAM (dynamic), single virtual NIC, boot to the ISO image specified below. All other Hyper-V settings left at default.
* Each test VM is a new, clean, 64bit install of the OS. 
 * Default settings are accepted throughout the install.
 * The first user is named "Bob" and given password "P@ssword"
  * No Microsoft account is configured. Local accounts.
 * Each VM is activated with a valid activation key.
* The following PowerShell commands are run on each, except where noted below. A checkpoint ('snapshot') is made afterwards.
* Any additional configuration of individual test VMs noted below.
~~~~
#Activate Windows
slmgr.vbs /ato

#Enable RDP (don't require Network Level Auth) and PSRemoting
set-ItemProperty -Path 'HKLM:\System\CurrentControlSet\Control\Terminal Server' -name "fDenyTSConnections" -Value 0 
set-ItemProperty -Path 'HKLM:\System\CurrentControlSet\Control\Terminal Server\WinStations\RDP-Tcp' -name "UserAuthentication" -Value 0 
Enable-NetFirewallRule -Name RemoteDesktop-UserMode-In-TCP
Enable-PSRemoting

#Allow ping, v4 and v6
New-NetFirewallRule -Name Allow_Ping4 -DisplayName "Allow IPV4 Ping" -Protocol ICMPv4 -Enabled True -Profile Any -Action Allow 
New-NetFirewallRule -Name Allow_Ping6 -DisplayName "Allow IPV6 ping" -Protocol ICMPv6 -Enabled True -Profile Any -Action Allow 

#Add to domain
add-computer -DomainName DOMAINNAME -Credential DOMAIN\USER
~~~~

The test VMs (and any special configs):

* T10
 * Windows 10 Pro, installed from media creator tool downloaded 8/12/2015
 * Cloned T8 and performed upgrade install. "Keep nothing"
 * All configs above.
 * Cannot use gui to set "never check for updates"
* T2012r2
 * Windows Server 2012 R2 Standard, installed from Technet disk #2707946
 * With GUI (not Core)
 * Administrator, P@ssword
 * Updates are off.
* T81
 * Windows 8.1 Pro, installed from Technet disk #4065090
 * Manually set to never check for updates.
* T8
 * Windows 8 Pro, installed from Technet disk #915440
 * Manually set to never check for updates.
* T2008r2
 * Windows Server 2008 Standard R2, with SP1, Technet disk #617601
 * Administrator, P@ssword
 * PowerShell version 2 here. No firewall commands, did these in gui.
* T7
 * Windows 7 Ultimate, installed from Technet disk #677332 (SP1 media)
 * Chose "Work Network" network during install, as there was no default. (and 'work' will be required by enable-psremoting)
 * Did a checkpoint after the above, but then hid the language packs and performed the first round of updates (211 important + 5 optional). Because that first check can take an hour and that hampers testing! I can always revert to the prior checkpoint for testing Install-AllUpdates.
 * Commands in the 'Enable RDP' section don't work on Win7. Enabled RDP manually
 * Likewise, enabled v4 and v6 ICMP manually.
 * Updates are off.
 
 

