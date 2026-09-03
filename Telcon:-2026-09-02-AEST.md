Wednesday September 2nd 5:30pm PT (UTC -7:00)

This is AEST 10:30am-11:30am (UTC +10:00) on Thursday September 3rd, intended to be convenient for folks in that timezone

Invite Link: https://zoom-lfx.platform.linuxfoundation.org/meeting/94850368992?password=78c0653f-6501-4a71-9867-318f4bcdb728

## Attendees

* Peter Scheibel (host)
* Harshula Jayasuriya
* Tommy Gatti
* Aiden Heerdegen
* Paul Leopardi

## Agenda

This is for Q&A
* Seeking advice on https://github.com/ACCESS-NRI/spack-config/blob/main/v1.1/modules.yaml .
  * e.g. https://github.com/spack/spack-packages/blob/71c068c32de4ded36f26e8478afda8f6e53bab80/repos/spack_repo/builtin/packages/babeltrace2/package.py#L46 . What should we do to avoid needing https://github.com/ACCESS-NRI/model-tools/blob/a66714ef5ecf2630b556bc7023b217bf877ab3fd/babeltrace2/spack.yaml#L49 ?
  * Peter's summary: Module files "associated with" an env are not removed when the env is removed
  * Peter: if module root is set to be the env dir, then this
* Seeking advice on https://github.com/ACCESS-NRI/spack-config/issues/129
  * This is about git based package repos
  * When we activate an env, there's a lot of noise about cloning those repos
  * Some users are confused about what it means when they change the env and that happens
  * How could we reduce the verbosity of that?
  * Tommy: can we set env vars to point to a git config that sets advice/detached-head=false?
    * env_vars.yaml file is read by spack and those are added
    * Peter: not sure if `spack env activate` is guaranteed to set these env vars before doing the clone
* Seeking advice on toolchains:
```
spack:
  specs:
  - access-om2@latest %%access_oneapi
```
Vs
```
spack:
  specs:
  - access-om2@latest
...
  packages:
    all:
      require:
      - '%access_oneapi'
```
  * Peter: I know the second option forces using `%access_oneapi` for build dependencies like cmake
    * I'm not sure about the second
    * We looked at https://github.com/ACCESS-NRI/MOM6/actions/runs/33594575448/job/100135792524#step:20:41, it looks like `%%` does not apply constraints "past" build-only deps (e.g. cmake)
* Other topic: `exclude_implicits` stops `autoload: direct`
  * We actually want "hide_implicits", but the module version is too old
  * Peter: can you insert values into modules that makes it distinguishable and possible to ignore