There are 4 main parts in the computer that work together:

* **CPU (processor):** This is the brain. It runs the instructions you saw in `hello.s` and `objdump`.
* **Main memory (RAM):** This is where a program and its data are kept WHILE IT RUNS. It's fast, but everything in it is lost when the device shuts down or the power goes off :(
* **I/O devices:** How the computer talks with the outside world, like the monitor, the keyboard, the mouse, and the disk, where the data of your device is stored, like your files and all. They are not stored in the CPU!
* **Buses:** The roads that carry bytes between the CPU, the memory, and the devices.

## Words

Buses don't move one byte at a time. They move fixed-size chunks, called words. On x86-64, a word is 8 bytes (64 bits). That's what the 64 in x86-64 means, and it's also why addresses are 8 bytes long, as mentioned in Flip the Switch.

Careful though! In assembly, Intel uses the name "word" for just 2 bytes, and calls 8 bytes a "quad word" (`qword`). Same word, different meaning, sounds familiar? You will see this later!

## Disk vs. memory

`hello` sits on the disk as a file. To run, it has to be copied into memory first, because the CPU can only run instructions from memory, not the disk. We will see the full journey of running a program soon, but for now, you know the core concept!

## Challenge time!

In this module, you will find mostly boring quizzes, but bear with me, it gets interesting in the next volume!

Go run `/challenge/run`.
