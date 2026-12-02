Tuesday December 1st 4pm PT (UTC -8:00)

This is AEDT 11am-12pm (UTC +11:00) on Wednesday December 2nd, intended to be convenient for folks in that timezone

Invite Link: https://zoom-lfx.platform.linuxfoundation.org/meeting/94850368992?password=78c0653f-6501-4a71-9867-318f4bcdb728

## Attendees

- Peter Scheibel (host)
- Harshula Jayasuriya
- Tommy Gatti

## Agenda

This is for Q&A. Feel free to suggest agenda items.

* One of my colleagues faced the following issue with llvm-ar detection: https://github.com/ACCESS-NRI/spack-config/issues/143 . He also opened the following CMake issue: https://gitlab.kitware.com/cmake/cmake/-/work_items/28344 . Will this impact other Spack users too?
  * CMake's detection mechanism falters because of intermediate wrapper

```
[GDATA]/apps/spack/1.1
├── access-spack-packages
├── bootstrap
├── cache
├── environments
├── logs
├── release
├── restricted
├── sourcecache
├── spack
├── spack-admin-cache
├── spack-config
└── spack-packages
```
```
[GDATA]/prerelease/apps/spack/1.1/
├── access-spack-packages
├── bootstrap
├── buildcache
├── cache
├── environments
├── logs
├── release
├── restricted
├── sourcecache
├── spack
├── spack-admin-cache
├── spack-admin-config
├── spack-config
└── spack-packages
```
```
[GDATA]/apps/spack-shared/1.1
├── access-spack-packages
├── spack
├── spack-config
└── spack-packages
```