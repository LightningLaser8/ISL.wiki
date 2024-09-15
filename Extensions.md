ISL as a language can be limited, so extensions can be made to extend functionality or provide integration into other programs.

# Basics
Basic ISL Extensions are made with the `ISLExtension` class, provided in the core. They contain any number of custom keywords and global variables that can then be imported into an interpreter.
## Creating
[!] Requires module `core\extensions.js`
The best way to learn this, is by example, so this section will create a new extension, `multiplier` which adds 2 keywords, `mult` and `multiplier`, and a global variable, `\_multi\`, which `multiplier` modifies.

First, create a new `.js` file, and open it in an IDE of your choice. We'll call it `multiplier.js`.
Creating an extension requires the `ISLExtension` class from module `core\extensions`, so, first, import `ISLExtension` from the `core` module of ISL.
```js
import { ISLExtension } from "./isl/core/extensions.js";
```
Now, instantiate `ISLExtension` as a constant. `ISLExtension` takes one parameter, `identifier`, which will be used to identify it. We will be using `multiplier` as the identifier.
```js
import { ISLExtension } from "./isl/core/extensions.js";
const ext = new ISLExtension("multiplier");
```
Now we have a blank extension. Time to add a variable, using the `ISLExtension.addVariable()` method:
```js
import { ISLExtension } from "./isl/core/extensions.js";
const ext = new ISLExtension("multiplier");
ext.addVariable("multi", 1);
```
The extension now has a variable: `multi`, with a default value of `1`. However, it's pretty useless right now, so let's add a keyword to change it, using the `ISLExtension.addKeyword()` method.
```js
import { ISLExtension } from "./isl/core/extensions.js";
const ext = new ISLExtension("multiplier");
ext.addVariable("multi", 1);
ext.addKeyword("mult", function(interpreter, labels, newMult){/* Now what?*/});
```
The callback is sent the current labels of the keyword as an array in the second parameter, `labels`, and the interpreter itself in the first.
But, there's a problem! `ISLInterpreter` has no method to access global variables, and they're private properties!
To get around this, `ISLExtension.addVariable()` returns the variable made, so the code becomes
```js
import { ISLExtension } from "./isl/core/extensions.js";
const ext = new ISLExtension("multiplier");
let multi = ext.addVariable("multi", 1);
ext.addKeyword("multiplier",
  function(interpreter, labels, newMult){
    multi.value = newMult;
  }
);
```
Now, our extension has the keyword `multiplier`, which takes one argument: `newMult`, the new multiplier. Any interpreter with this extension will now read `multiplier 4` as "set the global variable `multi`'s value to `4`".  
Now, let's give the extension some actual functionality. As this is an example, we'll keep it simple, but there's no real limit to how much you can add.
```js
import { ISLExtension } from "./isl/core/extensions.js";
const ext = new ISLExtension("multiplier");
let multi = ext.addVariable("multi", 1);
ext.addKeyword("multiplier",
  function(interpreter, labels, newMult){
    multi.value = newMult;
  }
);
ext.addKeyword("mult",
  function(interpreter, labels, variable){
    interpreter.setVar(variable, interpreter.getVar(variable) * multi);
  }
);
```
The keyword `mult` will multiply a variable's value by the stored multiplier, `multi`.  
Now, it's time to export the new extension.
```js
import { ISLExtension } from "./isl/core/extensions.js";
const ext = new ISLExtension("multiplier");
let multi = ext.addVariable("multi", 1);
ext.addKeyword("multiplier",
  function(interpreter, labels, newMult){
    multi.value = newMult;
  }
);
ext.addKeyword("mult",
  function(interpreter, labels, variable){
    interpreter.setVar(variable, interpreter.getVar(variable) * multi);
  }
);
export { ext };
```
To use this, however, we'll need to import it into an interpreter. We'll assume there is already an ISL-enabled program (it's simple, but not relevant to this example), with an interpreter stored in `interpreter`.  
In that file, import your extension:
```js
import ext from "./multiplier.js";
```
Then call `ISLInterpreter.extend()` on the interpreter:
```js
import ext from "./multiplier.js";
interpreter.extend(ext);
```
That's it! You've created 2 new ISL keywords, both getting and setting a global variable, and applied them to an ISL interpreter. Remember to add `[require multiplier]` to the top of any ISL files, to tell users (and interpreters) that they need your `multiplier` extension to run it.

## Importing
`ISLInterpreter.extend()` can be used to import an extension's content to the interpreter. Imported extensions apply to that interpreter only.

# Extension Classes
Using `ISLInterpreter.classExtend()`, extensions can be imported from a class directly.  
This will pass in the interpreter as the first constructor argument, and the rest are provided as a rest parameter in `classExtend()`.  
For example, the previous extension's class and constructor may be:
```js
class MultiplierExtension extends ISLExtension{
  constructor(interpreter){
    super("multiplier")
    this.interpreter = interpreter;
    this.addKeyword(/* ... */){
      /* keyword functionality */
    }
  }
}
```
The export of the module then becomes:
```js
export default MultiplierExtension;
```
This allows extensions to add even more functionality using the interpreter, and add instance methods to be called from within keywords, without exporting more functions.  



# Reference
## Basic Methods
### ISLInterpreter.extend()
Imports an `ISLExtension` into the interpreter, copying its content. 
```js
ISLInterpreter.extend(extension: ISLExtension)
```
#### extension
Extension to import.

### ISLInterpreter.classExtend()
Imports a class extending `ISLExtension` into the interpreter, copying its content. 
```js
ISLInterpreter.classExtend(extensionClass: class extends ISLExtension, ...constructorParams: any[])
```
#### extensionClass
Extension class to import.
#### constructorParams
Parameters to pass into the constructor.

### ISLExtension.addKeyword()
Adds a custom keyword to the extension.
```js
ISLExtension.addKeyword(name: string, callback: Function, descriptors: {type: string, name: string}[])
```
#### name
The name of the keyword.
#### callback
The function to execute on interpretation. The first parameter is the interpreter running the script. The second parameter is an Array of the current labels. The third parameter and onwards hold the inputs to the keyword. To get a variable value in this, call `(interpreter).getVar(name)`. To set a variable, call `(interpreter).setVar(name, value)`. `this` refers to the extension the keyword was loaded from. This cannot be an arrow function, as it needs access to 'this'.
#### descriptors
Describe the ISL inputs with metadata, including type and display name (for errors and such). If left blank for any input, it is treated as a required string. If present, this will be used for automatic validation.

### ISLExtension.addVariable()
Adds a custom variable to the extension.
The only dynamically typed part of ISL.
```js
ISLExtension.addVariable(name: string, initialValue: any, type: string)
```
#### name
Name/identifier of the variable.
#### initialValue
Initial value of the variable.
#### type
Optional type override. If left blank, `variable.type` will be `typeof value`. Required for types such as `relpos` or `variable`.

### ISLExtension.addLabel()
Adds a custom label to the extension.
```js
ISLExtension.addLabel(name: string, for: Array<string>)
```
#### name
Name of the label.
#### for
Array of keywords the label is applicable to.

### ISLExtension.addType()
Adds a custom type to the extension.
```js
ISLExtension.addType(name: string, validator: (value) => boolean)
```
#### name
Name of this type. Shown in error messages, and used in input descriptors.
#### validator
Function to determine if a value is of this type or not. Should return true if the input matches type, false if not. If left out, any input will be valid, and a warning will be shown (only once for that line)

## Shortcuts
ISLExtension also adds many shortcut methods, through `ISLExtension.shortcuts`, for performing some common or complex operations.