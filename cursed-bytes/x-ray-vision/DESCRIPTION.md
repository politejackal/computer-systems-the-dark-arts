Every file is just a bunch of switches. And by a bunch, I mean sometimes billions of them. So it's just a matter of how you see the bytes/bits.

Text files and binary files are the same thing: just a bunch of zeroes and ones. It's all about how we see the bytes. Take a program you compiled, for example. Before compiling, we saw it as just a bunch of ASCII characters, which you just learnt about! After compiling, we see its bytes mostly as instructions the CPU has to execute.

## Why isn't `cat` enough?

Well, if you just `cat` the compiled file, `cat` sends all its bytes to your terminal, and the terminal tries to show every byte as an ASCII character. So it messes everything up, and you will end up seeing trash. The executable instructions are not meant to be printed, because they are meant to be seen in a different way. So catting it will just try to print them, and everything will be messed up. Sometimes it can even mess up your terminal itself! If that happens, just type `reset` and press Enter.

Try doing it! Write a basic `.c` file, compile it, and try catting the output executable file:

```
hacker@dojo:~$ gcc hello.c -o hello
hacker@dojo:~$ cat hello
```

But of course, where there is a terminal, there is a way! Those are not my words, Zardus said it if I am not wrong. Anyway, that's a bit of a fun fact right there.

Back to business. There is a way to read the executable file as raw bytes, which it always was, just not seen like that. The command to read 'em is `xxd`. Just type `xxd` followed by the name of the file you want to read:

```
hacker@dojo:~$ xxd hello
00000000: 7f45 4c46 0201 0100 0000 0000 0000 0000  .ELF............
00000010: 0300 3e00 0100 0000 6010 0000 0000 0000  ..>.....`.......
00000020: 4000 0000 0000 0000 9836 0000 0000 0000  @........6......
...
```

An executable is long, so you can use `xxd hello | less` to scroll through it, or `xxd hello | head` to see only the start.

You can also get the same thing in hex, in a bit of a different format, using `hexdump -C filename`:

```
hacker@dojo:~$ hexdump -C hello
00000000  7f 45 4c 46 02 01 01 00  00 00 00 00 00 00 00 00  |.ELF............|
00000010  03 00 3e 00 01 00 00 00  60 10 00 00 00 00 00 00  |..>.....`.......|
00000020  40 00 00 00 00 00 00 00  98 36 00 00 00 00 00 00  |@........6......|
...
```

Don't forget the `-C`! Without it, `hexdump` shows the bytes in a weird, swapped order (`457f` instead of `7f45`), and we will learn why later.

Now let's talk about the format:

* The offset on the left, which is the byte's position in the file, in hex. Each line shows 16 bytes, so the offset goes up by 0x10 every line.
* The hex bytes in the middle. `xxd` groups them in pairs, while `hexdump -C` shows each byte on its own.
* The ASCII column on the right, with `.` for non-printable bytes.

So, to find the byte at offset 0x12, go to the line starting at 0x10 and count from there: 0x10 is `03`, 0x11 is `00`, and 0x12 is `3e`. And if you look at the ASCII column, `3e` is `>`!

**Now the challenge!**

Now the challenge!

Run /challenge/run. It has 2 parts.

Part 1: Hidden in plain sight

The program creates a file and tells you where it is. Somewhere inside it is the text SECRET:, followed by 4 hidden bytes. Those 4 bytes are non-printable, so if you try to cat the file, you will just see trash!

Use xxd on the file, find SECRET: in the ASCII column, and read the 4 bytes that come right after it in hex. Then type those 4 bytes into the program, like 0xa1 0xb2 0xc3 0xd4.

Part 2: At the offset

The program creates another file and asks you for the byte at a certain offset, for example 0x37. Use xxd again, find the line where that offset is, count to the right byte, and type it in hex, like 0x4f.

Solve both parts and the flag is yours!
