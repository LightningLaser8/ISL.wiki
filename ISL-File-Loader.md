The ISL File Loader is a separate module that provides a simple file loader using an HTML input element, or loads local files using the Fetch API.
Has the ability to create a file input, if one is not provided.  

## Loading From HTML Input
First, create a new `ISLFileLoader` object. This will be the file reader.

To create the input element, call `setupInput()`, passing in the `HTMLInputElement` to use as the input, or the id of it. If there is no such element with this id, the loader will throw a `ReferenceError`. If no parameters are passed in, the loader will create a new element, and insert it after the `<script>` element. In this case, `setupInput()` will return an `HTMLDivElement` containing the input, the label for it, and the default style.

## Loading from Local File
As with HTML, first instantiate `ISLFileLoader`.

To load the file, simply call `fetchFile()`, passing in the file path as a string. Uses the Fetch API.

## Automatic Run
Automatic run (auto-run) is a feature of the loader which allows linking of an interpreter to the loader, then running the loaded ISL on it immediately. To enable it, call `setupAutoRun()`, passing in the interpreter to run the ISL on. This behaviour can then be disabled using the `ISLFileLoader.runOnLoad` property.  
This must be done before calling `setupInput()` or `fetchFile()`.