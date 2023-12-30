### Introduction
Most terminal applications support colors beyond the basic 16 colors. This header file provides macros for using 256 color values and 24-bit color values in terminal applications.

---

### EXTEND_ANSI_COLORS_256

#### Overview
The `EXTEND_ANSI_COLORS_256` section in the `ansi.h` file provides macros for using 256 color values in the terminal.

#### Macros
- `ANSI_256_FG(n):` Sets the foreground color using one of the 256 available colors. 
  - **Usage:** `ANSI_256_FG(color_code)`
  - `color_code` is an integer between 0 and 255 representing the color.
- `ANSI_256_BG(n):` Sets the background color using one of the 256 available colors. 
  - **Usage:** `ANSI_256_BG(color_code)`
  - `color_code` is an integer between 0 and 255 representing the color.

#### Example
```c
printf("%s", ANSI_256_FG(32)); // Sets the foreground color to color code 32
printf("%s", ANSI_256_BG(45)); // Sets the background color to color code 45
```

<img src="https://github.com/OscarJPrice/ANSI-util/blob/7f597f4b546c7d55ac7dc6903f33db68bb04b875/complex2_example.gif" alt="Spinning teal wheel" width=100 height=100 loop=infinite/>

---

### ANSI_COLORS_24bit

#### Overview
The `ANSI_COLORS_24bit` section provides macros for using 16 million colors (24-bit color) in the terminal.

#### Macros
- `ANSI_24bit_FG(r, g, b):` Sets the foreground color using 24-bit color values.
  - **Usage:** `ANSI_24bit_FG(red, green, blue)`
  - `red`, `green`, `blue` are integers between 0 and 255 representing the color components.
- `ANSI_24bit_BG(r, g, b):` Sets the background color using 24-bit color values.
  - **Usage:** `ANSI_24bit_BG(red, green, blue)`
  - `red`, `green`, `blue` are integers between 0 and 255 representing the color components.

#### Example
```c
printf("%s", ANSI_24bit_FG(255, 0, 0)); // Sets the foreground color to bright red
printf("%s", ANSI_24bit_BG(0, 255, 0)); // Sets the background color to bright green
```

---

### How to Enable
These macros are disabled by default, as they are not supported by all terminal applications. To enable these macros, before you `#include` the `ansi.h` file, `#define` the `EXTEND_ANSI_COLORS_256` or `EXTEND_ANSI_COLORS_24bit` macro. For example, to enable both the 256 color macros and the 24bit color macros, you can use the following code:
```c
#define EXTEND_ANSI_COLORS_256
#define EXTEND_ANSI_COLORS_24bit
#include "ansi.h"
```
This will enable the 256 color and the 24bit color macros. 

---

### Language Specific Notes
#### C
As C lacks the `std::string`, the `ANSI_24bit_FG` and `ANSI_24bit_BG` macros cannot use dynamic integers in the interst of not causing a memory leak. Instead, you must may integers literals. For example, the following code will not work:
```c   
...
int red = 255, green = 0, blue = 0;
printf("%s", ANSI_24bit_FG(red, green, blue)); // This will not work
...
```
Instead, you may use integer literals as follows:
```c   
...
printf("%s", ANSI_24bit_FG(255, 0, 0)); // This will work
...
```

#### C++
As C++ supports the `std::string`, the `ANSI_24bit_FG` and `ANSI_24bit_BG` macros can use dynamic integers. For example, the following code will work:
```c++
...
int red = 255, green = 0, blue = 0;
printf("%s", ANSI_24bit_FG(red, green, blue)); // This will work
```
As the C implementation is faster, you may `#define` the `FORCE_IN_PLACE` macro to force the implementation to be compile-time evaluated. For example, the following code will force the contents of the macro to be compile-time evaluated, and will not work:
```c++
#define FORCE_IN_PLACE
#define EXTEND_ANSI_COLORS_24bit
#include "ansi.h"
int main() {
    int red = 255, green = 0, blue = 0;
    printf("%s", ANSI_24bit_FG(red, green, blue)); // This will not work
}
```
