### Intro

Spack makes it easy to install anything you want, and you can install many different versions of a package simultaneously. However, it offers limited functionality to make it easy to use these packages, either to run the binaries that are built or to build using the libraries that are created. The proposal here describes modifications to Spack to support the following:

* Identify a subset of installed packages and make them available in your environment together (i.e. added to $PATH)
* Maintain a set of installed packages that is consistent, such that for example for all dependents on a library there is only one version of that library; users could then build against this set of packages outside of Spack
* Create a context where you are working with a specified set of dependencies (e.g. a specific version of `mpi` and `blas`) and new Spack packages you install in that context use those dependencies
* For a given dependency DAG, allow a user to iteratively develop one or more packages in that DAG

(UPDATE 5/11) An environment may refer to:

* a context where the user is building packages with the expectation that they are working with a particular set of common dependencies
* the exposure of a set of packages to a user in a familiar form: for example LD_LIBRARY_PATH, or the availability of a prefix analogous to /usr/ (with /usr/lib/, /usr/bin/, etc.)

Generally, environment support in spack is intended to allow users to easily create environments, add to them, and swap between them.

## Use cases

### Use case 0:

User starts with a Spack that has environments support added. They want to create two environments with a complete mpi, blas, and whatever else; the environments each have one instance of mpi etc. and they only differ in terms of what compiler each package is built with. They instantiate a spec list L1 and install mpi, blas, etc. with gcc@5.1, then they instantiate a second spec list L2 and install mpi, blas, etc. with gcc@6.3. The user can then module load everything in L1 together

```
spack install --spec-list=L1 mpi%gcc@5.1
spack install --spec-list=L2 mpi%gcc@6.3
```

### Use case 1:

Exactly the same as use case 0 except that the user creates a view for L1 and L2. They place these in /usr/views/L1/ and /usr/views/L2/

### Use case 2:

User installs X->Z1 and adds it to a spec-list. Z then gets an updated version. The user now installs Y->Z2 and adds it to the spec-list. (This is a problem if you want to make X and Y available for users to build against).

### Use case 2.1:
	
A sysadmin wants to build a set of packages and make them available to users for building their software. The set of provided packages must be consistent in the sense that there is only one instance of any given dependency library (can't have X->Z and Y->Z', even if both Z and Z' are not explicitly made available in the environment).
	
### Use case 2.2:
	
A sysadmin wants to provide a set of command-line tools and make them available for users to run. In this case the consistency of link dependencies does not matter.

### Use case 2.3:

A combination of 2.1 and 2.2: some packages only need to be available as command-line tools (e.g. emacs) and it doesn’t matter what they link against.

### Use case 2.4:

User wants to build a package which requires python2 to build with, but they also want python3 in their environment. (this is problematic since a simple way to handle 2 is to treat built packages as externals with buildable=False, but that wouldn’t work in this case)

### Use case 3:

User installs python@3.3+shared%intel@15.0.4

Then they want to install several python modules for that specific python. As of now, without editing packages.yaml, the user cannot ensure that these modules build with that specific python (the concretizer will concretize everything "from scratch", not accounting for what is currently installed).

### Use case 4:

For a set of packages A->B->C the user is developing A and C. The user is incrementally rebuilding A and C. They may only want to run "make" for A or C and then be able to run and test A with these updates. These may be built with shared or static linking.

* (UPDATE 5/11) This differs from use case 2.1 in that the user is developing the top-level package along with an indirect dependency. In 2.1 the sysadmin would build B and C, and the user would develop A without using Spack.
* (UPDATE 5/11) If the user is willing to make package.py files for A, B, and C, then "spack setup" and Spackdev can both configure a workspace for the user: each creates one or more build directories, one for each in-development package, and configures the build systems to use the appropriate dependencies. This does not modify the user's environment as would happen with modules, and it doesn’t merge the packages together like a view. Once the workspace is created, other users can iteratively develop A and C without using Spack commands.

### Use case 5:

Exactly the same as use case 4 except the user wants to be able to build A or C with an IDE.

### Use case 6:

User builds a set of packages and wants to provide all the specs to another user so they can install exactly the same set of concretized specs

## Command syntax

It has been proposed that there should be a set of commands specifically for maintaining spec lists

1. Creating a spec list and adding to it:

```
spack spec-list create L1
```

This creates a directory ```spack/var/speclists/L1```

```
spack spec-list add L1 mpi
spack spec-list add L1 boost
spack spec-list concretize L1
spack spec-list install L1
spack spec-list module-load L1
```

I think

```
spack install --spec-list=L1…
```
	
would be a shorthand for adding a package to a spec list and installing it immediately. If the spec-list is in fact a list and previous entries haven't been concretized or installed, (UPDATE 5/23) then all prior entries should be concretized first.

2. Creating a spec-list+view as an environment

```
spack environment create E1
spack environment add-view /home/me/view/basedir/
spack environment enable-auto-update
spack environment add E1 mpi
spack environment add E1 boost
```

3. Installing a new package X->Z' to a spec list when you have Y->Z already, but X is just a command-line utility

```
spack install --environment=E1 X
>> Cannot install X, it requires Z' and Z is already installed in E1
spack install --environment=E1 --run-only X
```

## Road map

### spec list tracks a group of installations
  * A spec list is a list of tuples containing:
    * a user spec (the user spec is everything that a user would explicitly specify on the command line before Spack takes that and fills in the details).  This is exactly what the user entered on the command line for "spack install"
    * A concretized spec. It is only updated once the installation of the concretized specs is confirmed to succeed
  * Users can add to a spec list with "spack install"
    * "spack install --spec-list=foo <specs>"
    * This adds the explicit spec that the user asked for, and also lists out the concretized spec along with dependencies
    * If a previous install failed a user can just say "spack install --spec-list=foo" and it will check for the first un-concretized record
  * Allow users to take a spec list and install it. They can either install the explicit specs (and let spack re-concretize) or install the concretized specs that Spack chose
    * "spack install-list spec-list [new-list]"
    * If new-list is specified, the explicit specs are copied over and then as the old list items are handled the concretized entries are updated (they are only added once the install is confirmed to succeed)
    * If new-list is not specified then the specs from the list are installed in order
      * This approach differs from Elizabeth's at https://github.com/citibeth/spack/blob/SpackEnvironments/lib/spack/docs/spackenv.rst in the sense that it avoids overwriting entries in spec lists
    * When placing the concretized specs in the spec-list, they should be added in pre-order so that you can install them in order when going through the list again

### Add option to combine spec list with a view

* Add option so that when a user installs a package they can specify an environment, which includes a spec list and a view prefix; installed packages can be automatically added to the view associated with that environment
  * (use case) If the automatic-view-update option is enabled, this will also effectively activate every python extension that is installed into the environment (so a user doesn't have to separately install and activate extensions)
  * Initially this will just project everything that is installed, including the explicit/top-level packages along with the transitive dependencies
    * Over a long period of time, dependencies may get new versions, and so will start to conflict with old installed dependencies
    * If two conflicting instances of a package are built, then this will fail to add to the environment
  * "spack environment create <name>"
    * Creates a directory with a spec-list.yaml and an initial-spec-list.yaml (if the user specified to create an environment from an existing spec list)
    * "spack environment instantiate": installs each entry in the spec list (that has not been installed yet)
      * --concrete installs all the concretized specs from the initial-spec-list.yaml vs. doing a new concretization
    * Configuration file contains: location of view directory, whether to automatically add installed packages to views
    * "spack install --environment=X" uses the spec-list in the environment when performing an installation
      * Installing a new package to an environment before instantiating it will fail

### Add a command to load all of the modulefiles associated with a spec list

  * (use case) This is anticipated to be most useful for a sysadmin that maintains all their packages with Spack and wants to make binaries available to users to run; these users will also be doing their development - if they are doing any - with Spack
  * (use case) A user can create different environments for example where a package is built with different mpi implementations and load the set of associated packages for a given mpi by loading the spec list
  * This could also specifically load only the explicit packages (i.e. those explicitly mentioned when the user does a spack install)

### Allow spack to more easily reference previous installs. 

When specifying dependencies a user can reference a package name and a previous spec-list record
  * (use case A) User installs a specific instance of python and wants to build future python modules for that python
  * If the package has only been installed once in the spec list, the user shouldn't have to specify the record
    * ```spack install --spec-list=foo X ^[0]python```: install X and use the python installed with the first record in the list
    * ```spack install --spec-list=foo X ^[]python```

### Concretize new installs based on packages which were previously installed in a spec list

* When adding a new entry to a spec list, allow concretization to automatically use concretized specs from previous entries, i.e. when doing a series of installs incrementally, later installs use dependencies concretized in previous installs
  * (use case B) This is intended to support the use case that a user wants to set up all their dependencies with spack and then develop their software independently (or a sysadmin creates a software stack for someone else to use)
  * There could be a set of rules for when the concretizer is forced to use an installation of a previously-installed package. Simplest rule is force the concretizer to use all transitive deps of all previous packages
    * Use case (B) encourages "freezing" most packages in this manner, because for example if a link dependency is concretized in two different ways then it would be difficult to ensure which version is used. This includes whether or not both instances are added to the view, since they can both be used if their dependents are added to the view (e.g. a user adds X->Z, Y->Z', and W->[X, Y]).
    * You don't need to include previously concretized build deps. And if you are creating build deps, they shouldn’t need to be constrained by previously concretized specs (e.g. if you build python3 before and now you are building libx11 which needs python2 as a build dep, that should be OK)
    * It may be worthwhile to allow the user to specify that a particular package is not frozen for a particular install, and then just allow it to conflict with other packages; Spack can record the conflict so that in the future if another package attempts to link two conflicting packages (as recorded in the environment) then it can raise an error
    * Some of these solutions would also resolve use case (A) but use case (B) requires more of the concretizer so I don't necessarily want to hold up (A) on this

### Allow packages to control how they are added to views

  * (use case) python can set itself up so sys.prefix refers to the view prefix (and installing packages with pip modifies the view)
    * Otherwise as it is the user must still set PYTHONPATH
  * https://docs.python.org/3/library/site.html mentions if there is pyvenv.cfg in the dir above the python executable location (need to *copy* the python exe) then sys.prefix is set to that dir
    * For python 2.X, this may be set at install time: https://docs.python.org/2/library/sys.html
  * Future step: allow spack to make use of this view somehow when performing installations (so that you can install something with npm and then Spack can make use of that)

### Associate a packages.yaml with an environment

  * (use case) A user can then re-build a spec-list from the explicit (not concretized) specs while at the same time applying environment-specific preferences. For example if they want to develop a set of packages in one environment and use the latest non-development version in another
  * It would probably also make sense to have per-environment compilers.yaml (i.e. want to focus on providing a set of packages built with gcc-4.8.5 etc.)

### Give more control to user when reinstalling @develop packages

  * Use the external directory as the staging directory
  * Allow for skipping configure stage (so a user can just execute the make if they tweaked a package)
  * (use case) Combined with performing commands relative to a spec list, this should allow the user to incrementally develop packages while rebuilding them as fast as possible: "spack reinstall --spec-list=foo --make X"
    * This is an alternative to "spack setup" (1) avoids transitioning between spack and non-spack usage (which may be confusing to developers) and (2) automatically supports all build environments

### Notes

* Bundle packages (https://github.com/LLNL/spack/pull/3133) seem like they will be useful in addition to this
* Although I suggest an alternative to "spack setup" I think (https://github.com/LLNL/spack/pull/2664) will be important to merge