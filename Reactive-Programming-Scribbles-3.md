## doOn callbacks:
* Using `doOn` methods callback functions are applied for each element, it's perfect for debug.
* These operators do not have side effect, they don't modify the data streams.

## Exceptions 
|Recovery from exception|Take action and throw an exception(No recovery)|
|---|---|
|`onErrorReturn()` -> Default value after __any error__| `onErrorMap()` -> transform one exception type to another, reactive flow is completed after that|
|`onErrorResume()` -> lambda for alternative stream and input value is error type, __acting based on error type__ |`doOnError()` -> Like try catch, Acting based on the error type|
|`onErrorContinue()` -> Ignore error and continue. Act on the error|

## Retry
* Project reactor provides us retry logic in case of exception.

|Retry method|comment|
|---|---|
|`retry()`| infinite retry|
|`retry(N)`| after first failure N times|
|`retryWhen()`| backoff limit, retry delay, exception filter| 

## Repeat
* Repeat sequences after `onComplete()` , it works when these is no exception.
* `repeat()` (repeated once) and `repeat(N)` variety available.
