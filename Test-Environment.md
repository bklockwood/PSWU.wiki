This is the standard test environment I built for PSWU.

* All are VMs on a Windows 2012r2 Hyper-V server. The server specs
 * 16GB of RAM
 * 500GB SSD (samsung 850 EV0).
 * Intel Celeron G1840 CPU
* Each VM is specified as Generation 1, given 4096MB of startup RAM and a single virtual NIC. All other Hyper-V settings left at default.
* Each test VM is installed ("Custom - advanced") from the media specified below. 
 * Default settings are accepted throughout the install.
 * The first user is named "Bob" and given password "P@ssword"
  * No Microsoft account is configured. Local accounts.
 * When the install is complete, the VM is checkpointed ("snapshotted").
* Each VM is activated with a valid activation key.
* The following PowerShell commands are run on each, except where noted below. Another checkpoint is taken afterwards.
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

#Set DNS Servers and register addresses
Set-DnsClientServerAddress -InterfaceAlias "Ethernet" -ServerAddresses 10.0.0.3,10.0.0.2
Register-DnsClient

#Add to domain and rename 
add-computer -DomainName DOMAINNAME -newName COMPUTERNAME -Credential DOMAIN\USER
~~~~

The test VMs (and any special configs):

* T10
 * Windows 10 Pro, installed from media creator tool downloaded 8/12/2015
* T2012r2
 * Windows Server 2012 R2, installed from Technet disk #2707946
* T81
 * Windows 8.1 Pro, installed from Technet disk #4065090
* T8
 * Windows 8 Pro, installed from Technet disk #915440
* T7
 * Windows 7 Ultimate, installed from Technet disk #677332 (SP1 media)
 * Chose "Work Network" network during install, as there was no default.
 * Commands in the 'Enable RDP' section don't work on Win7. Enabled RDP manually
 * Likewise, enabled v4 and v6 ICMP manually.
 * Neither of the DNS commands worked. My network DHCP handled it.
 * add-computer does not support -newname param in PSv2. Renamed manually then ran the command without that param.
 

