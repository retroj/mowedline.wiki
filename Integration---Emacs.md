
Integration - Emacs
===================

The Emacs Lisp library mowedline.el, available in the mowedline source repository and in MELPA, provides utilities to allow Emacs to write to mowedline.

* `(mowedline-update widget value)`

    Write VALUE to the given WIDGET.  Dispatches to `mowedline-update-function` for actual call, which see.

* `mowedline-update-function`

    Variable referencing the procedure to perform mowedline-update.  Defaults to `mowedline-update/client`, which uses the `mowedline-client` command line program.  To use DBus instead, set to `mowedline-update/dbus`.

* `(mowedline-clear widget)`

    Clear the given WIDGET.

* `(mowedline-colorize str &optional trim)`

    Translate the string STR into a string representation of a mowedline markup structure, with `color' groups that preserve the foreground colors of the faces from the original string.
