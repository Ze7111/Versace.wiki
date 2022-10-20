## This is how importing works in Versace
### Importing a python pkg module (e.g. numpy)
```swift
include [module_name]
```
### or
```swift 
include [module_name] as [alias]
```

### Importing a specific function from a python pkg module (e.g. sleep from time)
```swift
include sleep from time
```
- This will only work for pre-built modules, this will not work for modules that you have created yourself.

### Importing a python file
```swift
from relative_path include *
```

### Importing a Versace file
```swift
from relative_path include *
```

## Examples
```swift
include [numpy] as np
from docs.wiki include *

public func main() {
    out < np.pi < red
    out < "Hello World" < blue
}
// this code will not work if you run it as docs/wiki.v will not be found unless you create the file
```