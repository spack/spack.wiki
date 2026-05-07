Wednesday May 6th 5:30pm PT (UTC -7:00)

This is AEST 10:30am-11:30am (UTC +10:00) on Thursday May 7th, intended to be convenient for folks in that timezone

Invite Link: https://zoom-lfx.platform.linuxfoundation.org/meeting/94850368992?password=78c0653f-6501-4a71-9867-318f4bcdb728

## Attendees

* Peter Scheibel (host)
* Harshula Jayasuriya
* Afzal Patel
* Aidan Heerdegen
* Paul Leopardi

## Agenda

(No pre-planned topics, feel free to request one)
* Why can't I force the rebuilding of specs that are from upstream even when I do --fresh?
```
$ spack concretize -f --fresh
==> Concretized 1 spec:
 -   223iomy  access-om2@latest~deterministic build_system=bundle platform=linux os=rocky8 target=x86_64_v4 
[^]  ejgeocv      ^cice5@2026.01.000~deterministic~ipo blckx=none blcky=none build_system=cmake build_type=Release commit=cf5df9d4d26265dc5c79e558e5a67834b51fd38d generator=make io_type=PIO model=access-om2 mxblcks=none nxglob=none nyglob=none platform=linux os=rocky8 target=x86_64_v4 %c,fortran=oneapi@2025.2.0
[^]  btfddet          ^cmake@3.31.11~doc+ncurses+ownlibs~qtgui build_system=generic build_type=Release platform=linux os=rocky8 target=x86_64_v4 %c,cxx=oneapi@2025.2.0
[^]  cdtakq6              ^curl@8.18.0~gssapi~ldap~libidn2~librtmp~libssh~libssh2+nghttp2 build_system=autotools libs:=shared,static tls:=mbedtls platform=linux os=rocky8 target=x86_64_v4 %c,cxx=oneapi@2025.2.0
[^]  zkqh4yl                  ^mbedtls@3.6.2+pic build_system=makefile build_type=Release libs:=static platform=linux os=rocky8 target=x86_64_v4 %c=oneapi@2025.2.0
[^]  7fkdnwk                  ^nghttp2@1.67.1 build_system=autotools platform=linux os=rocky8 target=x86_64_v4 %c,cxx=oneapi@2025.2.0
[^]  j3vn6c7              ^ncurses@6.6~symlinks+termlib abi=none build_system=autotools patches:=7a351bc platform=linux os=rocky8 target=x86_64_v4 %c,cxx=oneapi@2025.2.0
[^]  t7xmpuf              ^zlib-ng@2.3.3+compat+new_strategies+opt+pic+shared build_system=autotools platform=linux os=rocky8 target=x86_64_v4 %c,cxx=oneapi@2025.2.0
[^]  vzuctxx          ^compiler-wrapper@1.0 build_system=generic platform=linux os=rocky8 target=x86_64_v4 
[^]  ebbe654          ^datetime-fortran@1.7.0 build_system=autotools patches:=80b9577 platform=linux os=rocky8 target=x86_64_v4 %fortran=oneapi@2025.2.0
[e]  vuczjrb          ^glibc@2.28 build_system=autotools platform=linux os=rocky8 target=x86_64 
[^]  mhrz5ct          ^gmake@4.4.1~guile build_system=generic platform=linux os=rocky8 target=x86_64_v4 %c=oneapi@2025.2.0
[e]  pgdmdhl          ^intel-oneapi-compilers@2025.2.0~amd+envmods~nvidia build_system=generic platform=linux os=rocky8 target=x86_64 
[^]  kor6rmo          ^intel-oneapi-runtime@2025.2.0 build_system=generic platform=linux os=rocky8 target=x86_64_v4 
[^]  tulvdhk              ^gcc-runtime@15.1.0 build_system=generic platform=linux os=rocky8 target=x86_64_v4 
[e]  a3hfqfe                  ^gcc@15.1.0+binutils+bootstrap~graphite+libsanitizer~mold~nvptx~piclibs~profiled~strip build_system=autotools build_type=RelWithDebInfo languages:='c,c++,fortran' platform=linux os=rocky8 target=x86_64 
[^]  hxqbru4          ^netcdf-c@4.9.2+blosc~byterange~dap~fsync~hdf4~jna~logging+mpi~nczarr_zip+optimize~parallel-netcdf+pic+shared+szip+zstd build_system=autotools patches:=0161eb8 platform=linux os=rocky8 target=x86_64_v4 %c=oneapi@2025.2.0
[^]  ulszu3b              ^bzip2@1.0.8~debug~pic+shared build_system=generic platform=linux os=rocky8 target=x86_64_v4 %c=oneapi@2025.2.0
[^]  wnthxtq                  ^diffutils@3.12 build_system=autotools platform=linux os=rocky8 target=x86_64_v4 %c=oneapi@2025.2.0
[^]  4nd2cnc                      ^libiconv@1.18 build_system=autotools libs:=shared,static platform=linux os=rocky8 target=x86_64_v4 %c=oneapi@2025.2.0
[^]  i5buobt              ^c-blosc@1.21.6+avx2~ipo build_system=cmake build_type=Release generator=make platform=linux os=rocky8 target=x86_64_v4 %c,cxx=oneapi@2025.2.0
[^]  ampimpl                  ^lz4@1.10.0+pic build_system=makefile libs:=shared,static platform=linux os=rocky8 target=x86_64_v4 %c,cxx=oneapi@2025.2.0
[^]  rwfvnc2                  ^snappy@1.2.1~ipo+pic+shared build_system=cmake build_type=Release generator=make platform=linux os=rocky8 target=x86_64_v4 %c,cxx=oneapi@2025.2.0
[^]  gcv6d6u              ^hdf5@1.14.6~cxx~fortran+hl~ipo~java~map+mpi+shared~subfiling~szip~threadsafe+tools api=default build_system=cmake build_type=Release generator=make platform=linux os=rocky8 target=x86_64_v4 %c=oneapi@2025.2.0
[^]  oeqk76q              ^libaec@1.1.4~ipo+shared build_system=cmake build_type=Release generator=make platform=linux os=rocky8 target=x86_64_v4 %c,cxx=oneapi@2025.2.0
[^]  clobgh7              ^zstd@1.5.7~programs build_system=makefile libs:=shared,static platform=linux os=rocky8 target=x86_64_v4 %c,cxx=oneapi@2025.2.0
[^]  hoa4hu3          ^netcdf-fortran@4.6.1~doc+pic+shared build_system=autotools platform=linux os=rocky8 target=x86_64_v4 %c,fortran=oneapi@2025.2.0
[^]  umkbobq          ^oasis3-mct@git.2025.03.001=2025.03.001~deterministic~optimisation_report build_system=makefile commit=48a76126fc00932e50af19617f3dba7a154717c6 platform=linux os=rocky8 target=x86_64_v4 %c,fortran=oneapi@2025.2.0
[e]  5ftzft4          ^openmpi@5.0.8+atomics~cuda~debug+fortran~gpfs~internal-hwloc~internal-libevent~internal-pmix~ipv6~java~lustre~memchecker~openshmem~rocm+romio+rsh~static~two_level_namespace+vt+wrapper-rpath build_system=autotools fabrics:=none romio-filesystem:=none schedulers:=none platform=linux os=rocky8 target=x86_64 
[^]  k4bawnh          ^parallelio@2.6.8+fortran~ipo~logging+mpi~ncint~pnetcdf~shared~timing build_system=cmake build_type=Release generator=make platform=linux os=rocky8 target=x86_64_v4 %c,cxx,fortran=oneapi@2025.2.0
[^]  ufu526k      ^libaccessom2@git.2026.02.000=access-om2~deterministic~ipo~optimisation_report build_system=cmake build_type=Release commit=6fbf94ce77f69a1d37af536cc45aeedee47556a5 generator=make platform=linux os=rocky8 target=x86_64_v4 %fortran=oneapi@2025.2.0
[^]  54ja4qe          ^json-fortran@8.3.0~ipo build_system=cmake build_type=Release generator=make platform=linux os=rocky8 target=x86_64_v4 %fortran=oneapi@2025.2.0
[^]  go6dotd          ^pkgconf@2.5.1 build_system=autotools platform=linux os=rocky8 target=x86_64_v4 %c=oneapi@2025.2.0
 -   zytlqz2      ^mom5@git.2026.02.000=access-om2~deterministic~ipo build_system=cmake build_type=RelWithDebInfo commit=995fe497e1b91342f465cbed66eaa1336f183ec0 generator=make platform=linux os=rocky8 target=x86_64_v4 %c,fortran=oneapi@2025.2.0
[^]  p7whrmb          ^access-fms@git.mom5-2025.08.000=mom5 cppflags='-DMAXFIELDMETHODS_=600' ~gfs_phys+internal_file_nml~ipo~large_file~pic~shared build_system=cmake build_type=Release commit=bf5f05bbf817b0168773fb2737e9d707c989fb43 generator=make platform=linux os=rocky8 target=x86_64_v4 %c,cxx,fortran=oneapi@2025.2.0
 -   mxtfjuw          ^access-generic-tracers@2026.02.001~ipo~shared+use_access_fms build_system=cmake build_type=Release commit=6c471278026a97f3f19c54a56f680d170fefeb92 generator=make platform=linux os=rocky8 target=x86_64_v4 %fortran=oneapi@2025.2.0
[^]  vs7ld3h              ^access-mocsy@2025.07.002~ipo~shared build_system=cmake build_type=RelWithDebInfo commit=bfbf7f87244bb42db53cd304ddfead567e990312 generator=make precision=2 platform=linux os=rocky8 target=x86_64_v4 %c,fortran=oneapi@2025.2.0

==> Updating view at /g/data/tm70/hj1810/spack/1.1/ACCESS-OM2/.spack-env/view
```

* Harshula: is there a single command to disable all upstreams?
  * Peter: not that I know of

```
$ spack config add upstreams::{}
==> Error: list index out of range
```
  * `spack upstream disable` command: should write `upstreams:: {}` to the highest scope (e.g. the env)
    * should now delete upstreams from lower scopes
    * Peter: or maybe figure out why that cannot be written with `spack config add`, or `spack config change`
    * Harshula: would also want a `upstream reenable` command
  * Afzal: external detection for ROCm package
    * Q: how to do this for header-only packages
    * Peter: I don't think we have a way to do that now
  * Aidan - comment: `icon` climate simulation installs well with Spack (https://packages.spack.io/package.html?name=icon)
  * Paul: architecture question
    * installed linux on Mac
    * Peter: Spack should support this (although we wouldn't have build caches for it)
  * Harshula: questions from https://github.com/spack/spack/wiki/Telcon:-2026-04-08-AEST
    * exclude_implicits and hide_implicits question
    * also, should we fork spack-packages?
      * had problem using release spack-packages with 1.1.1
      * spack-packages release was tested w/ spack from develop tree
      * Peter: later instances of `spack-packages` may require later instances of spack-core
      * https://github.com/spack/spack-packages/blob/develop/.ci/env shows the spack core commit that spack-packages tests with (something later than 1.1.1)
      * Harshula: strategy for maintaining spack-packages
        * Users can copy upstream SPR into local fork of spack-packages
        * If they do this, they can get the benefit of updated recipes, but don't need to move their core spack commit forward (so long as the copied recipes do not actually require later core spack)

  * Harshula: can all QA be done on most-recent spack release (which shows what fails as spack packages advances beyond that core version)
    * Or maybe a single env with the most-important depends
    * or if individual package.py files said what spack core version they