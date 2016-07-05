This is a placeholder for the next Spack telcon.

## Participants
* Todd Gamblin (LLNL)

## News
1. Added `spack install --dirty`
  * Can now optionally run without cleaning the environment (so things like `LD_LIBRARY_PATH`, etc. will not be unset).
  * This is a stopgap for people who really need to get something built -- packages should still be required to build properly in the clean environment.

1. On Mac OS X, we now filter `*/macports/*` paths out of the `PATH`, as MacPorts `ld` causes issues like this one in OpenSSL, when used with `gcc`:
   ```
   /Users/gamblin2/src/spack/lib/spack/env/gcc/gcc -I.. -I../.. -I../modes -I../asn1 -I../evp -I../../include  -fPIC -fno-common -DOPENSSL_PIC -DZLIB -DOPENSSL_THREADS -D_REENTRANT -DDSO_DLFCN -DHAVE_DLFCN_H  -O3 -DL_ENDIAN -Wall -DOPENSSL_IA32_SSE2 -DOPENSSL_BN_ASM_MONT -DOPENSSL_BN_ASM_MONT5 -DOPENSSL_BN_ASM_GF2m -DSHA1_ASM -DSHA256_ASM -DSHA512_ASM -DMD5_ASM -DAES_ASM -DVPAES_ASM -DBSAES_ASM -DWHIRLPOOL_ASM -DGHASH_ASM -DECP_NISTZ256_ASM   -c -o aes_ige.o aes_ige.c
/var/folders/0s/q_y0zhfj6xdd5n7rn780zz6h001qr7/T//cc1Y8Zln.s:86:suffix or operands invalid for `movq'
/var/folders/0s/q_y0zhfj6xdd5n7rn780zz6h001qr7/T//cc1Y8Zln.s:88:suffix or operands invalid for `movq'
   ```