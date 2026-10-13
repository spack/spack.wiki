Tuesday October 6th 5pm PT (UTC -7:00)

This is AEDT 11m-12pm (UTC +10:00) on Wednesday October 7th, intended to be convenient for folks in that timezone

Invite Link: https://zoom-lfx.platform.linuxfoundation.org/meeting/94850368992?password=78c0653f-6501-4a71-9867-318f4bcdb728

## Attendees

* Peter Scheibel (host)
* Paul Leopardi
* Tommy Gatti
* Aidan Heerdegen
* Harshula Jayasuriya
* Li Wang

## Agenda

This is for Q&A

- Paul (not asking as a spack question but as an aside) have many older openmpi versions
  - We had an issue where spack and non-spack builds used different openmpi versions
  - We're trying to consolidate which versions of openmpi we're using
  - Many users are used to building things w/o spack, and want bitwise reproducibility
- Harshula: when we set an external for python
  - "python@version", nothing following
  - Spack assumes the target is x86_64, even though we don't specify that in the config
  - packages.yaml has `target: [x86_64_v3]`
  - If I say `spack install python... target=x86_64_v3`, then spack builds it
  - Peter: what does `spack arch` print?
    - Harshula: `x86_64_v4`
  - Harshula: the outcome I want
    - `spec: python@version target=*`
    - The issue is that if x depends on python, then if you say `x target=x86_64_v3` then it builds another python
    - We don't want to set `buildable: false`, because in fact if a user wants a different version of python then spack should install it
    - Opened issue https://github.com/spack/spack/issues/53202
- Harshula: since moving to 1.1, we've had several issues with concretization and targets
  - e.g. above
  - I'll verify whether these are still problems in 1.3 
- Asking about `spack develop`
