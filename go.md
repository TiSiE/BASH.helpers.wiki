"go" is a bash function that creates and manages directory shortcuts.

Its purpose is to be able to quickly navigate to often used directories without
Defining aliases each time in your .bashrc 

### Installation

source the file "functions/go.func"

```
. functions/go.func
source functions/go.func
```

For permanent availability include the above statement in your .bashrc

### Usage

```
  go                                     # List all defined shortcuts

  go + demo                              # adds a shortcut to the current directory
                                         # with the name "demo"

  go + test /some/very/often/used/dir    # adds a shortcut to the given directory
                                         # with the shortcut "test"

  go test                                # jumps to the directory with the shortcut name "test"
  go te                                  # jumps also to test, because partially typed
                                         # names are resolved using the first match in list

  go demo                                # jumps to the directory defined under "demo"

  go - test                              # deletes shortcut "test"

```
