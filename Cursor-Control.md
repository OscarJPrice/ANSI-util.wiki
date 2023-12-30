## Cursor Control and Erase Commands in `ansi.h`


### Introduction to Using ANSI Escape Codes for Terminal Output

In many command-line applications, controlling the output on the terminal screen is crucial for creating an interactive and user-friendly interface. One of the ways to achieve this is by using ANSI escape codes, which allow for manipulating the cursor position, clearing the screen, changing text colors, and more, directly within the terminal. These codes are widely supported in various terminal emulators and can greatly enhance the functionality and aesthetics of command-line tools.

This header attempts to implement them efficiently, but they do invoke runtime code, the printf function. You may be better off doing in-place code instead.

---

#### Cursor Control Sequences
1. `CURSOR_UP(n):` Moves the cursor up `n` lines. 
   - Usage: `CURSOR_UP(5)` moves the cursor up 5 lines.

2. `CURSOR_DOWN(n):` Moves the cursor down `n` lines.
   - Usage: `CURSOR_DOWN(3)` moves the cursor down 3 lines.

3. `CURSOR_FORWARD(n):` Moves the cursor forward `n` columns.
   - Usage: `CURSOR_FORWARD(4)` moves the cursor 4 columns to the right.

4. `CURSOR_BACK(n):` Moves the cursor back `n` columns.
   - Usage: `CURSOR_BACK(2)` moves the cursor 2 columns to the left.

5. `CURSOR_NEXT_LINE(n):` Moves the cursor to the beginning of the line `n` lines down.
   - Usage: `CURSOR_NEXT_LINE(2)` moves the cursor to the start of the line two lines down.

6. `CURSOR_PREVIOUS_LINE(n):` Moves the cursor to the beginning of the line `n` lines up.
   - Usage: `CURSOR_PREVIOUS_LINE(1)` moves the cursor to the start of the previous line.

7. `CURSOR_HORIZONTAL_ABSOLUTE(n):` Moves the cursor to column `n`.
   - Usage: `CURSOR_HORIZONTAL_ABSOLUTE(10)` moves the cursor to the 10th column.

8. `CURSOR_TO(n, m):` Moves the cursor to row `n`, column `m`.
   - Usage: `CURSOR_TO(5, 6)` moves the cursor to row 5, column 6.

9. `CURSOR_TO_ALT(n, m):` Alternative command to move the cursor to row `n`, column `m`.
   - Usage: `CURSOR_TO_ALT(3, 4)` similarly moves the cursor to row 3, column 4. This may act differently in certain terminal modes

#### Erase and Scroll Commands
1. `ERASE_DISPLAY(n):` Erases part of the display.
   - Usage: `ERASE_DISPLAY(ERASE_TO_END)` clears the screen from the cursor to the end.

2. `ERASE_LINE(n):` Erases part of the current line.
   - Usage: `ERASE_LINE(ERASE_TO_BEGINNING)` clears the line from the cursor to the start.

3. `SCROLL_UP(n):` Scrolls up `n` lines.
   - Usage: `SCROLL_UP(2)` scrolls the content up by 2 lines.

4. `SCROLL_DOWN(n):` Scrolls down `n` lines.
   - Usage: `SCROLL_DOWN(3)` scrolls the content down by 3 lines.

#### Different Erase Operation Codes
- `MODE_TO_END:` Erases from the current cursor position to the end of the current line.
- `MODE_TO_BEGINNING:` Erases from the current cursor position to the start of the line.
- `MODE_ALL:` Erases the entire current line.

#### Non-Standard ANSI Commands for Cursor Saving and Restoring
- `CURSOR_SAVE():` Saves the current cursor position. Note: This is a non-standard command.
- `CURSOR_RESTORE():` Restores the cursor to the last saved position. Note: This is a non-standard command.

---

### Example Code

```c
#include <stdio.h>
#include "ansi.h"  // Include the header file with cursor control definitions

int main() {
    // Clearing the screen using an ANSI macro
    ERASE_DISPLAY(MODE_ALL);

    // Moving the cursor to an arbitrary position
    CURSOR_TO(5, 10);

    // Printing a non-ANSI message at the current cursor position
    printf("Hello at 5;10!");

    // Moving the cursor forward by 5 columns using an ANSI macro
    CURSOR_FORWARD(5);

    // Printing another non-ANSI message
    printf(" - Forward by 5");

    // Moving the cursor to the next line
    CURSOR_NEXT_LINE(1);

    // Erasing the line from the cursor to the end using an ANSI macro
    ERASE_LINE(MODE_TO_END);

    // Moving the cursor back to the original line
    CURSOR_PREVIOUS_LINE(1);

    // Printing a final non-ANSI message
    printf("This line is partially erased.");

    // Moving to a new line after execution
    printf("\n");

    return 0;
}
```

### Explanation
1. `Screen Clearing:` The entire screen is cleared at the beginning using `ERASE_DISPLAY`.
2. `Cursor Movement:` The cursor is moved to row 5, column 10 using `CURSOR_TO`.
3. `Text Output:` A non-ANSI message "Hello at 5;10!" is printed.
4. `Further Cursor Movement:` The cursor is moved forward by 5 columns using `CURSOR_FORWARD`.
5. `More Text Output:` Another non-ANSI message is printed.
6. `Next Line and Erasing:` The cursor is moved to the next line using `CURSOR_NEXT_LINE`, and the line is partially erased using `ERASE_LINE`.
7. `Moving Back and Final Message:` The cursor is moved back to the original line using `CURSOR_PREVIOUS_LINE`, and a final non-ANSI message is printed.
8. `Final Positioning:` The program moves to a new line after execution.

---

### Caveats
- These macros use `printf` from the standard library `stdio.h` or `iostream`, so ensure this library is included in your project.
- Non-standard commands may not work in all terminal types.
