## API Docs
#### Base functions
##### `print`
- Format: `{action: print, args: [<Any Values>]}`
- Usage: Prints the arguments to the console in yellow
- Returns: A String made by concatenating the argument list
- Info: This is done by `console.log(chalk.yellow())`
##### `wait`
- Format: ``{action: wait, args: [<Number (int or float)>]}`
- Usage: Halts the execution of the program for the specified amount of seconds
- Returns: The number passed to the function
- Info: This is done using an inefficient method, and should therefore not be used too much
#### Control Flow functions