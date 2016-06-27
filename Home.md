**PSWU Summary**

PSWU, or PowerShell Windows Update, is a script for performing Windows Updates from within PowerShell. Its [goal](https://github.com/bklockwood/PSWU/wiki/Goals-&-Principles) is to simplify and automate the job of getting your Windows installation patched. This can be especially handy when you've just installed the OS and have a gazillion patches and multiple reboots to complete. Or if you are automating Windows deployments.

**Sales Pitch (don't worry, it's free)**

Installing a new copy of Windows from scratch is a drag. The OS itself installs in less than a half hour. *But then you start slogging through updates...* 

1. Start Windows Update, 
1. check for updates, select everything, click the "Install Updates" button,
1. Wait 1-100 minutes (depending on your internet connection and the size & number of updates),
1. say "yes" to any dialogs that present themselves,
1. reboot if asked,
1. repeat this process until no more updates are available. 

This update process can take hours to complete, and you're stuck babysitting the whole thing.

With PSWU, the update process can still take hours - I haven't found any way to
substantially speed up the download and installation of updates. ***But you don't have to babysit;***
you just start the script and walk away. PSWU handles the drudgery.

There are a few other tools for this:

* [WSUS](http://en.wikipedia.org/wiki/Windows_Server_Update_Services) 
	* The gold standard
	* Requires a server infrastructure and regular administrative work.
* Boe Prox's [POSHPAIG](http://poshpaig.codeplex.com/) (discussed [here](http://blogs.technet.com/b/heyscriptingguy/archive/2011/08/13/use-powershell-to-audit-and-install-windows-patches.aspx), GitHub [here](https://github.com/proxb/PoshPAIG)) looks pretty good! I have not looked at code or usage yet. While coded differently (VBscript!) it accomplishes many of the goals I hope to achieve. However, Boe chose a GUI interface and I want to stay on the commandline.
* [wsusoffline](http://www.wsusoffline.net/) 
	* Requires setup and maintenance. 
	* It's just the ticket if you want to download updates *once* and apply them to multiple machines, without building a WSUS infrastructure.
* [BatchPatch](http://batchpatch.com/) and/or [WuInstall](https://wuinstall.com/)
 * Commercial software, I have not tried these.
* [win-updates.ps1](https://github.com/joefitzgerald/packer-windows/blob/master/scripts/win-updates.ps1)
       * Looks to do the same thing as PSWU's install-allupdates script
       * Simpler, less modular.
* [Michal Gadja's PSWindowsUpdate module](https://gallery.technet.microsoft.com/scriptcenter/2d191bcd-3308-4edd-9de2-88dff796b0bc)
       * The inspiration for PSWU. I tried it and thought I could do better, so set to work on PSWU. I ran into the same limitations Michal did (basically, [WUA](https://msdn.microsoft.com/en-us/library/windows/desktop/aa387099(v=vs.85).aspx) is an old COM interface with some painful limits). The Scripting Guy [wrote about it](http://blogs.technet.com/b/heyscriptingguy/archive/2012/11/08/use-a-powershell-module-to-run-windows-update.aspx). 
* [windizupdate](http://windizupdate.com/)
	* No longer maintained.
	* No clear advantage over Windows Update anyway.
	* Services like this maintain their own repository of updates. Some may consider this a security hazard; the classic "man in the middle" 
	  which may itself have maliscious intent, or may be vulnerable to others who do.
	  

In contrast, PSWU is:
  * Simple to use. Download PSWU, start an elevated Powershell console, and run the script.
  * Auditable. You have the source code.
  * Modifiable. You have the source code.
	
**Functional Description of Current Version**

1. When invoked on *local* system, fully updates that system, rebooting as necessary.
	* Software patches only. No driver updates at this time.
1. Provides a summary log of all updates installed.
1. Works well on PowerShell v2 and above, which includes:
	* Windows Vista - all versions
	* Windows 7 - all versions
	* Windows Server 2012 - all versions	
	* Windows 8 - all versions
	* Windows 8.1 - all versions
	* Windows Server 2012r2 - all versions
	* Windows 10 Previews - *not tested, but should work.*

**Planned Capabilities**

1. Update remote systems.

**Contributions**

Your contributions are welcome. Please do not hesitate to submit issues and/or feature requests. Also feel free to write better documentation or improve the code! 


**History**