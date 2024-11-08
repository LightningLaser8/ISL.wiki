## General Syntax
ISL is an assembly-like interpreted language, so each line is its own statement, and is executed independently.  
The general syntax for any statement is   
`[...labels] <keyword> [...parameters]`  
For example,
```
string test
```

The keyword here is `string`, which creates a string variable. Keywords tell the interpreter what it is that the statement is supposed to be doing.  

`test` is the only parameter here. Parameters tell the interpreter what the statement does its thing to, or with. Here,`test` is the name of the variable. 

In another example,
```
left aligned text 100 100 "Hello World"
```
`left` and `aligned` are labels, which change how the keyword `text` is interpreted. This code will write the text "Hello World" at 100, 100, aligned to the left i.e. 100, 100 is the middle-left corner.

Some keywords, such as `stop` and `restart`, don't have any parameters at all.  

Any additional unnecessary parameters are ignored.  
Example:  
In the code
```
string test extra parameters
```
the words `extra` and `parameters` are unnecessary, as `string` only takes 1 parameter, so will be ignored.

Sometimes, a keyword will take optional parameters. These can be omitted without crashing, and a default value will be used.

## Comments
Anything after a `//` in any ISL statement anywhere is considered a comment, so ignored.  

## Backslash Notation
### Variable Getters
Any string `\...\` will be replaced by the value of the variable or function parameter with the name between the slashes.  
There may be more than one getter in a line, e.g. `\a\\b\` is the value of `a` and the value of `b`, one after the other. Spaces are not required to separate these parameters.     
Example:  
```
string keys
getkeys keys
log \keys\
```
This ISL will log all currently held keys to the console. Here, `\keys\` is used to access the value of `keys`.

### Explicit References
When a parameter and local variable share a name, which may be inevitable when using external code, the local variable will be overshadowed by the parameter, that is to say `\name\` will be replaced with the parameter's value.  
To get the local variable, prefix the getter with a hyphen (`-`), e.g. `-\name\`. This only gets from local variables. Similarly, though its use case is unknown outside of readability, parameters can be explicitly referenced with a colon prefix: `:\name\`.

### Global variables
Preceded by an underscore in the getter (`\_...\`), these variables cannot be modified directly by ISL, and extensions must be made to create or modify them.  
#### Built-In Globals
`mleft`: `true` if the primary mouse button (usually left) is pressed, `false` otherwise.
`mright`: `true` if the secondary mouse button (usually right) is pressed, `false` otherwise.
`mwheel`: `true` if the auxiliary mouse button (usually middle/wheel) is pressed, `false` otherwise.
`m4`: `true` if the fourth mouse button (usually browser back, if applicable) is pressed, `false` otherwise.
`m5:` `true` if the fifth mouse button (usually browser forward, if applicable) is pressed, `false` otherwise.

`many`: `true` if any mouse button is pressed, `false` otherwise.

### Dynamic Keywords
Using getters, arbitrary code can be executed. Take this example:
```
[require graphics]
canvas 200 200
string choice
popup-input choice "Enter shape"
background #000000
if \choice\ = "circle" jump ~2
jump ~2
borderless circle 100 100 30 30
if \choice\ = "square" jump ~2
jump ~2
borderless rectangle 100 100 30 30
if \choice\ = "ellipse" jump ~2
jump ~2
borderless ellipse 100 100 30 30
draw
stop
```
This draws a square if the user enters 'square', and a circle if they enter 'circle'.  
However, the `if` statements take a lot of space, so can be replaced with:
```
[require graphics]
canvas 200 200
string choice
popup-input choice "Enter shape"
background #000000
borderless \choice\ 100 100 30 30
draw
stop
```
Here, the value of `choice` is used as a keyword. However, the user could cause an error by inputting anything that isn't a shape, so we'll add a line of validation:
```
canvas 200 200
string choice
popup-input choice "Enter shape"
background #000000
if \choice\ in ["rectangle"|"circle"|"ellipse"] borderless \choice\ 100 100 30 30
draw
stop
```
This only allows the user to enter 'circle', 'square' or 'ellipse', and draws the shape, but is much more concise than the original code.

### Getter Precedence
Getters are evaluated in a certain order, shown below:  
1. Global variables `\_name\`  
2. Explicit parameters `:\name\`  
3. Explicit local variables `-\name\`  
4. Parameters and local variables `\name\`
   1. Parameters
   2. Local variables
This means that if you have a parameter and a local variable with the same name, `\name\` will evaluate to the parameter's value instead of the local variable's.

## Getter Paths / Property Getters
Since the introduction of groups as their own data structure, getters have had the ability to access properties of some values. This is done by typing the variable name, for example `list`, followed by the name of a property, separated with a dot, e.g. `list.length`. Placing this inside a getter will follow the path to the property, and insert that value. For example, in the following list:
```
[
  [20 | 30]|
[20 | 30]|
]
```
_This is not a valid literal, it's just for illustration_
## String Literals
Since ISL uses certain characters to perform functions (e.g. the space character (` `) as a separator, square brackets (`[]`) to denote groups), inserting them into strings can be difficult. String literals leave the selection untouched, so the string is preserved.  
They are delimited with double quotes `""`, and the quotes are removed post-processing. Double quotes cannot be used in a string literal, or alone outside one.  
Whilst technically it is possible to use all of Unicode in ISL, avoid doing so, as the JS Interpreter for ISL uses some internally during execution, and using them could cause unexpected behaviour. To protect the interpreter, those characters are removed.  
String literals are not, strictly speaking, necessary for a string, but are required when a space (or any of these characters: `[ | ] : \`) is present within the desired string.

### Inline Variable References
String literals do not allow variable references within them, but sometimes, a dynamically constructed string is required.  
Inserting the reference is easy: terminate the string literal, then restart it afterwards: `"text "\variable\" more text"`

## Labels
ISL keywords can be prefixed with a *label*, an additional keyword to augment the keywords function with.  
Any number of labels are permitted, and in any order. Duplicates are ignored.  
Example (using the 'graphics' extension):  
```
rectangle 100 100 20 20
```
draws a 20 by 20 rectangle at 100, 100 on the canvas, but it has a fill and an outline. If only the outline is desired, the label `hollow` can be used:
```
hollow rectangle 100 100 20 20
```
Now, only the outline is drawn on the canvas.

## Types
ISL is (mostly) statically typed, meaning that variables have one type, which cannot be changed after declaration. The types present in the default interpreter are:  
`string`: A character or line of text.  
`number`: One or more digits.  
`boolean`: Either `true` or `false`.  
`variable`: Similar to a string, representing an *existing* (local) variable.  
`function`: `variable`, but for functions.  
`global`*: `variable` but for global variables.  
`comparator`: Anything used to compare values in the `if` keyword.  
`keyword`: Any existing keyword, built in or custom.  
`relpos`: Relative Position. Like a number, but relative to whatever the current value is.  
  
Then there are some very specific ones:  
`VariableManipulationType`: Either `add` or `set`. Used for `awaitkey` and `getkeys`.  
`VariableDeclarationType`*: Either `var`, meaning variable, or `cmd`, meaning function. Only used in the deprecated `declare` statement, so can be considered unused.  
`LineNumber`: Used by `jump`. Is a combined type, being either `number` or `relpos`.

*Not used normally, but may be used in extensions.

Extensions can add additional types, and assign a validator function to each.