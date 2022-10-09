## This is how If, Else If, and else Statements works in Verscae
### If statements
- The conditions in an if statement can follow the python syntax.
- By default, the condition is checked for truthiness (if it is not `None` or `False`).
- If statements are written in the following format:
```Swift
if (condition) {
    (statements)
}
```
- Example:
```Swift
if name == "Jhon" {
    out < "Hello, my name is Jhon" | red
}
```

### Else If statements
- The conditions in an else if statement can follow the python syntax.
- By default, the condition is checked for truthiness (if it is not `None` or `False`).
- Else If statements are written in the following format:
```Swift
else if (condition) {
    (statements)
}
```
- Example:
```Swift
if name == "Jhon" {
    out < "Hello, my name is Jhon" | red
}
else if name == "Doe" {
    out < "Hello, my name is Doe" | red
}
```

### Else statements
- The conditions in an else statement can follow the python syntax.
- By default, the condition is checked for truthiness (if it is not `None` or `False`).
- Else statements are written in the following format:
```Swift
if name == "Jhon" {
    out < "Hello, my name is Jhon" | red
}
else {
    out < "Hello, my name is not Jhon" | red
}
```