With https://github.com/spack/spack/pull/40013 it should be possible to build new gcc with old glibc.

Here are my current notes:

First install the glibc headers + linux-headers in $work/glibc-install/include.

For this, you have to configure `glibc` separately, because it's an autotools package. *TODO: I have to figure out if configure affects the installed headers in some way*.

The easier way to install glibc headers is as follows:

```shell
$ CXX=/nonsense ../glibc-src/configure \
    --prefix=$work/glibc/install
$ make install-headers cross-compiling=yes
```

The `cross-compiling=yes` is necessary for older glibc that ships sunrpc; without it it attempts to compile/link smth, which fails.

This won't install a few headers (gnu/stubs.h, todo: others), you need to simply `touch` those, as they are not relevant for building `libgcc.a` and `xgcc`.


Then configure GCC

```shell
LDFLAGS_FOR_TARGET="-L$work/glibc-install/lib -Wl,-rpath,$work/glibc-install/lib,-dynamic-linker,$work/glibc-install/lib/ld-linux-x86-64.so.2" ../gcc-src/configure \
    --prefix=$work/gcc-install \
    --disable-bootstrap \
    --enable-languages=c,c++ \
    --disable-multilib \
    --with-native-system-header-dir=$work/glibc-install/include \
    --with-gmp=... # and maybe some other flags for deps
```

First build `libgcc.a` *only*. Since we haven't configured gcc with --disable-shared, we need
to override `enable_shared=no`, otherwise libgcc_s.so builds too:

```shell
make all-target-libgcc TFLAGS="-B$work/glibc-install/lib" enable_shared=no -j16
```

Use patched glibc that doesn't need `libgcc_eh.a`, and configure it using just-built `xgcc`:

Some configure tests need to be disabled because they require executables to be created or run (but `xgcc` cannot yet)

`CFLAGS` need to be set too, depending on the `glibc` version (this info is in Spack).

Set `CXX` to garbage since we don't have a g++ compiler, and if glibc detects a system g++, it will start building tests (which fails to link)

```shell
$ CC="$work/gcc-obj/gcc/xgcc -B $work/gcc-obj/gcc/" CXX=/no/no/no ../glibc-src/configure \
    --with-headers=$work/kernel-headers/include \
    --prefix=$work/glibc-install \
    --enable-kernel=6.2.0 \
    libc_cv_forced_unwind=yes \
    libc_cv_c_cleanup=yes \
    ac_cv_sizeof_long_double=8 \
    CFLAGS="-O2 -g -fno-stack-protector -U_FORTIFY_SOURCE -fcommon -fgnu89-inline -DAT_BASE_PLATFORM=24 -DAT_RANDOM=25" LDFLAGS="-no-pie"

$ make
$ make install
```

Then after install of glibc, continue with install of gcc

```shell
$ make TFLAGS="-B$work/glibc-install/lib"
$ make install
```

Caveat 1: When using just-built GCC, you still need `-L`, `-Wl,-rpath`, `-Wl,-dynamic-linker`, `-B`, `-isystem <glibc>/include`, `-isystem <linux-headers>/include`  flags -- we should probably fix this in `specs`

Caveat 2: Old glibc `ldd` gets the `lib` dir wrong (on ubuntu at least): it has `lib64/ld.so`, but it lives in in `lib/`.