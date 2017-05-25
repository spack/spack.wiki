### Intro

Spack makes it easy to install anything you want, and you can install many different versions and configurations of a package simultaneously. We want to make it easier to use these packages.  That includes running them and developing with them (linking to them).

An **environment** is a context describing a consistent working set of packages.

1. A context is a set of packages.
1. A context can be used for:
    * Running packages from the command line, as a user.
    * Developing packages, potentially outside of Spack.
1. Contexts can be shared and rebuilt (reproduced) by different Spack instances.
1. Spack guarantees that packages in a context will be consistent.
    * Consistency depends on how the environment is to be used (run or develop)

Spack will provide commands to create, share, modify, swap, and rebuild environments.

## Use cases

### 0. Reproducing a stack

A user creates an environment and installs some packages. The user can:

1. export a description of the packages
1. give it to another user, who can then rebuild it.

The user may be working at a different site. Their system may not have the same compiler and may not be the same OS (this might be trickier so I'm curious who agrees with it). They may want to build with the same instance of Spack (the same core code and the same package repository).

### 1. Multiple MPI Stacks

A system administrator supports two teams that build their programs against different MPI/BLAS/LAPACK stacks with different compilers.

* The system administrator should be able to name the stacks and specify which versions/configurations of MPI/BLAS/etc. are in the stacks.
* The users should be able to build their software against the stacks either:
    * by loading modules, or
    * by pointing their build system at per-stack directories

Given two stack descriptions, E1 and E2:

```
spack install --environment=E1 mpi%gcc@5.1
spack install --environment=E1 netlib-lapack%gcc@5.1
spack install --environment=E2 mpi%gcc@6.3
spack install --environment=E2 atlas%gcc@6.3
```

### 2. Upgrade a package in an environment

A sysadmin uses Spack to provide an environment with MPI, BLAS, and LAPACK. The environment uses Open MPI 1.10.1 and they want to upgrade it to the latest version. They are OK with rebuilding the environment to support this but they want all other packages to use the same versions (and variants) as before.

### 3. Develop multiple packages in a DAG

A user has created Spack package descriptions for multiple packages they are developing. They want to use Spack to create an environment where they can develop one or more of these packages. If the packages are dynamically linked, they may want the option to rebuild a package and have the dependents make use of it without rebuilding them. This environment is self-contained in the sense that they are not going to build additional packages outside of the original set. The user may want to export spack settings to the format of another build system that is supported by an IDE.

Both this and (U1) describe cases where users are building with packages created by Spack. This describes a case where Spack can help out more if the user is willing to describe all the packages they are developing with spack.

(currently spack setup and spackdev are anticipated to fulfill this requirement)

### 4. Python2 and python3 in the same environment

Do people want this? Note this is different than an environment with python3 where some packages are built with python2.

## Consistency requirements

### Run environment

The sysadmin provides a set of binaries for a user to run. For any two binaries provided, they must use the same run dependencies: if you have binaries X, Y, and Z, and X and Y run Z, then they must run the same version of Z. This may seem trivial from a user perspective but it places requirements on the concretizer. 

### Build environment

A sysadmin provides a set of libraries for the user to build against. They do not have to use Spack. In this case, for any two libraries in view/lib, they must use the same dependency libraries: if you have libraries X, Y, and Z, and X->Z and Y->Z, then both X and Y must link to the same Z.

The self-contained environment described in (U3) is not bound by this constraint, but (U1) is

### Mixed

A sysadmin may want to provide some packages that only need to be run (e.g. emacs) along with a set of libraries. The set of run-only and build packages have the constraints described above.

## Road map

### Create a spec-list object to maintain separate contexts (U0, U1, U2)

A sysadmin can use spec lists to maintain separate sets of (potentially conflicting) packages for different users. A spec list tracks the following information:

* For each package the user installed, what did they explicitly ask for: this is the user spec, which omits all of the details that are not specified by the user
* For each package that was installed, what exactly was installed: this includes details like the exact compiler used, and all details that Spack "fills in"
* As an implementation detail, it may also need to maintain an intermediate representation between these two

The command syntax for this may look like:

```
spack environment create E1
```

This creates a directory ```spack/var/environments/E1```

```
spack environment add E1 mpi
spack environment add E1 boost
spack environment concretize E1
spack environment install E1 #install all the concretized specs
```

(U1) suggests a shorthand for adding a spec to an environment and installing it:

```
spack install --environment=E1 mpi
```

When a user wants to upgrade a specific package they produce a new environment:

```
spack environment replace E1 E2 foo@...
```

This would create a new environment E2 which has all the same specs, except that foo differs between them.

### Modifying the user environment with spec-lists (U1) 

Add functionality to allow:

* Loading the modules for all packages in a spec-list
* Creating a view (a merged prefix with bin/ and lib/)

```
spack environment module-load E1
```

### Improve reproducibility (U0)

Track the version (git commit id) of spack used to install each package

### Combine a spec-list with a view (U1)

Create an environment object which refers to the spec-list and the view. If the user enables it, modifying the spec-list can automatically update the view (so for example as the user installs packages to the environment, they automatically become available in the environment).

### Build new packages using existing dependencies (U1)

```
spack install --environment=E1 python@3.5.1+foo
spack install --environment=E1 py-flake # this uses the python install from before
```

Installing a new package X->Z' to a spec list when you have Y->Z already, but X is just a command-line utility:

```
spack install --environment=E1 X
>> Cannot install X, it requires Z' and Z is already installed in E1
spack install --environment=E1 --run-only X
```

An interim solution (while concretizer updates are pending) may simply allow users to be explicit about this:

```
spack install --env=E1 X ^[0]python # install X and use the python installed with the first record in the list
```