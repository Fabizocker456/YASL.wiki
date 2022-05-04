## API Docs
### Base functions
#### `print`
- Format: `{action: print, args: [<arguments (any type(s))>]}`
- Usage: Prints the arguments to the console in yellow
- Returns: A String made by concatenating the argument list
- Info: This is done by `console.log(chalk.yellow())`

#### `wait`
- Format: `{action: wait, args: [<argument (int or float)>]}`
- Usage: Halts the execution of the program for the specified amount of seconds
- Returns: The number passed to the function
- Info: This is done using an inefficient method, and should therefore not be used too much

#### `math`
- Format: `{action: math, args: [<method (one of the strings listed below)>, <arguments (type(s) depending on method)>]]}`
- Usage: Performs a mathematical operation
- Returns: The result of the operation
##### Methods
 * `+`: adds the first two arguments
 * `-`: subtracts the second argument from the first
 * `*`: multiplies the first two arguments
 * `/`: divides the first argument by the second
 * `%`: divides the first argument by the second and returns the remainder
 * `**`: calculates (first argument)<sup>(second argument)</sub>
 * `max`: returns the highest value in the argument list
 * `min`: returns the lowest value in the argument list
 * `1/`: calculates the inverse of the first argument (1/x)
 * `0-`: negates the first argument (-x)
 * `pi`: returns π
 * `e`: returns the euler number (*e*)
 * `sin`: returns the sine of the first argument (in degrees)
 * `cos`: returns the cosine of the first argument (in degrees)
 * `tan`: returns the tangent of the first argument (in degrees)

#### `logic`
- Format: `{action: logic, args: [<method (one of the strings listed below)>, <arguments (type(s) depending on method)>]]}`
- Usage: Performs a logic or bitwise operation
- Returns: The result of the operation
##### Methods
 * `==`: checks for equality (not applicable to arrays)
 * `<`: checks if argument 1 is smaller than argument 2
 * `>`: checks if argument 1 is bigger than argument 2
 * `!!`: logically negates the first argument as if it were a boolean
 * `||`: logical or (true if argument 1 or argument 2 is)
 * `&&`: logical and (true if both argument 1 and argument 2 are)
 * `&|`: logical xor (true if either argument 1 and argument 2 is, but not when both are)
 * `!`: binary not (logical not on the binary representation of argument 1)
 * `|`: binary or (logical or on the binary representation of argument 1 and 2)
 * `&`: binary and (logical and on the binary representation of argument 1 and 2)
 * `^`: binary xor (logical xor on the binary representation of argument 1 and 2)
 * `?:`: ternary operator (argument 2 if argument 1 is true, argument 3 otherwise)

#### `set`
- Format: `{action: set, args: [<name (usually string)>, <value (any)>]}`
- Usage: Stores the value as a variable, to be retrieved later
- Returns: The value the variable was set to
- Info: All variables are always global, it is discouraged to use arrays as names

#### `get`
- Format: `{action: get, args: [<name> (usually string)]}`
- Usage: Retrieves the value stored with `set` under the specified name
- Returns: The value of the variable if it was set, `null` otherwise
- Info: The variable is not changed in the process

#### `read`
- Format: `{action: read, args: [<name> (string(s))]}`
- Usage: Reads the file with the specified name and returns the output as a string
- Returns: The file contents
- Info: All arguments are concatenated to a string, to simplify dynamic file names

#### `write`
- Format: `{action: write, args: [<name (string or array)>, <data (string(s))>]}`
- Usage: Writes the data (concatenated) the file with the specified name (string, or the array concatenated to one)
- Returns: The file name written to
- Info: This function is to be used with care, as lots of files may be created

### Control Flow functions
#### `if`
- Format: `{action: if, if: <condition(value or code block)>, do: <body (code block or list of code blocks)>}`