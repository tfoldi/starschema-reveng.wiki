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

## First crackme

Using PRELOAD shared module to modify program's behaviour. 

```
root@dd016ae619a4:/reveng# cc shared.c -fPIC -shared -o shared.so
root@dd016ae619a4:/reveng# export LD_PRELOAD=/reveng/shared.so
root@dd016ae619a4:/reveng# ./crackme01
Enter password:
lolo
Good job.
```

Hack it:

```
[0x004005cf]> oo+
File ./crackme01 reopened in read-write mode
[0x004005cf]> s 0x00400605
[0x00400605]> wa jmp 0x400618
Written 2 bytes (jmp 0x400618) = wx eb11
[0x00400605]> wc
[0x00400605]> pdf
            ;-- main:
/ (fcn) sym.main 90
|   sym.main ();
|           ; var int local_20h @ rbp-0x20
|           ; DATA XREF from 0x004004dd (entry0)
|           0x004005cf      55             push rbp
|           0x004005d0      4889e5         mov rbp, rsp
|           0x004005d3      4883ec20       sub rsp, 0x20
|           0x004005d7      bfc9064000     mov edi, str.Enter_password: ; "Enter password:" @ 0x4006c9
|           0x004005dc      e88ffeffff     call sym.imp.puts          ; int puts(const char *s);
|           0x004005e1      488d45e0       lea rax, [rbp - local_20h]
|           0x004005e5      4889c6         mov rsi, rax
|           0x004005e8      bfd9064000     mov edi, str._20s           ; "%20s" @ 0x4006d9
|           0x004005ed      b800000000     mov eax, 0
|           0x004005f2      e8b9feffff     call sym.imp.__isoc99_scanf; int scanf(const char *format);
|           0x004005f7      488d45e0       lea rax, [rbp - local_20h]
|           0x004005fb      4889c7         mov rdi, rax
|           0x004005fe      e8adffffff     call sym.check_password
|           0x00400603      85c0           test eax, eax
|       ,=< 0x00400605      eb11           jmp 0x400618
|       |   0x00400607      bfde064000     mov edi, str.Bad_password   ; "Bad password" @ 0x4006de
|       |   0x0040060c      e85ffeffff     call sym.imp.puts          ; int puts(const char *s);
|       |   0x00400611      b8ffffffff     mov eax, 0xffffffff         ; -1
|      ,==< 0x00400616      eb0f           jmp 0x400627
|      ||   ; JMP XREF from 0x00400605 (sym.main)
|      |`-> 0x00400618      bfeb064000     mov edi, str.Good_job.      ; "Good job." @ 0x4006eb
|      |    0x0040061d      e84efeffff     call sym.imp.puts          ; int puts(const char *s);
|      |    0x00400622      b800000000     mov eax, 0
|      |    ; JMP XREF from 0x00400616 (sym.main)
|      `--> 0x00400627      c9             leave
\           0x00400628      c3             ret
```

easy.

