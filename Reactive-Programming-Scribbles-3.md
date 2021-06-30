## doOn callbacks:
* Using `doOn` methods callback functions are applied for each element, it's perfect for debug.
* These operators do not have side effect, they don't modify the data streams.

## Exceptions 
|Recovery from exception|Take action and throw an exception|
|---|---|
|onErrorReturn(), onErrorResume() and onErrorContinue()| onErrorMap() and doOnError()|