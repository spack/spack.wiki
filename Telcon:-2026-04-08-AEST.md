Wednesday April 8th 5:30pm PT (UTC -7:00)

This is AEST 10:30am-11:30am (UTC +10:00) on Thursday April 9th, intended to be convenient for folks in that timezone

Invite Link: https://zoom-lfx.platform.linuxfoundation.org/meeting/94850368992?password=78c0653f-6501-4a71-9867-318f4bcdb728

## Attendees

* Peter Scheibel (host)
* Harshula Jayasuriya
* Tommy Gatti
* Davide Marchegiani
* Aidan Heerdegen
* Paul Leopardi

## Agenda

(No pre-planned topics, feel free to request one)

* What QA is run by the Spack project on `spack-packages` `develop` branch and releases like `v2026.03.0`?
  * https://github.com/spack/spack-packages/tree/develop/stacks
  * Harshula: could you build any new package?
    * Peter: I think for anything to be built, it has to be in a stack
  * Motivating example: we wanted a new version of a package, pulled latest spack-packages, but saw a gcc bug
  * What extra testing does a package release do
* modules.yaml: Does it make sense to set both `exclude_implicits` and `hide_implicits` to true? Are they intended to be used mutually exclusively?
  * https://spack.readthedocs.io/en/latest/module_file_support.html#autoloading-and-hiding-dependencies
  * (can't find `exclude_implicits` doc)
  * We use an older version of environment modules which doesn't work with hide-implicits
  * Request: documentation on the intersection of exclude_implicits and hide_implicits (are they both allowed? what does it mean if they are?)
  * Harshula: found https://github.com/spack/spack/pull/40955
* Harshula: https://github.com/ACCESS-NRI/spack/ is a fork of the spack repository.
  * Made it so it cannot run without https://github.com/ACCESS-NRI/spack-config
  * see also: https://github.com/ACCESS-NRI/spack/pull/30
  * Spack's CI is failing as a result. Need advice on how to clone `spack-config` in Spack's CI workflow.
  * Request: specify destination for git include paths
    * Like `destination` in repos.yaml
