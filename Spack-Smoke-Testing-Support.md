## What is smoke testing in Spack?

Smoke tests are intended to be quick tests of the installation of a package to determine whether more extensive regression testing should be performed.  These tests will ideally check the core functionality of the package.

## How does Spack support smoke testing?
### Features

Smoke (or install) test support was added in PR [15702](https://github.com/spack/spack/pull/15702).  Preliminary capabilities include the ability to:

* define multi-part tests;
* copy files and directories from staged source during the installation process;
* run arbitrary executables (including compilation and linking);
* add arbitrary files for use in the tests; and
* run smoke tests on an arbitrary number of packages under a single name (or alias).

Spack tracks and logs the output of multi-part tests during execution.

### Command line

```
usage: spack test [-h] SUBCOMMAND ...

run spack's tests for an install

positional arguments:
  SUBCOMMAND
    run       Run tests for the specified installed packages.
    list      List all installed packages with available tests.
    find      Find tests that are running or have available results.
    status    Get the current status for a particular Spack test suites.
    results   Get the results from Spack test suites (default all).
    remove    Remove results for a test from the test stage.

optional arguments:
  -h, --help  show this help message and exit
```

### spack test list
## Which built-in packages illustrate smoke testing features?

The table below reflects early smoke tests for a subset of packages.  These tests were used to establish a preliminary test framework within Spack based on actual packages. 

| Package     | Version Checks | Copies From Source | Compiles Source | Adds Test | Notes |
|:-----------:|:--------------:|:------------------:|:---------------:|:---------:|-------|
| berkeley-db | Y | N | N | N | |
| binutils    | Y | N | N | N | |
| c           | N | N | Y | Y | Adds one test source file |
| cmake       | Y | N | N | N | |
| cxx         | N | N | Y | Y | Adds four test source files |
| emacs       | Y | N | N | N | |
| fortran     | N | N | Y | Y | Adds two test source files |
| hdf         | Y | Y | N | Y | Copies test files; runs sequence of binaries; adds expected test output |
| hdf5        | Y | N | N | Y | Adds simple hdf5 file and expected dump output; runs existing _check_install_ |
| libsigsegv  | N | Y | Y | Y | Copies and runs 5 built examples; adds one test source file |
| libxml2     | Y | N | N | Y | Adds DTD and XML files used in tests of installed binaries; runs existing _import_module_test_ |
| m4          | Y | N | N | Y | Adds example _m4_ and expected output files |
| mpi         | N | N | Y | Y | (VIRTUAL) Adds, compiles, and runs (single processor) two test source files |
| openmpi     | Y | Y | Y | N | Copies, builds (via make), and runs source _examples_; also runs _mpi_ tests |
| patchelf    | Y | N | N | Y | Adds and uses example |
| perl        | Y | N | N | N | Hard codes and uses an example |
| py-accimage | N | N | N | N | _review needed_ |
| py-vermin   | N | N | N | N | Runs `make test`; _review needed_ |
| python      | N | N | N | N | Uses hard-coded examples |
| sqlite      | Y | N | N | Y | Adds and runs binaries against simple example database |
| umpire      | N | N | N | Y | Copies build tests; runs subset of benchmark, cookbook, example, plots, tools, and tutorials |

## References

