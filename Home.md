This is a Win32/64 only fork of Bass_VST for Soundfont Midi Player by Zoltan Bacsko(Falcosoft)

It offers greater timing precision in case of VST instruments since it actually uses the deltaFrames field of VST Midi events.
For handling 32-bit plugins in case of 64-bit Bass_VST and vice versa it has bult-in direct JBridge support.
Some irrational limitations defined by VST specification that no hosts and plugins respect are also removed (8 character limits etc.)
