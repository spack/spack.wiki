# Proposals

Here are some proposals to consider.

## [Packaging] Externalize package versions

Shall we consider externalize version from packages? i.e. read `versions.yaml` next to `packages.py` and programmatically fill versions and deps in `Packages` from `versions.yaml`.

Such approach is much easier to automate
- Current:
  - add a line in packages.yaml
  - manually verify sha256
  - merge via PR
- (new) semi-automated:
  - likely write-once package.yaml that reads `versions.yaml` for (version, source, hash, deps, etc)
  - generate `versions.yaml` from repo index (e.g. pypi), can be done from CI on a trusted platform
  - new versions add automatically, only build bugs would be fixed via PR

Backer: @kftsehk(@kftse-ust-hk)

## [Packaging] Support for platform-dependent source

Had a case find it difficult to incorporate platform-dependent source support, since `Version` api does not support `platform/os/target/arch`. Turns out `Resource` api has it, work-around by
- declaring `version.json` as source for any `Version`
- declaring `(platform, os, target, version) => (installer_url, sha256hash)` as `Resource` conditioned on `when="@x.y.z platform=... os=... target=...`.

Found this approach works with cache as well.

A working example: https://github.com/spack/spack/pull/48603

Backer: @kftsehk(@kftse-ust-hk)

## [Automation] Update `py-*` from pypi package index

I think it can be achived given
  - we allow programmatic generated `versions.yaml` (e.g. via ci bot to pull some index)
  - a sufficiently powerful `versions.yaml` that would allow specifying complex deps chain resolution of pypi packages's
    - python_version
    - pip package deps specified in range

Possibly in another repo, not the `builtin`, as it follows entirely different update strategy.

Backer: @kftsehk(@kftse-ust-hk)

## [Developer Experience] Local lock

Add to `config:locks = [false|true]` a new value `local`, which behaves like
- creating `.spack-db/{lock,prefix_lock,failure_lock}` on local filesystem, e.g. `${tempdir}` or `/run/user` - using that for lock instead of `.spack-db/*lock`

This would greatly improve package build efficiency by concurrent building multiple envs on a single machine, especially for the case of NFS where server-side lock is expensive.

Note that local lock does not work if building on multiple machine, but a modern HPC with 256 core would be an overkill even for building 4-5 packages concurrently. Most of the time are spent in serial `./configure`.

I had tested this approach by
- softlink `.spack-db/{lock,prefix_lock,failure_lock}` file to files in `/dev/shm`
- `spack -e <env-name> install --only-concrete &` 4 or 5 envs at a time

Backer: @kftsehk(@kftse-ust-hk)

## [Docs] Advise that site installation should precompile `__pycache__` for read-only user

If you are offering a read-only spack instance to your fellow colleagues, make sure you compile all python file's pyc using `python -m compileall` for all potential python minor versions (`3.8`, `3.9`, ...) your fellow colleagues would use.

If not, it will vastly slow down spack for your users, due to approx. 5 failed filesystem access for every python file used without cache.

The `strace` flow resembles following (I don't have a trace at hand)

- stat the cache dir `__pycache__`: FAIL
- attempt create dir: FAIL
- stat `__pycache__/[name].pyc`: FAIL
- jit compile a pycache
- attempt create dir: FAIL
- open `__pycache__/[name].pyc` for write: FAIL
- exec the cache

It is the case for ALL python scripts (e.g. those installed from other packages into `$spack/opt/share` too.

Backer: @kftsehk(@kftse-ust-hk) @becker33