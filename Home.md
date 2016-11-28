# Reverse Engineering - Day 1

## Infrastructure

Starting docker image `tfoldi/starschema-reveng`

     docker run -ti tfoldi/starschema-reveng bash

Going back after someone stops it:

     docker start <container>
     docker attach <container>

All stuff in `/reveng/`

## Getting Ready

Execute the program and check its sources:

    ./hello1
    cat hello1.c

Check `hello1` with radare2 first. Binary information:

    rabin2 -I hello1
    ldd hello1

Exports:

    nm hello1

Strings section:

    rabin2 -z ./hello1

We found edesanyad. Let's go and see what it does. 

    r2 ./hello1
    aaa
    pdf
    afvn local_4h argc

Let's debug it.

```
[0x0040070f]> ood 
[0x0040070f]> db 0x0040070f
[0x0040070f]> dc 
[0x0040070f]> dr rsp
0x7ffc4d2edc10
[0x0040070f]> dr rbp
0x7ffc4d2edc20
[0x0040070f]> pfi @ rbp - 0x4
0x7ffc4d2edc1c = 1
[0x0040070f]> pfp @ rbp - 0x10
0x7ffc4d2edc10 = (qword)0x00007ffc4d2edd08
[0x0040070f]> pfS @ 0x00007ffc4d2edd08
0x7ffc4d2edd08 = 0x7ffc4d2edd08 -> 0x4d2ef956 /reveng/hello1
```
