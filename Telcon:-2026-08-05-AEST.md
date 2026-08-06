Wednesday August 5th 5:30pm PT (UTC -7:00)

This is AEST 10:30am-11:30am (UTC +10:00) on Thursday August 6th, intended to be convenient for folks in that timezone

Invite Link: https://zoom-lfx.platform.linuxfoundation.org/meeting/94850368992?password=78c0653f-6501-4a71-9867-318f4bcdb728

## Attendees

* Peter Scheibel (host)
* Lachlan Whyborn
* Tommy Gatti
* Aidan Heerdegen
* Harshula Jayasuriya
* Paul Leopardi

## Agenda

This is for Q&A

* Tommy: external issue
  * multiple upstreams
  * each one has an mpi that resolves to the same hash
  * I do a "spack module tcl refresh --upstream-modules"
    * it says it can't do it for openmpi because there are 2 specs that clash
  * Tommy: will submit an issue
  * We agree that in this case, spack could generate a module for either hash
  * Tommy: for now we have a workaround: ignore one of the upstreams
  * Aidan: this relates to something we asked for 
    * Spack wants to generate a module file of its own for an external
    * we'd rather use the system module for openmpi (it does some extra stuff compared to the spack-generated module)
  * Overall ideal outcome: spack would use the system module for openmpi, and not report any conflict
  * Harshula: to stop the module file from being created https://github.com/ACCESS-NRI/spack-config/pull/112/changes
    * configure module file generation off for a given spec
    * however, this doesn't fully solve the problem, because spack wouldn't keep track of the system module to load that
  * Aidan: related issue at https://github.com/spack/spack/issues/35212
* Harshula: 2 specs in a spack.yaml
  * one needs gcc
  * one needs oneapi
  * can these both be in the same spack.yaml
  * Peter: yes
    * you may want to use `compiler_mixing: false` or spec groups to make compilers consistent for each of these
    * Tommy: using spack 1.1 (we thought that didn't have spec groups)
* Tommy: new spack.yaml template
  * We are adding metadata to the `spack:definitions` section
    * (Not to create specs, but to print out information on the env during pipelines)
* Harshula: if someone uses shared spack, some config is read-only, and some install trees are read only
  * ... and if a user did `spack isolate`
  * Would they have access to each part of spack
    * Peter: as of now no
  * Harshula: thinking of a case where a user runs `spack isolate` but does not have write access to spack core
    * General idea is that a user might want to collect all of their spack-generated artifacts into a single directory
    

