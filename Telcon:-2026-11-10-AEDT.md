Tuesday November 10th 4pm PT (UTC -8:00)

This is AEDT 11am-12pm (UTC +11:00) on Wednesday November 11th, intended to be convenient for folks in that timezone

Invite Link: https://zoom-lfx.platform.linuxfoundation.org/meeting/94850368992?password=78c0653f-6501-4a71-9867-318f4bcdb728

## Attendees

- Peter Scheibel (host)
- Tommy Gatti
- Harshula Jayasuriya
- Aidan Heerdegen
- Phellipe Couto

## Agenda

### How tests are triggered in spack

https://spack.readthedocs.io/en/latest/packaging_guide_testing.html

Build-time tests:

```
from spack.package import *

class MyPackage(AutotoolsPackage):
    @run_after("build")
    @on_package_attributes(run_tests=True)
    def check_build(self):
        # Run after the build phase when --test is passed (before install time)
        # If this test fails, the package is not installed (or reinstalled)
        # `spack test` will not run this test (so for example if you add this after performing a package installation, the only
        # way to run it would be to do a reinstall)
        # Note that if all you want to run is "make check", Autotools packages get that for free: https://spack.readthedocs.io/en/latest/packaging_guide_testing.html#adding-installation-phase-tests
        make("check", "custom-arg")
```

and `spack install --test=root mypackage`

Post-build tests (run any time after an install):

```
from spack.package import *

class MyPackage(Package):
    def test_example(self):
        # This method will only ever run if you do `spack test`, not e.g. for `spack install --test...`
        # You can add this after a package installs, and run it with `spack test...`
        expected = "Done."
        example = which(self.prefix.bin.example)
        out = example(output=str.split, error=str.split)
        assert expected in out, f"Expected '{expected}' in the output"
```

and

```
spack install
spack test run mypackage
```

### Q&A

* Advice on https://github.com/ACCESS-NRI/access-spack-packages/issues/511 ?
  * (Peter: attempting to paraphrase) There is an upstream ROMS package: should I copy it, or inherit it?
    * Header file defining model (placed in a git repo)
  * Aidan: see: https://github.com/spack/spack-packages/blob/develop/repos/spack_repo/builtin/packages/roms/package.py#L77-L81
  * Peter: recommend defining an inherited package in the ACCESS-NRI repo that defines a resource for custom header file
    * (we agreed that resource was unnecessary for this case)
  * See: https://github.com/llnl/benchpark/blob/develop/repos/spack_repo/benchpark/packages/cuda/package.py

* Tommy: good "canonical" examples of `test_...` methods in builtin repo?
  * Peter: will look into it

* Tommy: if a test fails, the `spack install --test` output is confusing (can be hard to know if the failure occurred during install, vs. as part of check)

* What are the known issues with: `autoload: run` if `module load` is only used at runtime? "direct is the most correct choice, but run is often sufficient and may be faster to load."
  * Peter: this would only be a problem if link dependencies defined environment variables (biggest hint would be if a link-but-not-run dependency had a `setup_dependent_run_environment` method)
    * Generally these kinds of problems are theoretical though, so as far as "known" in the sense of having links to reported issues, I'm not aware of any (but in terms of how things are modeled, I can come up with scenarios where this configuration would lead to an incomplete environment setup)

* https://spack.readthedocs.io/en/v1.1.1/module_file_support.html#autoloading-and-hiding-dependencies Vs https://spack.readthedocs.io/en/latest/module_file_support.html#autoloading-and-hiding-dependencies. Why was this text removed? "Lmod should support hiding implicits in general, while Environment Modules requires version 4.7 or higher."
  * Peter: I think this is mainly because environment modules 4.7 was released in 2018; hide_implicits is still supported (and recommended)