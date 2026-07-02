Wednesday July 1st 5:30pm PT (UTC -7:00)

This is AEST 10:30am-11:30am (UTC +10:00) on Thursday July 2nd, intended to be convenient for folks in that timezone

Invite Link: https://zoom-lfx.platform.linuxfoundation.org/meeting/94850368992?password=78c0653f-6501-4a71-9867-318f4bcdb728

## Attendees

* Peter Scheibel (host)
* Sebastian Paucar
* Harshula Jayasuriya
* Paul Leopardi
* Aidan Heerdegen

## Agenda

* https://github.com/spack/spack-packages/pull/5191
  * Peter, in some cases the failures are runner crashes
    * for e4s stack for example, 19 failures and all of them were runner failures (i.e. not a problem with the new cmake version)
    * Changing anything about cmake kicks off ~10^3 packages builds
    * So runner failures are likely to come up
    * I'll check internally if we have a strategy for nodes with many dependents like cmakes
* Concretization sometimes takes quite a while. Is it possible to have a progress bar/loading symbol?
  * Peter: for `unify:false`, modern spack will output progress as specs are concretized
    * for `unify:true` (or `when_possible`) I don't think there's a way for us to determine that
  * Harshula: is there a `--verbose` mode for clingo?
    * Peter: I think so, but for unsatisfiable requests I'm not sure if the output could inform a user that the process hung
      * (I should ask internally though)
* https://github.com/ACCESS-NRI/access-spack-packages/pull/443#discussion_r3495882531
  * For a spec `foo@git.commit=x.y`, we want to require that `x.y` is a version listed explicitly in the package.py
    * Peter: not sure if we support that, I will check
* https://github.com/spack/spack/issues/52580 ([Debuggable Installations for Spack Packages, CERN HSF GSoC](https://hepsoftwarefoundation.org/gsoc/2026/proposal_Spack_DebuggableInstalls.html))
  * Problem: compiler embeds staging paths into binaries
    * so if you do `-g`, there is a problem post build when it comes time to debug
  * Project is divided into 4 steps:
    * inject file-prefix-map, so debugger can find it
  * Peter: I think https://github.com/spack/spack/pull/50338 is relevant to step 2
