Directions and information for setting up different programs and peripherals.

# Development Environment
To do anything in this repo there is some setup. We'll need a cross-compiler, header file libs, and something to flash the firmware onto the board.

- Compiler, toolchain, headers: [msp430-gcc](https://www.ti.com/tool/MSP430-GCC-OPENSOURCE)
- Flasher: [mspdebug](https://github.com/dlbeer/mspdebug)
- `mspdebug` looks to an environment variable for a filepath for the `tilib` library. That can be set by runnig the command `export MSPDEBUG_TILIB_PATH=$HOME/ti/msp430-gcc/bin/` before using it. But it's just easier to add it to your `.bash_profile` or `.zshrc` or whatever you use.

Something like this would work:
```
echo export MSPDEBUG_TILIB_PATH=$HOME/ti/msp430-gcc/bin/ >> $HOME/.zshrc
```

The `msp430-gcc` toolchain comes downloaded as a directory called `ti`. The `ti` directory needs to be in the `$HOME` directory for the Makefile to work. You can always change the Makefile if you want it in a different location.

### **msp430-gcc Usage**

**Compilation**:

Compile all `.c` files (must be in the `src` directory):
```
make
```
Running `make` will compile all `.c` files into an equivalent `.elf` file and place them all in a directory named `elves`...🧝.

**Flashing**:
```
make install a=<prog_name>
```
If you want to upload a program called `blink.elf`, you would use `make install a=blink`. It will look in the `elves` directory for it.

**Compiler info**:
```
make help
```