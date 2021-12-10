# Getting Started
Before running any of the programs here or using this development environment there is some setup required first.  
We'll need a cross-compiler, the header file for the board, the libraries, and something to flash the programs onto the board.

[msp430-gcc](https://www.ti.com/tool/MSP430-GCC-OPENSOURCE) - cross-compiler, headers, libraries.  
[mspdebug](https://github.com/dlbeer/mspdebug) - flasher.

`msp430-gcc` gets downloaded as a directory called `ti`. Just make sure that in your home directory and the `Makefile` here will work.  

`mspdebug` looks to an environment variable for a filepath for the `tilib` library. That can be set by runnig the command `export MSPDEBUG_TILIB_PATH=$HOME/ti/msp430-gcc/bin/` before using it. But it's just easier to add it to your `.bash_profile` or `.zshrc` or whatever you use.

Something like this would work:
```
echo export MSPDEBUG_TILIB_PATH=$HOME/ti/msp430-gcc/bin/ >> $HOME/.zshrc
```
