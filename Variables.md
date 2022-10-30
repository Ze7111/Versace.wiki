## This is how Variables works in Versace
### Variables
- Variables are dynamically typed, so you don't have to specify the type, But you can.
- Variables are written in the following format:
```Swift
(name) = (value)
```
**or**
```Swift
(type) (name) = (value)
```
- Example:
```Swift
name = "Jhon"
str name = "Jhon"
```

- Versace also supports private variables, which means that they can only be accessed from inside the class they are defined in.
- To make a private variable, you just need to add a `!` after the variable name. (you can not specify the type of a private variable)
- Example:
```Swift
name! = "Jhon"
```

- Versace also supports constant variables, which means that they can not be changed after they are defined. But they can be accessed from anywhere.
- To make a constant variable, you just need to add a `const <datatype>` before the variable name.
- Example:
```Swift
const str name = "Jhon"
```