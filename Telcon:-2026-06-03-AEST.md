Wednesday June 3rd 5:30pm PT (UTC -7:00)

This is AEST 10:30am-11:30am (UTC +10:00) on Thursday June 4th, intended to be convenient for folks in that timezone

Invite Link: https://zoom-lfx.platform.linuxfoundation.org/meeting/94850368992?password=78c0653f-6501-4a71-9867-318f4bcdb728

## Attendees

* Peter Scheibel (host)
* Harshula Jayasuria

## Agenda

(No pre-planned topics, feel free to request one)

* Harshula: having difficulty getting spack to use already-installed packages
  * `target=x86_64` vs. `target=x86_64_v4`, this can interfere with cmake dependency
  * as in cmake will not be reused for differences like this

Went from

```
all:
  prefer:
  - 'target=x86_64' <---- changed this to x86_64_v4
```
  * then spack wanted to rebuild cmake with `target=x86_64_v4`
    * Ideally reuse would be favored for build-only deps
* Harshula: boolean variant where preferred option is set
  * Concretizer doesn't necessarily respect that
  * i.e. the concretization may choose a non-default value (w/ or without reuse)
  * Peter: sticky variants?