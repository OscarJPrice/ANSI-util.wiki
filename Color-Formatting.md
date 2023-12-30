### Color Formatting in `ansi.h`

#### Introduction

This page focuses on the use of color formatting in terminal applications using the `ansi.h` header file. The `ansi.h` provides a convenient way to implement color formatting in your text output. This guide will cover the basics of using predefined color macros for standard ANSI colors, excluding the more complex 255 color and 24-bit color modes.

#### Standard Color Macros

`ansi.h` includes macros for the standard set of 16 ANSI colors, divided into foreground and background color settings. These colors include black, red, green, yellow, blue, magenta, cyan, and white, with both regular and bright variations.

Here's a quick reference to the standard color macros:

- Foreground Colors:
  - `BLACK_FG`
  - `RED_FG`
  - `GREEN_FG`
  - `YELLOW_FG`
  - `BLUE_FG`
  - `MAGENTA_FG`
  - `CYAN_FG`
  - `WHITE_FG`
  - `GREY_FG`
  - `BRIGHT_RED_FG`
  - ... (and so on for each color)

- Background Colors:
  - `BLACK_BG`
  - `RED_BG`
  - `GREEN_BG`
  - ... (and similarly for other colors)

#### Using Color Macros

To apply these color macros, simply include the `ansi.h` header in your C/C++ program and use the macros in your `printf` or other output statements. For example:

```c
#include "ansi.h"

printf(RED_FG "This text is red." ANSI_NORMAL);
printf(BLUE_BG YELLOW_FG "Yellow text on a blue background." ANSI_NORMAL);
```

The `ANSI_NORMAL` macro is used to reset the text formatting to the terminal's default settings.

#### Combining Colors with Text Styles

You can combine these color macros with text style macros (if defined in `ansi.h`) to further enhance your terminal output. For example, combining a color change with a bold style:

```c
printf(RED_FG BOLD "Bold red text" ANSI_NORMAL);
```

#### Notes and Best Practices

- Remember to reset the formatting to normal after applying any styles or colors to avoid unintended formatting in subsequent text output.
- The appearance of these colors might slightly vary depending on the terminal emulator and its settings.
- These macros are designed for simplicity and ease of use. For more complex color requirements, such as 255 color mode or 24-bit color, you will need to use a more involved approach, covered [[here|Extended ANSI Color Modes]].

#### Conclusion

Using `ansi.h` for color formatting in terminal applications allows for more readable and visually appealing text output. By understanding and utilizing the provided color macros, you can easily enhance the user interface of your console applications.