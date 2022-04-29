## API Docs
#### Base functions
##### `print`
- Format: `{action: print, args: [<values(any type(s))>]}`
- Usage: Prints the arguments to the console in yellow
- Returns: A String made by concatenating the argument list
- Info: This is done by `console.log(chalk.yellow())`

##### `wait`
- Format: `{action: wait, args: [<number(int or float)>]}`
- Usage: Halts the execution of the program for the specified amount of seconds
- Returns: The number passed to the function
- Info: This is done using an inefficient method, and should therefore not be used too much

##### `math`
- Format: `{action: math, args: [<method (one of the strings listed below)>, <values (type depending on method)>]]}`
- Usage: Performs a mathematical operation
- Returns: The result of the operation
- <details>
  <summary>Methods</summary>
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
</details>

##### `logic`
- Format: `{action: logic, args: [<method (one of the strings listed below)>, <values (type depending on method)>]]}`
- Usage: Performs a logic or bitwise operation
- Returns: The result of the operation

#### Control Flow functions