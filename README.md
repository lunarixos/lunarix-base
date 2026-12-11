# lunarix-base

Default init, login, and system configuration for Lunarix.

The Lunarix ISO build supplies the build inputs and system release version. The signed binary packages are distributed through [lunarixos/pkgr-repos](https://github.com/lunarixos/pkgr-repos).

On x86-64, boot creates the standard glibc interpreter link used by upstream
binaries. The optional glibc package supplies the interpreter target.
