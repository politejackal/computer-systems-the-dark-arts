When you run `gcc hello.c -o hello` or `make hello`, under the hood, 4 separate programs run one after another, secretly. Or not really a secret lol.

The pipeline is as follows:

```
hello.c → [preprocessor] → hello.i → [compiler] → hello.s → [assembler] → hello.o → [linker] → hello
```

* **Step 1: Preprocessing.** The preprocessor (`cpp`) takes `hello.c` and gives `hello.i`. The output is the same code, just with the `#include` files pasted in your code!
* **Step 2: Compilation.** The compiler (`cc1`) takes `hello.i` and gives `hello.s`. This converts the code into assembly code, yes, the assembly! It contains assembly instructions, and it's still text you can read.
* **Step 3: Assembly.** The assembler (`as`) takes `hello.s` and gives `hello.o`. This gives us machine code, inside a file called an object file. This is no longer text, it's bytes meant for the CPU!
* **Step 4: Linking.** The linker (`ld`) takes `hello.o` plus some libraries and gives `hello`. This gives the final executable you run, after linking certain libraries. Don't worry about the libraries for now.

## See it happen

`-save-temps` is an argument that makes `gcc` keep every intermediate file, instead of deleting it, as they are not usually needed later on:

```
hacker@dojo:~$ gcc -save-temps hello.c -o hello
hacker@dojo:~$ ls
hello  hello.c  hello.i  hello.o  hello.s
```

We can then use the smart `file` command to see what each file actually is:

```
hacker@dojo:~$ file hello.c hello.i hello.s hello.o hello
hello.c: C source, ASCII text
hello.i: C source, ASCII text
hello.s: assembler source, ASCII text
hello.o: ELF 64-bit LSB relocatable, x86-64, version 1 (SYSV), not stripped
hello:   ELF 64-bit LSB pie executable, x86-64, version 1 (SYSV), dynamically linked, ...
```

Two things worth noticing:

* The files stop being readable text after step 2. `hello.c`, `hello.i` and `hello.s` are readable text, but `hello.o` and `hello` are binary.
* `hello.i` is huge. Our `hello.c` has 7 lines, but `hello.i` has about 820 lines, because `#include <stdio.h>` pasted in a whole file. This is what we will discuss in the next challenge!

**Now the challenge:** When you run `/challenge/run`, you will be given a C file, `secret.c`. Do your thing, and give all the stages the file undergoes, like this:

```
hacker@dojo:~$ /challenge/run secret.i secret.s secret.o secret
```
