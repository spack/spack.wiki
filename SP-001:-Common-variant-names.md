Proposal by Mark Miller, LLNL

There are a number of aspects of package installation that are frequently duplicated from package to package.

In Spack parlance, these might be best considered variants. However, in some sense they are global variants as they effect many packages in the same way.

I'd like to start a list of these here and keep track of this. Here's a start

* `+test` means to both build and run tests as part of installation (failing the installation if tests don't pass), default=False
* `-tools` means to NOT build/install support tools (for example, for HDF5, I don't wanna build/install support tools like h5ls on compute nodes, only for login nodes)
* `+examples` means to build/install examples

## debug/optimized
* `+debug` means to build a package with (maximal) debugging features enabled (e.g. -g, -DNDEBUG, etc., maybe special profiling features enabled, etc.)
* `-debug` means to build optimized (production) -O3, etc.

## shared/static
* `+shared` means to build both shared and static libraries in the install point
* `-shared` means to build only static

## 32bit/64bit
* `+64bit` means to build both 32 and 64 bit libraries
* `-64bit` means to build only 32 bit

## fortran/cxx/c
* `+fortran` means to build (all) fortran interfaces (where available) when fc compiler is specified
* `+cxx` means to build C++ interfaces (where available) when cxx compiler is specified
* `+c` means to build C interfaces

Note that C/CXX interface variant switches may be less relevant as typically whenever you have a C compiler, you also have a C++ compiler. The same hasn't always tended to be true for Fortran though (OS X for example) and so having that variant switch is important. OTOH, maybe specifying a fortran compiler is sufficient cause to enable fortran wherever its possible and all three of these variant switches can be argued away.

## serial/parallel
* `+parallel` means to build both serial and parallel variants
* `-parallel` means to build only serial variant

In a context where the only parallelism comes from MPI, this works. In a context where there are multiple forms of parallelism (threads, mpi, etc.) it gets more complicated and `parallel` may not be the appropriate moniker. Nonetheless, there are a lot of libraries out there that are designed to work in serial and (MPI) parallel. More thought is required here.

## Other switches since starting this page
* handling of -DNDEBUG in production/optimized builds
* handling of -PIC, -fPIC, -qpic and variants (already have a post in google groups about this). Its essential of the package you are building will ever be intended to be used in the creation of shared object (.so).

Please comment/revise and add to this list
```