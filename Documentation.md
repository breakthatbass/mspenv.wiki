This page contains the documentation for the libraries provided in this repository.  
All documentation was made with the [`cdox`](https://github.com/breakthatbass/cdox) documentation generator.

# uartio documentation
a handful of basic functions to read and write to UART for the msp430 MCU.  
 
#
```C
void uart_putc(unsigned char byte) 
```
quickly set up a UART connection on port 2 pins 5 and 6.
Send a single byte to the transmit buffer register.
- `byte` - byte to send to transmit buffer register.

<br>

```C
unsigned char uart_getc(void) 
```
attempt to read a byte stored in the recieve buffer register.
- **returns** when a byte is recieved .

<br>

```C
void uart_puts(char *s) 
```
print a string through UART
- `s` - print each `char` in `s` to an open UART console.

<br>

```C
char *uart_gets(char *buf, int limit) 
```
read an entire line/string into `buf`.
- `buf` - the buffer to read the bytes into.
- `limit` - the limit of bytes to read into `buf`.
- **returns** `buf` with the bytes stored in its memory space.

<br>

```C
void uart_putx(unsigned n) 
```
print a hex value
- `n` - an unsigned integer.

<br>

```C
void uart_printf(char *fmt, ...) 
```
printf but for the msp430 MCU to print to UART.
- `fmt` - the string to print.
- `...` - the list of variables to fill in.

<br>


# msp430 LCD device driver documentation
a simple API to make use of an LCD with an msp430
#
```C
void lcd_init(unsigned int blink_option) 
```
initialize LCD driver
- `blink_option` - set the cursor blinker on/off. `BLINK_ON` or `BLINK_OFF`.

<br>

```C
void lcd_clear(void) 
```
clear the LCD screen.

<br>

```C
void lcd_putc(unsigned char c) 
```
print a single byte/char to the LCD screen
- `c` - the char to print.

<br>

```C
void lcd_puts(char *s) 
```
print a string to an LCD and wrap text into the second line.
- `s` - the string to print.

<br>

```C
void lcd_puts_xy(int x, int y, char *s) 
```
print a string to the LCD in a specific location.
- `x` - horizonal placement of cursor (0-15).
- `y` - vertical placement of cursor (0-1).
- `s` - the string to write.

<br>

```C
void lcd_putc_xy(int x, int y, unsigned char c) 
```
print a char to the LCD in a specific location.
- `x` - horizonal placement of cursor (0-15).
- `y` - vertical placement of cursor (0-1).

<br>

```C
void lcd_goto(int x, int y) 
```
move the cursor to a specific location.
- `x` - horizonal placement of cursor (0-15).
- `y` - vertical placement of cursor (0-1).

<br>

```C
void lcd_printf(char *fmt, ...) 
```
printf for the LCD. Conversions: `%x`, `%c`, `%d`, `%s`.
- `fmt` - the string to print.
- `...` - the list of variables to fill in.

<br>
