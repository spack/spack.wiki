## What is smoke testing in Spack?

Smoke tests 

## How does Spack support smoke testing?

## Which built-in packages illustrate smoke testing features?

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

https://github.com/spack/spack/pull/15702