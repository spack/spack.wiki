Bernhard Kaindl:

This is my suggestion for the TSC:

Headline: Packaging tests

Domain: Testing of changes to recipes (before PR submission and during CI tests)

Problem statement: Recipes not covered in current GitLab CI are not built in CI.

An initial investigation by Bernhard Kaindl(me) has yielded some research results:

- Without declaring what changes a PR makes to a package these changes can be detected from the PR diff.
  - While the detection of those changes is not 100% reliable, most simple cases are detectable:
    - Changes to the package versions in the changes to the recipes or version-specific changes
    - Changes to the package variants in the changes to the recipes or variant-specific changes
    - Changes to the package's build_systems.
  - From `spack info <package>`, the current status of the updated recipes can be gathered:
    - The preferred version of each changed package
    - The list of versions of each changed package
    - The variants of each changed package
    - The build systems of each changed package
    - The list of dependent packages of each changed package
      - The versions, variants and build_systems of dependent packages can be gathered (recursively)
 
- If (as an idea) the recipe can provide a function or dictionary of versions and variants to check,
  those versions could be prioritized for packaging tests.

- Based on this information, a packaging test can issue a list of package builds for testing

- Problems:
  - Some packages, have complex variants, and some variants (e.g. `~mpi`, `+serial`) may not be well-supported.
    - While known to users and maintainers of those packages such `notest` flags for variants may be helpful.
    - In other cases, such variants may work but need specific backends. Conflicts or testable sets of variants should be declared.

  - For some variants, the dependencies of those variants may fail to build in spack
  - For some packages, build dependency versions or variants not tested by the PR submitters may cause build failures
    - Those cases might puzzle or confuse PR submitters and can be hard to diagnose initially.
      - Those need in-depth investigation once. After such issues are fixed, submitting package updates would be fine.