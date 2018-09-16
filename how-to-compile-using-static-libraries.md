### Errors like
```less
/usr/lib/libstdc++.so.6: version `GLIBCXX_3.4.21' not found (required by ./redirect32)
```

### DINAMIC LINK (OS dependency)
```bash
root@localhost# g++ -o redirect64 main.o
root@localhost# file redirect64
```
```less
redirect64: ELF 64-bit LSB executable, x86-64, version 1 (SYSV), dynamically linked, interpreter /lib64/ld-linux-x86-64.so.2, for GNU/Linux 2.6.32,
```

### STATIC LINK (OS independent)
```bash
root@localhost# g++ -o redirect64 main.o -static
root@localhost# file redirect64
```
```less
redirect64: ELF 64-bit LSB executable, x86-64, version 1 (GNU/Linux), statically linked, for GNU/Linux 2.6.32,
```

