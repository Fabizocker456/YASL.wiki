## YASL Usage Guide
**PLEASE FAMILIARIZE YOURSELF WITH YAML BEFORE EVEN ATTEMPTING TO WRITE PROGRAMS**

#### Base Layout
- The entire code file is a YAML list
- Each element in the list is executed once during runtime (no jumps)
- Attempting to execute a list will execute all elements once and return a list of the end results
- Attempting to execute objects of primitive types will return the object unchanged
- Attempting to execute maps will cause random and unpredictable behavior, also including throwing errors, **unless** the map is a *executable object*

#### Executable Objects
- A map is an executable if following criteria are met:
  - The key `action` has a string value matching a function in the api docs
  - If the function is not a control flow function (`if`, `while`, `for`), the key `args` has an array of arguments matching the format specified in the api docs
  - If the function is a control flow function, the map must match the format specified in the api docs
