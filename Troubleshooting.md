Troubleshooting
===============

If you are having trouble with Mowedline and the solution isn't
described here, please feel free to either
[report an issue](https://github.com/retroj/mowedline/issues) or join
us all in the #mowedline IRC channel on irc.freenode.net.

Following is a list of known problems and workarounds or fixes.

Error: (assq) bad argument type: #f
-----------------------------------

If you are getting this error when running the mowedline program this
may be due to an incompatibility between the dbus egg (version 0.93)
and version 4.9.0.1 of chicken.  This has to do with the `assq`
function allowing a parameter of #f in previous versions of chicken.

Version 0.94 and higher of the dbus egg includes a fix for this issue.  Just update it and rebuild mowedline.
