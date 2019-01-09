## This is not a real feature. It is just an example using the feature spec template.

### Title:
Command-Line Hello World

### Author:
Matt Wobensmith

### Tracking issue:
[12345](https://github.com/mozilla/iris2/)

### Short description:
Create a command-line flag that prints "Hello World" to the console.

### Use case:
An Iris developer has been coding all day and is feeling tired. They would like a positive message to cheer them up. They add the `-HELLO` flag when invoking Iris, and they are presented with a pleasing message in the console.

**Example:**
```
iris -HELLO

Hello world!
```

### Implementation:

- **Overview**

Since this is a command-line flag, we need to add it to the list in the arg parser. Also, we need to check for the presence of this flag at some point and print our message to the console.
 
- **Sample code**

The file `src/iris/utils/arg_parser.py` needs an entry at line 123 for the new argument:
```
    parser.add_argument('-HELLO', '--hello_world',
                        help='Display a pleasing message to the console.',
                        action='store_true')
```

We need to add a function to `src/iris/__main__.py`, after line 123, that prints the message:
````
    def print_message()
        print ('Hello world!')
````

Finally, in the same file, we need to add a check in the main function, around line 200:
```
    if parse_args().hello_world:
        print_message()
```

- **New and/or changed files and directories**

No new files, but we will change the following:
```
src/iris/utils/arg_parser.py`
src/iris/__main__.py
```

- **Control Center**

This feature is used when Iris is invoked, but not available in the Control Center, so no impact.

- **Localization**

This message is intended to be displayed in English only for now, therefore no further localization impact.

- **Documentation**

This flag needs to be added to the list of available runtime arguments in our documentation.

- **Bootstrap** 

No changes are required to the bootstrap scripts.

- **Setup**

No changes are required to the setup scripts.


### Risks:

- **Dependencies on other people/teams/software.**

No known dependencies.

- **Other factors that could influence functionality or schedule.**

We may decide to change the flag name to something shorter, depending on our use of other flags. 

### Estimated schedule:
- 2019-01-11 Spec due date 
- 2019-01-15 Implementation
- 2019-01-16 Code review
- 2019-01-17 Testing
- 2019-01-18 Final check-in date
