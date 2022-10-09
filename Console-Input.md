## This is how Console Input works in Verscae
### Input
- You can get input from the user using the `in` keyword.
- Type declarations are optional, by default the type is `String`. if you want to change the type, you can do so by adding `< (type)` anywhere after the string.
- Input is written in the following format:
```Swift
in (variable) < (string) < (args)
```
- Input arguments are the same as the print arguments.
- Example:
```Swift
in name < "What is your name? " < green < endl
```