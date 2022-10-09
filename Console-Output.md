## This is how Console Output works in Verscae
### Printing
- You can print to the console using the `out` keyword.
- Printing is written in the following format:
```Swift
out < (value or string) | (args)
```
- For printing you can use `f` strings in the following format:
```Swift
out < f"(data)" | (args)
```
- These are the folloing arguments you can use for styles, endtypes and more:


Colors | Styles | Endtypes | Alignments
---: | :---: | :---: | :---
black | bold | endl | left 
red | dim | newl | center 
green | italic | tab |  right 
yellow | underline | space | justify 
blue | blink | rw | 
magenta | reverse |
cyan | hidden |
white | strikethrough |
bright_red|
bright_green|
bright_yellow|
bright_blue|
bright_magenta|
bright_cyan|
bright_white|

- Here are some examples of printing with arguments:
```Swift
out < "Hello" | red | center | newl
out < "Hello" | bold
out < "Hello" | center | tab
out < "Hello" | center | endl | green
```
- You can also print without arguments:
```Swift
out < "Hello"
```