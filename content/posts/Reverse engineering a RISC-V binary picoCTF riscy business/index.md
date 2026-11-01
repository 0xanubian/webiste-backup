---
title: "Reverse engineering a RISC-V binary picoCTF riscy business"
date: 2026-04-19
draft: false
toc: true
categories: ["Reverse Engineering"]
description:: "Reverse Engineering a RISC-V binary with ghidra, qemu and GDB. This is the writeup for the Riscy business challenge in picoCTF website"
keywords: ["reverse enginnering", "RISC-V", "ghidra", "qemu"]
---

Reverse Engineering a RISC-V binary with ghidra, qemu and GDB. This is the writeup for the "Riscy business" challenge in picoCTF website.
<!--more-->
In this challenge, we get one binary. So lets start with basic static analysis

```
file riscy
riscy: ELF 64-bit LSB executable, UCB RISC-V, RVC, double-float ABI, version 1 (SYSV), statically linked, stripped
```
So this is a 64-bit `RISC-V` ELF binary. As i am on a `x86` machine, I will use `QEMU` to execute the binary. Lets first install all the required packages to run and debug the binary.

```bash
sudo apt install qemu-user qemu-user-static qemu-system-misc gdb-multiarch
```

to run the binary execute:
```
$ qemu-riscv64 ./chall
You've gotten yourself into some riscy business...
Got yourself a flag for me?
> ABCDEFGHIJKLMNOP
That was a bit too riscy for me!
```

lets run with `-strace` option enabled
```
$ qemu-riscv64 -strace ./riscy        
2759 write(1,0x10248,81)You've gotten yourself into some riscy business...
Got yourself a flag for me?
>  = 81
2759 read(0,0xff9fed88,64)AAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAA
 = 64
2759 read(0,0xff9fedc8,0) = 0
2759 write(2,0x102a0,44)You need to take some more riscs than that.
 = 44
2759 exit(1)
```
I see it reads 64 bytes so we entered 64 'A's and I got different output but this isn't the success message. So lets analyze the binary in ghidra

## Dynamic analysis
If you want to debug the binary in gdb you can do the following steps

```bash
qemu-riscv64 -g 1234 ./chall
```
This will open a gdb server on port 1234

### attach GDB
```bash
gdb-multiarch ./chall
```

In another terminal window exec these commands
```bash
set architecture riscv:rv64
target remote :1234
```
Now set the breakpoints and debug the binary

## Static analysis

In ghidra we can see the entrypoint is at `0x00010112` and in the symbol tree we can see that there are 3 helper functions: `FUN_ram_00010078`, `FUN_ram_00010080`, `FUN_ram_000100d2`.

In the listing view we see some `ecall` instructions, they are the `RISC-V` equivalent to `syscall` instruction.

![listing-1.png](listing-1.png)

The first `ecall` is for `write()` syscall as it loads `0x40` in `a7` and that's the syscall number for `write()` in `RISC-V` architecture.

![listing-2.png](listing-2.png)

The second `ecall` is for `read()` syscall as it loads `0x3f` in a7 and that's the syscall number for `read()` in `RISC-V` architecture.

![listing-3.png](listing-3.png)

This checks if the last index of our input has `\n` (newline character) and exits the loop if its true.

![listing-4.png](listing-4.png)

This checks if the `input_length` is less than `0x7` and prints the `You need to take some more riscs than that.` string.

So far the binary performs following checks:
1. Input length should be greater than `0x7`.
2. The last character of the input should be newline character.

Now lets see the decompilation of the binary for further analysis

![decomp-1.png](decomp-1.png)

I analyzed the binary and renamed the variables for better readability.

1. The binary first call the function `FUN_ram_00010080` on the `input_buf`
2. And then loops over `input_buf` and calls `FUN_ram_000100d2` on the `stack_buf`

Lets analyze these two functions
### FUN_ram_00010080

![decomp-2.png](decomp-2.png)

This function first populate the `stack_buf` from values `0x00` to `0xff` and then does some arithmetic operations on the first 8 characters of the `input_buf` and the `stack_buf`.

### FUN_ram_000100d2

![decomp-3.png](decomp-3.png)

This function is again doing some arithmetic operation on the `stack_buf`

### Rest of the entrypoint

![decomp-4.png](decomp-4.png)

It seems like the binary is doing some kind of decryption and checking that the decrypted data is  equal to the data at `DAT_ram_00010210`

### An overview of my analysis

- Length of input should be greater than 8.
- Last char of input should be newline character.
- Then the binary populates the `stack_buf` and mangles first 8 bytes of `input_buf`.
- Then the binary iterates on the whole `input_buf` and XORs the bytes with return value of `FUN_ram_000100d2`.
- Then it makes sures that the final result is equal to the data at `DAT_ram_00010210`

## Finding the flag

I just replicated the binary's mangling logic in python and bruteforced each character until it was equal to the desired bytes at `DAT_ram_00010210`

My python script:
```python
final_bytes = [ 0xc5, 0x75, 0x95, 0xa5, 0x81, 0x80, 0xf3, 0x44, 0xf1, 0x99, 0x34, 0x81, 0x3a, 0x5f, 0x50, 0x93, 0x67, 0xee, 0x12, 0x0c, 0x15, 0x3a, 0xda, 0x1c, 0x6f, 0x50, 0x80, 0x49, 0x63, 0xf2, 0x36, 0xd3, 0x93, 0x64, 0x46, 0x63, 0x84, 0xb5, 0x3a, 0x5a, 0x9c, 0x3e, 0x40, 0xf5, 0x19, 0x20, 0x7f, 0x08, 0x00, 0x48, 0x0a, 0x03, 0x00 ]

stack_buf = [i for i in range(0x100)]
flag = "picoCTF{"
var1 = 0
var2 = 0

def initial_demangling(stack_buf, flag, mod) :
    idx = 0
    idx_stack = 0
    var = 0
    while True:
        idx_mod = idx % mod
        b = stack_buf[idx_stack]
        idx += 1
        idx_mod = var + ord(flag[idx_mod]) + b
        var = idx_mod & 0xff
        stack_buf[idx_stack] = stack_buf[idx_mod & 0xff]
        stack_buf[idx_mod & 0xff] = b
        idx_stack += 1
        if (idx == 0x100) :
            break

def final_demangling(stack_buf) :
    global var1, var2
    tmp = (var1 + 1) & 0xff
    var1 = tmp
    deref = stack_buf[tmp]
    tmp = (var2 + deref) & 0xff
    var2 = tmp
    deref2 = stack_buf[tmp]

    stack_buf[var1] = deref2
    stack_buf[tmp] = deref

    return stack_buf[(deref + deref2) & 0xff]

flag_len = len(final_bytes)

initial_demangling(stack_buf, flag, 8)

for iterator in range(flag_len) :
    ret = final_demangling(stack_buf)
    for j in range(256) :
        #ret = final_demangling(stack_buf)
        check = j ^ ret
        if (check == final_bytes[iterator]):
            flag += chr(j)
            print(flag)
            break

print(flag)
```

And executing the script prints out the flag: 
`picoCTF{4ny0n3_g0t_r1scv_h4rdw4r3?_LGUfwl8xyMUlpgvz}`