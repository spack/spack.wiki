## Participants
1. Todd Gamblin (LLNL)
1. Brett Viren (BNL)
1. Massimiliano Culpo (EPFL)
1. Elizabeth Fischer (NASA-GISS)
1. Jim Amundsen (Fermilab)
1. Patrick Gartung (Fermilab)
1. Peter Scheibel (LLNL)
1. Mario Melara (NERSC)
1. Cyrus Harrison (LLNL)
1. Matthew Krafczyk (NCSA)
1. Greg Lee (LLNL)
1. Greg Becker (LLNL)
1. Robert French (ORNL)
1. Ivo Gimenez (UCSC)

## Preliminary brainstorming
1. [Charter and background](Spack Environments WG)
1. [[Elizabeth's Conceptual Framework for Environments]]
1. [[Massimiliano Culpo's developer requirements]]
1. [[Brett Viren's ideas]]
1. [[Matthew Krafczyk's WG ideas]]




## Use cases

Use cases for environments are loosely broken down by the role they may affect.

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

### Portable And Reproducible Packaging

A use case I would love to develop would be the creation of a kind of portable spack package. This would essentially just be a tarball which would contain a directory with spack inside it, a directory containing tarballs of the necessary source code, and any configuration files necessary properly configured to point spack to those tarballs. It would then also contain some scripts for building all the necessary software and a script for making available all packages in the shell environment. This would all be configured to work correctly on any posix compliant machine (or as close to that as possible). It would enable a unified packaging and installing system which would be useful for researchers and software developers alike.

To facilitate this, I envision a command, `spack export <spec list>` or something like that which would copy itself, download and copy all necessary tarballs, and create and copy all necessary scripts and config files into a directory which is then tarred. This could then be untarred on another machine and all the mechanisms discussed above would be available to the user without any work at all.

-MK

### Software Developers

Use cases for people that develop software in an environment that may include Spack in some way.

1. I create a central Spack install area for both "external" packages E1, E2, E3 and releases of packages that my group develops, G1, G2, G3.  Assume G1 depends on E1, G2 on E2, etc and G3 depends on G2 which depends on G1.

    One developer wants to make changes to G2 while otherwise using packages from the central install area.  He needs to build G2 locally, linking against central G1, E1, E2.  He would like to an executable from the central G3, link against his G2 library without having to rebuild G3.

    Another developer finds a bug in G3 and requires it and E3 to be rebuilt with debug symbols.  Otherwise, she wants to continue to use the central build for the other packages.  She needs to be able to run executables from G3 under GDB so that source code from her copy of G3 and E3 are found and ideally so that source used to build the centrally installed packages can also be found by GDB.


#### Citibeth Use Case

I am building a system composed of three parts: a climate model (modele), an ice model (pism) and a coupler linking the two (icebin).  I need to build these components in a variety of configurations:

1. modele standalone
2. pism standalone
3. icebin standalone (w/ Python interface)
4. icebin - pism standalone
5. modele - icebin - pism together

Other wrinkles here:

1. Sometimes a development version (not yet checked into git) is required; sometimes an officially released version.

2. modele cannot be built directly by Spack; there is a special program that builds modele, using `spack setup` under the hood.  Therefore, what I *really* need to build in this use case is modele's dependencies, not modele itself.

3.The overall software stack is about 15-90 packages, depending on the configuration.  In some cases, I want to build some of icebin, modele and pism manually: that allows me to quickly change one package, rebuild and see the result in the overall finished product.  In other cases, I just want to `spack install` from a released version.  This need is probably common when one is developing software: you build the development version manually, even as you have also installed an official release version for other users.

These use cases bring up a number of needs:

1. It is necessary to have a multi-package `spack setup`.  Why?  Suppose that A->B and I want to set up to build both of them manually.  If I say `spack setup B`, there is no guarantee that the version of B that Spack sets up will be the same as the version of B needed when I say `spack setup A`.  In reality, this is a significant problem that results in endless fiddling in `packages.yaml` for little gain.  Having Spack set up A and B simultaneously, to work together, is far more robust.

2. In theory, CMake builds work without any particular environment.  In practice, they only work if `make` is run with the same environemnt variables that `cmake` was run with.  Therefore, `spack setup` as it stands is not enough... currently it creates an `spconfig.py` file that sets the environment properly and calls CMake.  But then I'm left on my own when I run `make`.  I "solve" this problem by creating a "spack environment" and loading appropriate modules before running `make`.  This means that in order to build A, I need to load modules for all of A's dependencies.  Not ideal, just due to the busywork involved.  Better would be that `spack setup` produce, in addition to `spconfig.py`, a similar wrapper for `make`; or an "environment" shell script wrapper that sets the environment properly, then calls any shell command.


3. Due to the wide variety of configurations required for the same project, per-project scope is *absolutely essential* here.  This stuff needs to be settable from the command line.

4. Currently, creating a config scope requires one create a directory, plus a number of files inside it.  That's fine for the current built-in scopes.  But for scopes that will be specified on the command line, I would like it to be possible to create the scope in a single file.


### Other roles...

## Discussion

[citibeth]

My first thought with "Software Developers Use Case 1" is we should consider "stacked Spacks", a feature I've long thought would be key to having groups of people collaborate on Spack.  The idea is that when I create a Spack instance, I can specify that it looks for pre-built binaries inside one or more other Spack instances, before building them itself.  My local Spack is "stacked" on top of a global Spack administered by sysadmins.  Our two Spacks don't have to be identical; but they DO have to share hashes.

Stacked hashes would be helpful in use case 1 by allowing the user to build G1, G2, G3 in their own Spack that depend on E1, E2, E3 in a centrally-built Spack.  The assumption here is that ALL packages are built within SOME Spack --- presumably using `spack setup`, if the package is built manually.  That is really much easier than hand-building your own packages on top of an auto-built Spack.

This is a very "safe" thing to do because Spack is the ultimate functional-language no-side-effect system.  Think of spack as a function that goes `f(spec) --> installed hash`: if the hash exists, then it is functionally equivalent to what Spack would build anyway, were it to build right now.

Features like `spack activate` break this no-side-effects property, making many cool things like this harder.  For example, if `spack activate` is used, then there is no guarantee that two `python` packages in different Spacks are functionally equivalent, even if they have the same hash.  That is one reason I do not use `spack activate`.  A better approach is to create Spack views or other kinds of environments that have the same effect of combining (say) Python and a bunch of Python modules.

> He would like to an executable from the central G3, link against his G2 library without having to rebuild G3.

I ALMOST see a way to support this.  As long as the user's G2 library has the same hash as the central G2 library (which it could, if it was configured properly with `spack setup`), then G3 will at least have the right hash for G2.  Problem is, the RPATH in G3 will still look in the central Spack, not the user's Spack.  Of course, the user could copy the G3 binary and overwrite RPATHs.  But that's a lot of programming work, just to save some rebuilding.

### Spack Environment

In current prototypes, a *Spack Environment* consists of:

1. A stack of command-line configuration scopes.
2. A set of specs
3. Instructions on how to install each spec: should it be done with `spack install` or `spack setup`?  Should the top of the DAG be built, or only everything underneath it?
4. Instructions on how to generate `module load` commands from each spec.  (i.e. Should `module load` commands be generated for every node in this DAG?  Or just the top node?  Or all nodes except the top node?  Or some more complex pattern?)  Note that the questions here on recursion are similar to those in (3).

The following operations are possible in a Spack environment:

1. *Install*: Do a `spack install` on each spec.
2. *Generate* (once install is complete): Generate a set of `module load` commands to load the environment.  Alternately, *generate* should also be able to produce a Spack view of the packages.  (Although the two are not equivalent... Spack views may require additional env vars to be set manually to be useful).

## Additional issues

1. I've got the feeling that the current spec language is too limited. It's fine for a kind of abbreviated spec, but once build packages are correctly handled, there will be no way to specify the build environments of each necessary package in a spec. I propose an expansion of spec grammar to include things like () or special dependencies indicating run time or build only dependencies. Something like this `A^B^(C^*D^E)`. Here `A` depends on `B`, and `C` which was built with a build dependency `D` and run dependency `E`. (-MK)

2. Separation of builtin repo from spack itself? Please excuse this question if it's already been discussed. I've found that many commits in the github repo only upgrade packages and do not change the functionality of spack itself. It is annoying to have to rebase so frequently, so I'd like to have the builtin repository somehow separated from the spack logic. This should make logic improvements more clear and allow users to get package version updates without the possibility of changing spack logic. (-MK)