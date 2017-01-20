## Participants
1. TBD

## Use cases

Use cases for environments are loosely broken down by the role they may effect.

### General

General use cases that don't have a role (or, make a new role section).

### Users

These are use cases that affect or are by end users.

1. I create a central Spack area.  I don't use Environment Modules but something similar.  I want to generate configuration files my env system for the Spack packages I install.  I can write a local script using Spack YAML files.

1. I create a central Spack install area.  My users don't want many options so I create a `releaseXYZ/` directory and make a `spack view` in each corresponding to the desired package versions.  Some users just want a single release so I maintain `new`, `pro` and `old` (hi CERNLIB!) symlinks to the most recent `releaseXYZ` directories.

1. [[Use case]]
1. [[Use case]]
1. [[Use case]]
1. ...

### Installers

Use cases relating to people running `spack` to do the installation.

1. [[Use case]]
1. [[Use case]]
1. [[Use case]]
1. ...

### Software Developers

Use cases for people that develop software in an environment that may include Spack in some way.

1. I create a central Spack install area for both "external" packages E1, E2, E3 and releases of packages that my group develops, G1, G2, G3.  Assume G1 depends on E1, G2 on E2, etc and G3 depends on G2 which depends on G1.

    One developer wants to make changes to G2 while otherwise using packages from the central install area.  He needs to build G2 locally, linking against central G1, E1, E2.  He would like to an executable from the central G3, link against his G2 library without having to rebuild G3.

    Another developer finds a bug in G3 and requires it and E3 to be rebuilt with debug symbols.  Otherwise, she wants to continue to use the central build for the other packages.  She needs to be able to run executables from G3 under GDB so that source code from her copy of G3 and E3 are found and ideally so that source used to build the centrally installed packages can also be found by GDB.

1. [[Use Case]


### Other roles...

## Discussion

[citibeth]

My first thought with "Software Developers Use Case 1" is we should consider "stacked Spacks", a feature I've long thought would be key to having groups of people collaborate on Spack.  The idea is that when I create a Spack instance, I can specify that it looks for pre-built binaries inside one or more other Spack instances, before building them itself.  My local Spack is "stacked" on top of a global Spack administered by sysadmins.  Our two Spacks don't have to be identical; but they DO have to share hashes.

Stacked hashes would be helpful in use case 1 by allowing the user to build G1, G2, G3 in their own Spack that depend on E1, E2, E3 in a centrally-built Spack.  The assumption here is that ALL packages are built within SOME Spack --- presumably using `spack setup`, if the package is built manually.  That is really much easier than hand-building your own packages on top of an auto-built Spack.

This is a very "safe" thing to do because Spack is the ultimate functional-language no-side-effect system.  Think of spack as a function that goes `f(spec) --> installed hash`: if the hash exists, then it is functionally equivalent to what Spack would build anyway, were it to build right now.

Features like `spack activate` break this no-side-effects property, making many cool things like this harder.  For example, if `spack activate` is used, then there is no guarantee that two `python` packages in different Spacks are functionally equivalent, even if they have the same hash.  That is one reason I do not use `spack activate`.  A better approach is to create Spack views or other kinds of environments that have the same effect of combining (say) Python and a bunch of Python modules.

> He would like to an executable from the central G3, link against his G2 library without having to rebuild G3.

I ALMOST see a way to support this.  As long as the user's G2 library has the same hash as the central G2 library (which it could, if it was configured properly with `spack setup`), then G3 will at least have the right hash for G2.  Problem is, the RPATH in G3 will still look in the central Spack, not the user's Spack.  Of course, the user could copy the G3 binary and overwrite RPATHs.  But that's a lot of programming work, just to save some rebuilding.
