##### Goals
1. PSWU will make the most common Windows Update tasks accessible via PowerShell cmdlets.
1. Any task PSWU can do on the local computer, it can do on a remote computer (assuming correct privileges and remoting configuration).

##### Principles
1. **Feedback is welcome.**
 1. It's pretty hard to hurt my feelings, so if you have something useful to say, please concentrate harder on saying it clearly than on sparing my feelings. If something's broken, I wanna know!
1. **Ease of use.** To me this means two things:
 1. Minimize options/arguments for each cmdlet. Every required option should have a sensible default, so the command will do the most obvious thing if no options are provided.
 1. Cmdlets (and their options/arguments) should have obvious and memorable names.
1. **Useful documentation.**
 1. Each cmdlet should have short, useful [inline documentation](https://technet.microsoft.com/en-us/library/hh847834.aspx) with at least two examples given.
 1. Longer, more explanatory documentation is linked on github.
1. **Readable, reusable code.**
 1. Use functions and/or scriptblocks wherever possible, to keep things modular and [DRY](https://en.wikipedia.org/wiki/Don%27t_repeat_yourself).
 1. Clarity trumps cleverness.
 1. Liberal use of [pithy](http://dictionary.reference.com/browse/pithy) comments.
 1. [Pragmatism](http://blog.codinghorror.com/a-pragmatic-quick-reference/).
1. **No mission creep.**
 1. Get to the goal. Refinements should be to better meet principles, not to change or add to goal.
1. **PowerShell v2 compatibility throughout**
 1. A lot of PSWU users will be using it on Win7, which by default has PS v2. So until Win7 is no longer [supported](https://support.microsoft.com/en-us/lifecycle?C2=14019), this script will be PS v2.