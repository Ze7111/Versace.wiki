# This is Some Extra Info
## From Verscae Version 4.0.5
- You can end lines with `}`, it would look like this:
```swift
public main() {
    out < "Hello World!" < red < newl }
```
- You can have multi-line statements with `;`, it would look like this:
```swift
public main() {
    out < "Hello World!" < red < newl; out < "Hello World!" < red < newl 
}
```
- You can not have more then 1 spcae after the `;`

- If you want to use `//` in a statement, you have to use `////` instead as other wise it will dissapear, it would look like this:
```swift
public main() {
    out < "I am using //// in a statement" < red < newl // this is a comment
}
```
- That would output `I am using // in a statement`

- You can use any python code in verscae, `BUT` you have to replace the `:` and put `{` and `}` around the code, it would look like this:
```python
def main() {
    print("Hello World!")
}
```
- You can also use `;` to end lines, it would look like this:
```python
def main() {
    print("Hello World!"); print("Hello World!")
}
```
- 2 more examples:
```python
def main() {
    for i in range(10) {
        print(i)
    }
}
```
```python
def main() {
    for i in range(10) {
        print(i); print(i + 10202)
    }
    print("Hello World!")
}
```
**NOTE:** You can not use `:` in Verscae code
**NOTE:** You can use `;` in strings and comments, but not in statements as it stands for end of line
- You can do this with `;`:
```swift
public main() {
    out < "Hello World!"; out < "Hello World! Again"
}
```
- You can also do this with `;`:
```swift
public main() {
    out < "Hello; World!"; out < "Hello; World! Again"
}
```
- But you can not do this with `;`:
```swift
public main() {
    out < "Hello World!"; < red; // Notice the 2 `;`'s here
}
```
- this will not work as it will think that the `;` is the end of the line and will give you an error.

- You can debug your code by starting it with `--debug`, it would look like this:
```bash
verscae "file.v" --debug
```
- it can also generate a dmp file
- You can use `-m` to play music, it would look like this:
```bash
verscae "file.v" -m
```
- You can use `-d` to decompile the verscae code to python, it would look like this:
```bash
verscae "file.v" -d
```

- If you are having poor performance with the verscae.exe or the packeged file for linux, you can use the verscae.pyc file, it would look like this:
```bash
python3 verscae.pyc "file.v"
```
- it also has the same flags as the verscae.exe and the verscae file for linux
- You can use `--help` to get help, it would look like this:
```bash
verscae --help
```

- You can use `--version` to get the version, it would look like this:
```bash
verscae --version
```

- Do mind all these commands can be used with the verscae.pyc file as well

## End of Some Extra Info