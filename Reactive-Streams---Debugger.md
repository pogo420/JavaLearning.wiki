## ReactorDebugAgent Pointes  

* Add `reactor-tools` dependency.
* In spring boot/Web flux, enable global debugger via `ReactorDebugAgent.init()` before staring Application.
* In test cases add `ReactorDebugAgent.processExistingClasses()` as well.
* Recommended way by reactor and does not affect performance of app.
