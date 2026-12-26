# JavaScript Calculator

A four-function calculator built with HTML, CSS, and vanilla JavaScript. The display shows the pending operation above the number you’re entering.

## Run locally

Download the [source ZIP](https://github.com/Dev-Vivv/calculator/archive/refs/heads/main.zip), extract it, and open `calc.html` in a browser. No build step or server is required.

## Try it

| Press | Result |
| --- | --- |
| `1` `2` `.` `5` `+` `3` `=` | `15.5` |
| `9` `8` `DEL` | `9` |
| `2` `+` `3` `*` `4` `=` | `20` |

Press **AC** between examples to clear both display lines. The calculator evaluates chained operations from left to right, so the last example multiplies the sum of 2 and 3 by 4.

## Explore the code

- [calc.html](calc.html) defines the keypad and both display lines.
- [calc.css](calc.css) styles the calculator and its buttons.
- [calc.js](calc.js) handles button clicks, decimal input, and arithmetic.
