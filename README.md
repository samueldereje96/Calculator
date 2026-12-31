# Calculator

A browser calculator built with HTML, CSS, and JavaScript. The upper display holds the pending operation while the lower display shows the number being entered.

## Try it

Open [index.html](index.html) in a browser. Use the on-screen buttons to enter a number, choose an operator, enter a second number, and press **=**. Try **8 × 3 =** for 24 or **10 ÷ 4 =** for 2.50000000.

- **AC** clears the calculation. **DEL** removes the last character.
- **%** divides the current input by 100. The decimal button allows one decimal point per entry.
- Division by zero displays **Undefined**.

## How it works

[script.js](script.js) stores the two operands and the selected operation. [styles.css](styles.css) defines the keypad and display. Finish one operation before starting another. The addition handler replaces the first operand with the previous result, so a fresh addition can display `NaN`.
