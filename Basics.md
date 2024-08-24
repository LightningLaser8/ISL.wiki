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
`left` and `aligned` are labels, which change how the keyword `text` is interpreted. THis code will write the text "Hello World" at 100, 100, aligned to the left i.e. 100, 100 ios the middle-left corner.

Some keywords, such as `stop` and `flush`, don't have any parameters at all.  

Any additional unnecessary parameters are ignored.  
Example:  
In the code
```
string test extra parameters
```
the words `extra` and `parameters` are unnecessary, as `string` only takes 1 parameter, so will be ignored.

Sometimes, a keyword will take optional parameters. These can be omitted without crashing, and a default value will be used.

## Comments
Anything after a `//` in an ISL statement is considered a comment, so ignored.  

## Backslash Notation
### Variable Getters
Any string `\...\` will be replaced by the value of the variable or function parameter with the name between the slashes.  
There may be more than one getter in a line, e.g. `\a\\b\` is the value of `a` and the value of `b` concatenated.     
Example:  
```
string keys
getkeys keys
log \keys\
flush
```
This ISL will log all currently held keys to the console. Here, `\keys\` is used to access the value of `keys`.

### Explicit References
When a parameter and local variable share a name, which may be inevitable when using external code, the local variable will be overshadowed by the parameter, that is to say `\name\` will be replaced with the parameter's value.  
To get the local variable, prefix the getter with a hyphen (`-`), e.g. `-\name\`. This only gets from local variables. Similarly, though its use case is unknown outside of readability, parameters can be explicitly referenced with a colon prefix: `:\name\`.

### Global variables
Preceded by an underscore in the getter (`\_...\`), these variables cannot be modified directly by ISL, and extensions must be made to create or modify them.  
#### Built-In Globals
`mleft` 1 if the primary mouse button (usually left) is pressed, 0 otherwise.
`mright` 1 if the secondary mouse button (usually right) is pressed, 0 otherwise.
`mwheel` 1 if the auxiliary mouse button (usually middle/wheel) is pressed, 0 otherwise.
`m4` 1 if the fourth mouse button (usually browser back, if applicable) is pressed, 0 otherwise.
`m5` 1 if the fifth mouse button (usually browser forward, if applicable) is pressed, 0 otherwise.

`many` 1 if any mouse button is pressed, 0 otherwise.

### Dynamic Keywords
Using getters, arbitrary code can be executed. Take this example:
```
[require graphics]
canvas 200 200
string choice
webprompt choice Enter\_\shape
background #000000
if \choice\ = circle jump ~2
jump ~2
filled circle 100 100 30 30
if \choice\ = square jump ~2
jump ~2
filled rectangle 100 100 30 30
if \choice\ = ellipse jump ~2
jump ~2
filled ellipse 100 100 30 30
draw
stop
```
This draws a square if the user enters 'square', and a circle if they enter 'circle'.  
However, the `if` statements take a lot of space, so can be replaced with:
```
[require graphics]
canvas 200 200
string choice
webprompt choice Enter\_\shape
background #000000
filled \choice\ 100 100 30 30
draw
stop
```
Here, the value of `choice` is used as a keyword. However, the user could cause an error by inputting anything that isn't a shape, so we'll add a line of validation:
```
canvas 200 200
string choice
webprompt choice Enter\_\shape
background #000000
if \choice\ in [rectangle|circle|ellipse] filled \choice\ 100 100 30 30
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

## String Literals
Since ISL uses certain characters to perform functions (e.g. the space character (` `) as a separator), inserting them into strings can be difficult. String literals leave the selection untouched, so the string is preserved.  
They are delimited with double quotes `""`, and the quotes are removed post-processing. Double quotes cannot be used in a string literal, or alone outside one.  
Whilst technically it is possible to use all of Unicode in ISL, avoid doing so, as the JS Interpreter for ISL uses some internally during execution, and using them could cause unexpected behaviour. To protect the interpreter, those characters are removed.

### Inline Variable References
String literals do not allow variable references within them, but sometimes, a dynamically constructed string is required.  
INserting the reference is easy: terminate the string literal, then restart it afterwards: `"text "\variable\" more text"`

## Labels
ISL keywords can be prefixed with a *label*, an aditional keyword to augment the keywords function with.  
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
ISL is a statically typed, meaning that variables have one type, which cannot be changed after declaration. The types present in the default interpreter are:  
`string`: A character or line of text.  
`number`: One or more digits.  

Extensions can add additional types.

Most languages have a `boolean` type: either `true` or `false`, but ISL just uses the `number`s `0` and `1`.