# Overview of ANSI Circle Animation Program

This C++ program creates an animated circle in the terminal using ANSI escape codes for coloring and cursor control. It's designed to run indefinitely, displaying a rotating circle with a color-changing effect.

```cpp
#define FORCE_IN_PLACE
#define EXTEND_ANSI_COLORS_256
#include "ansi.h"
#include <cmath>
#include <thread>
#include <chrono>
#include <iostream>

// Define constants for circle properties and mathematical constants
#define CIRCLE_RADIUS 5 // Radius of the circle
#define VERT_SCALE .56 // Vertical scaling factor for the circle
#define PIx2 (2*3.1415) // Two times Pi for full circle in radians
#define rotation_step(a) (int)(((a)/PIx2)*11) // Macro to calculate rotation steps, should produce values from 0 to 9

int main() {
    ERASE_DISPLAY(MODE_ALL);

    // Array of characters to be used in the animation
    const char *levels[] = {
        " ",  
        FAINT COLOR_256_FG(115) ".", //115 is some shade of green
        FAINT COLOR_256_FG(115) ".", 
        COLOR_256_FG(115) ":", 
        COLOR_256_FG(115) "-", 
        BOLD COLOR_256_FG(115) "=", 
        BOLD COLOR_256_FG(115) "#", 
        BOLD COLOR_256_FG(115) "%", 
        BOLD COLOR_256_FG(115) "@",
        COLOR_256_BG(115) " ",
        BRIGHT_WHITE_BG " "
    };

    // Infinite loop to create an animation
    while(true)
        // Outer loop for one rotation cycle
        for (double k = 0; k < PIx2; k+=PIx2/32) {
            // Inner loop for drawing the circle
            for (double a = k; a < k+PIx2; a+=PIx2/32){
                // Move the cursor to the position calculated for the circle's outline
                CURSOR_TO(round(CIRCLE_RADIUS+2 +CIRCLE_RADIUS*VERT_SCALE*cos(a)), round(CIRCLE_RADIUS+2+CIRCLE_RADIUS*sin(a)));

                // Output different characters with different styles based on the rotation step
                std::cout << levels[rotation_step(a-k)] << ANSI_NORMAL;
            }
            // Flush the output to ensure it's displayed
            std::flush(std::cout);
            // Pause for a short duration to control the speed of the animation
            std::this_thread::sleep_for(std::chrono::milliseconds(25));
        }
    return 0;
}
```

<img src="https://github.com/OscarJPrice/ANSI-util/blob/4a351e91b53286ab45fb1f782c25d59d69d58efa/complex2_example.gif" alt="Spinning teal wheel" width=100 height=100 loop=infinite/>


## Key Components

1. **Preprocessor Directives and Includes**:
   - `#define FORCE_IN_PLACE` and `#define EXTEND_ANSI_COLORS_256`: As specified on the [[Extended ANSI Color Modes]] page, these force the 256 color macro to be evaluated at compile time so that it can be treated like a string literal.
   - `#include "ansi.h"`: Includes the header file containing ANSI escape code definitions and macros.
   - Standard library headers `<cmath>`, `<thread>`, `<chrono>`, and `<iostream>` are included for mathematical functions, threading, time handling, and standard I/O operations, respectively.

2. **Constants and Macros**:
   - `CIRCLE_RADIUS`, `VERT_SCALE`, `PIx2`, `rotation_step(a)`: Define various constants for the circle's properties and a macro for calculating rotation steps based on angle (These correspond to the character array indices).

3. **Main Function**:
   - **Display Erasure**: Begins by erasing the display (`ERASE_DISPLAY(MODE_ALL)`), to clear the terminal screen.
   - **Character Array for Animation**: An array of characters (`levels[]`) is defined, representing different visual styles at different rotation steps. These characters are styled using ANSI color codes for various shades and intensities.
   - **Infinite Animation Loop**: The main part of the program is an infinite `while(true)` loop containing nested `for` loops for the animation.
     - **Outer Loop**: Rotates through angles for a full circle (`PIx2`), controlling the rotation cycle of the animation.
     - **Inner Loop**: Draws the circle for each frame of the animation. It calculates the circle's outline position using trigonometric functions and scales it vertically. Different characters from `levels[]` are displayed at these positions, creating the illusion of rotation.
     - **Cursor Positioning and Output**: Uses the `CURSOR_TO` macro to move the cursor to specific positions on the screen for drawing. Outputs the characters with `std::cout`, followed by resetting the ANSI styles (`ANSI_NORMAL`).
     - **Frame Control**: After drawing each frame, the output is flushed (`std::flush(std::cout)`), and the program pauses for 25 milliseconds (`std::this_thread::sleep_for`) to control the speed of the animation.

## Summary

This program is a use of ANSI escape codes to create a visually appealing animation in the terminal. It showcases techniques in C++ for console-based graphics, including cursor manipulation, color control, and time-based animation loops. The use of mathematical functions for drawing and rotating the circle should constitute a good blend of programming and basic graphical concepts.