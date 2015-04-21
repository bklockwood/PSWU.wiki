##PSWU test plan

_This page is for dev use - it documents how I test each new version of PSWU. So probably not very useful to those of you **using** it._

1. Create new VM with target OS. Snapshot/checkpoint in this state.
1. Log in to desktop via RDP or Hyper-V client.
	* Must login with Administrator, or account that is in local Administrators group.
1. Retreive latest version of PSWU
	* Usually from web version of VSTF
	* Put PSWU.ps1 in Documents or Documents/WindowsPowershell (as appropriate)
	* May have to unblock the file (Unblock-file)
1. Run the script to completion.
	* Will have to set-executionpolicy unrestricted

##Test pass criteria

Starting from a VM that is freshly installed and has had NO Windows Updates done:

1. Script leaves "PSWU.log" file on Public desktop
	* Log is complete, showing all updates that were applied.
1. Script leaves "DONE UPDATING" file on Public desktop
	* File contains short message indicating ok to delete.
1. Script completes without errors
	* Reboots system as necesssary and runs itself again.
1. No scheduled tasks are left behind. (\PSWU task is no longer present)
1. Run Windows Update from GUI and "check for updates" - it reports Windows is fully up to date.

##Test history

Note that the times given here can't be guaranteed. I downloaded all updates over the internet, where bandwidth is *not* a constant, so download times may vary for each test. Additionally, your Windows installation may have different components or drivers, and that could change the number of updates required.

* Tests 4/6/2015:
  * Win2012r2, success in 1 pass, 50 minutes, 1 reboot. 
    * Pass 1: 40 updates in 50 minutes, reboot.
  * Win8.1, success in 2 passes, 1:52 hours:minutes, 2 reboots. 
    * Pass 1: 87 updates in 1:33 hours:minutes, reboot. 
    * Pass 2: 4 updates in 10 minutes. reboot.
  * Win7, success in 2 passes, 5:09 hours:minutes, 2 reboots. 
    * Pass 1: 191 updates in 4:27 hours:minutes, reboot.
    * Pass 2: 26 updates in 36 minutes, reboot.
