No, RIP here does NOT mean Rest in Peace!

The CPU has a special register called the program counter (PC). This is NOT the PC we know! It holds the address of the next instruction to run. On x86-64, it's called RIP (IP stands for instruction pointer, and the R means it's a 64-bit register).

From the moment you turn your computer on, the CPU just does these three things, forever:

1. Read the instruction at the address in RIP
2. Run it
3. Move RIP to the next instruction

That's also how every program gets run.

Different instructions have different sizes, so RIP jumps forward by however many bytes the instruction takes. Here is an example from `objdump`, which also shows the bytes of each instruction and the address where that instruction is stored:

```
    114e:	48 89 e5             	mov    rbp,rsp
    1151:	48 8d 05 ac 0e 00 00 	lea    rax,[rip+0xeac]        # 2004 <_IO_stdin_used+0x4>
```

Here you see the instruction `mov rbp,rsp` is at `0x114e` and is 3 bytes, so the next RIP is `0x114e + 3 = 0x1151`.

## Some instructions change RIP on purpose

The next instruction in line isn't always the next one to run. Check this out:

```
    115b:	e8 f0 fe ff ff       	call   1050 <puts@plt>
    1160:	b8 00 00 00 00       	mov    eax,0x0
```

The number right after `call` is the address it jumps to. So here, `call` sets RIP to `0x1050`, and the CPU jumps away to run `puts`. When `puts` finishes, its `ret` sets RIP back to `0x1160`, the instruction right after the `call`. That's how the program carries on after calling a function. Jumps work the same way. It's fine if you don't know what they are yet.

**NOTE:** These addresses come from `objdump`, before the program runs. When it actually runs, Linux places it somewhere else in memory, so the real addresses look weirder, like `0x555555555149`. The idea and the distances between instructions stay the same.

## Follow it!

Run `/challenge/run`. It will show you the `main` of a different program, which calls its own function, `greet`, and ask you where RIP goes next. Count the bytes, follow the `call`, and you've got the flag!
