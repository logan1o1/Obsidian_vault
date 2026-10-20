 Everything having to go through the file API is one of the things. "everything is a file".
Another one : "text is the interface", lowest common denominator being text is kind of stupid, no structure imposed, pure chaos.  well, at least Linux has SystemD, a bit better, but still....
Being monolith , another problem. 
Zero binary compatibility. 
The Windows NT is way, way better design than any of that, thanks to it being a better VMS. What kills Windows is the User Mode, the Win32. 
And VMS was WAY better than Unix already, its sad that the mini-computer business died and took it with them.
But Unix is ridiculous, really, its way too simple.
Heck, the problem with all systems, including Android, is the User Mode.
There's no single user mode that's good. None. To the point people resort to using Electron as a User Mode, which is the worst thing ever.
But even windows fails with the idea of using text to call programs.
Android has that Intent system, it was a good try, still failed.

Operating systems focus way too much on "Kernel" and way too little on what matters : the damn User Mode.

Maybe the entire approach is wrong. Maybe we should not have operating systems. 
I think the good idea is unikernel operating systems.
We really should go back to Mainframes, and let the hardware do the sharing of resources.

Isn't it ironic that we can evolve hardware, radically change the implementation, keep the interface x86_64 (for better or worse) . 

POSIX never accomplished any of that, because it fails for all the reasons UNIX fails.
The closest thing we got to a multiplatform Usermode API ironically is HTML5. If you strip JS, CSS, HTML, leaving only the Canvas + Audio (although its a shit API) + WebGL + WebAssembly we almost get a reasonable API for a Usermode of an operating system.

But then people are going to complain, its "slow" to call the microkernel, or to call the LP0, the actual kernel running on the other VM. Yes, if you treat everything as a stupid byte stream like a damn FILE.

TLDR;
The problem with UNIX is this : FILE.  File is an abstraction for tape. Do we use tape ? NO

There should be no file APIs, everything should be memory mapped and shared via DMA. Heck its faster to implement the entire top of TCP/IP stack inside a usermode process then use TCP offload direct to the hardware than use any of the OS API calls.
The Mainframe architecture ends up winning.

Specially when you have to use Virtual Machines, then Containers (because Linux has 0 binary compatibility) , one might as well not use ANY operating system.
The best operating system is NO operating system. 

I still think the old telephony trick of Control Plane and Data Plane is the future. Mainframes.
Unikernels, the App comes with a kernel, like every videogame ever until the PS3, the hardware does the sharing and multiplexing, so the architecture can evolve. Programs run on the data plane, the control plane is firmware of the hardware.

There's no kernel/usermode division as software with hacks like bit-exclusion, or funny virtual memory addressing, or syscalls. There's none of that. No syscalls, you communicate via shared memory, which is the fastest possible way of communicating ever with the outside world. Everything else is hardware or internal functions of your own program. 
