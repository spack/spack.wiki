## What is stand-alone/smoke testing in Spack?

Stand-alone (or smoke tests) are intended to be quick checks of the installation of a package -- weeks to months later -- to determine whether more extensive regression testing should be performed and to provide confidence that the installation still works as the system evolves.  These tests will ideally check the core functionality of the package.

Refer to the Spack documentation on [stand-alone tests](https://spack.readthedocs.io/en/latest/packaging_guide.html#stand-alone-or-smoke-tests) for additional information.

## How does Spack support stand-alone testing?
### Features

Stand-alone test support was added in PR [15702](https://github.com/spack/spack/pull/15702) and integrated into Spack as an experimental feature in v0.16.  Preliminary capabilities include the ability to:

* define multi-part tests;
* copy files and directories from staged source during the installation process;
* run arbitrary executables (including compilation and linking);
* add arbitrary files for use in the tests; and
* run smoke tests on an arbitrary number of packages under a single name (or alias).

Spack tracks and logs the output of multi-part tests during execution when the `self.run_test()` method is used for test parts.


### Command line

```
usage: spack test [-h] SUBCOMMAND ...

run spack's tests for an install

positional arguments:
  SUBCOMMAND
    run       Run tests for the specified installed packages.
    list      List all installed packages with available tests.
    find      Find tests that are running or have available results.
    status    Get the current status for the specified Spack test suite(s).
    results   Get the results from Spack test suite(s) (default all).
    remove    Remove results from Spack test suite(s) (default all).

optional arguments:
  -h, --help  show this help message and exit
```

## Which built-in packages illustrate stand-alone testing capabilities?

The table below reflects early smoke tests for a subset of packages intended to illustrate preliminary smoke (or install) tests for packages.  Additional packages have been included when their smoke tests add a new twist to the process.  You can get a list of packages that have at least preliminary tests using the `spack test list` command:

```
usage: spack test list [-ha] [tag [tag ...]]

List installed packages with available tests.

positional arguments:
  tag         limit packages to those with all listed tags

optional arguments:
  -a, --all   list all packages with tests (not just installed)
  -h, --help  show this help message and exit
```

In some cases, tests may only be inherited from parent and or virtual packages (e.g., `PythonPackage`, `mpi` providers).

The meaning of each column in the table below is:

* **Package** is the name of the built-in package
* **Version Checks** has a _Y_ (for _yes_) if the smoke test includes version checks for one or more installed binary, otherwise _N_ (for _no_)
* **Copies From Source** has a _Y_ if the package copies files and or directories during the install process, otherwise _N_
* **Compiles Source** has a _Y_ if the smoke tests compile source file(s) before running smoke tests, otherwise _N_
* **Adds _test_** has a _Y_ if the package has a _test_ subdirectory containing one or more smoke test file, otherwise _N_
* **Notes** provide optional information about the package smoke tests

| Package     | Version Checks | Copies From Source | Compiles Source | Adds _test_ | Notes |
|:-----------:|:--------------:|:------------------:|:---------------:|:---------:|-------|
| [amrex](https://github.com/spack/spack/blob/develop/var/spack/repos/builtin/packages/amrex/package.py) | N | Y | Y | N | Uses _make_ to build and run the tests |
| [arborx](https://github.com/spack/spack/blob/develop/var/spack/repos/builtin/packages/arborx/package.py) | N | Y | Y | N | Uses _cmake_, _make_, and _ctest_ for building and running the tests |
| [berkeley-db](https://github.com/spack/spack/blob/develop/var/spack/repos/builtin/packages/berkeley-db) | Y | N | N | N | |
| [binutils](https://github.com/spack/spack/blob/develop/var/spack/repos/builtin/packages/binutils)    | Y | N | N | N | |
| [biobambam2](https://github.com/spack/spack/blob/develop/var/spack/repos/builtin/packages/biobambam2/package.py) | N | Y | N | N | Copies three bash scripts; uses Spack's `filter_file` to modify the paths in one script to work as a smoke test |
| [c](https://github.com/spack/spack/blob/develop/var/spack/repos/builtin/packages/c)           | N | N | Y | Y | Adds one test source file |
| [cmake](https://github.com/spack/spack/blob/develop/var/spack/repos/builtin/packages/cmake)       | Y | N | N | N | |
| [cxx](https://github.com/spack/spack/blob/develop/var/spack/repos/builtin/packages/cxx)         | N | N | Y | Y | Adds four test source files |
| [emacs](https://github.com/spack/spack/blob/develop/var/spack/repos/builtin/packages/emacs)       | Y | N | N | N | |
| [fortran](https://github.com/spack/spack/blob/develop/var/spack/repos/builtin/packages/fortran)     | N | N | Y | Y | Adds two test source files |
| [hdf](https://github.com/spack/spack/blob/develop/var/spack/repos/builtin/packages/hdf)         | Y | Y | N | Y | Copies test files; runs sequence of binaries from the test files; adds expected test output |
| [hdf5](https://github.com/spack/spack/blob/develop/var/spack/repos/builtin/packages/hdf5)        | Y | N | N | Y | Adds simple hdf5 file and expected dump output; runs existing _check_install_ |
| [heffte](https://github.com/spack/spack/blob/develop/var/spack/repos/builtin/packages/heffte/package.py) | N | Y | Y | N | uses _make_ to build and run the tests |
| [libxml2](https://github.com/spack/spack/blob/develop/var/spack/repos/builtin/packages/libxml2)     | Y | N | N | Y | Adds DTD and XML files used in tests of installed binaries; runs existing _import_module_test_ |
| [m4](https://github.com/spack/spack/blob/develop/var/spack/repos/builtin/packages/m4)          | Y | N | N | Y | Adds example _m4_ and expected output files |
| [mpi](https://github.com/spack/spack/blob/develop/var/spack/repos/builtin/packages/mpi)         | N | N | Y | Y | (VIRTUAL) Adds, compiles, and runs (on a single processor) two test source files |
| [openmpi](https://github.com/spack/spack/blob/develop/var/spack/repos/builtin/packages/openmpi)     | Y | Y | Y | N | Copies, builds (via make), and runs source _examples_; also runs _mpi_ tests |
| [parallel-netcdf](https://github.com/spack/spack/blob/develop/var/spack/repos/builtin/packages/parallel-netcdf/package.py)  | N | Y | Y | N | Copies and compiles example; runs using any/all available from `mpirun`, `mpiexec`, and `srun`; also cleans up |
| [patchelf](https://github.com/spack/spack/blob/develop/var/spack/repos/builtin/packages/patchelf)    | Y | N | N | Y | Adds and uses example |
| [perl](https://github.com/spack/spack/blob/develop/var/spack/repos/builtin/packages/perl)        | Y | N | N | N | Hard codes and uses an example |
| [py-accimage](https://github.com/spack/spack/blob/develop/var/spack/repos/builtin/packages/py-accimage) | N | N | N | N | _TBD: Is the test method meant to be a smoke test?_ |
| [py-vermin](https://github.com/spack/spack/blob/develop/var/spack/repos/builtin/packages/py-vermin)   | N | N | N | N | Runs `make test`; _TBD: Is the test method meant to be a smoke test?_ |
| [py-warpx](https://github.com/spack/spack/blob/develop/var/spack/repos/builtin/packages/py-warpx/package.py) | N | N | N | N | Uses module import tests inherited from the _python_ package |
| [python](https://github.com/spack/spack/blob/develop/var/spack/repos/builtin/packages/python)      | N | N | N | N | Uses hard-coded examples |
| [raja](https://github.com/spack/spack/blob/develop/var/spack/repos/builtin/packages/raja)      | N | Y | N | N | Copies build examples; runs subset of examples |
| [sqlite](https://github.com/spack/spack/blob/develop/var/spack/repos/builtin/packages/sqlite)      | Y | N | N | Y | Adds and runs binaries against simple example database |
| [umpire](https://github.com/spack/spack/blob/develop/var/spack/repos/builtin/packages/umpire)      | N | Y | N | N | Copies build tests; runs subset of copied benchmark, cookbook, example, plots, tools, and tutorials |
| [warpx](https://github.com/spack/spack/blob/develop/var/spack/repos/builtin/packages/warpx/package.py) | N | Y | N | N | Runs their app (only if built) |
