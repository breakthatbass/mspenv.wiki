This page contains the documentation for the libraries provided in this repository.  
All documentation was made with the [`cdox`](https://github.com/breakthatbass/cdox) documentation generator.

# uartio documentation
a handful of basic functions to read and write to UART for the msp430 MCU.  
[Source](https://github.com/breakthatbass/msp430-env/blob/main/lib/uartio.c)
 
#
```C
void uartprintf(char *format, ...) 
```
`printf` but for the msp430 MCU to print to UART. Requires `uart_init()`.

<br>

```C
void uartputs(char *s) 
```
print a string through UART
- `s` - print each `char` in `s` to an open UART console.

<br>

```C
void uartputc(unsigned char byte) 
```
Send a single byte to the transmit buffer register.
- `byte` - byte to send to transmit buffer register.

<br>

```C
int uartgetc(void) 
```
attempt to read a byte stored in the receive buffer register.
- **returns** byte if found, else return `-1`.

<br>

```C
char *uartgets(char *buf, int limit) 
```
read an entire line/string into `buf`.
- `buf` - the buffer to read the bytes into.
- `limit` - the limit of bytes to read into `buf`.
- **returns** `buf` with the bytes stored in its memory space.

<br>

# LCD Driver Documentation
Interact with a 2x16 grid LCD screen

<br>

```C
void lcd_init(void) 
```
initialize LCD driver

<br>

```C
void lcdprint(char *s, int x, int y) 
```
print a string to the LCD
- `char *s` - the string to write.
- `int x` - horizontal placement of cursor (0-15).
- `int y` - vertical placement of cursor (0-1).

<br>

```C
void lcd_clear(void) 
```
convert and int to a string and print it to the LCD.
- `int val` - the number to print.
- `int x` - horizontal placement of cursor (0-15).
- `int y` - vertical placement of cursor (0-1).
clear the LCD screen.
