## Push Model

* Subscriber subscribe to the data streams from publisher.
* Publisher sends a `subscription()` event.
* Publisher send data to subscriber with `onNext()` event.
* This model is called push model.
* With back pressure, subscriber send a `request(N)` event to publisher. Publisher return N data via N `noNext()` event.
* When a subscriber cancel a data movement, it sends `cancel()` event to publisher and publisher acknowledges with `onCancel()` event.

## Back pressure operators in Reactor:

* It stores, the data from publisher in internal queue.
* We can fetch it on the go.
* It reduces publisher - subscriber to and fro.
* `onBackPressureDrop()` buffers all element from publisher. Overrides the `request()` in `subscribe()` event. 
* `onBackPressureBuffer()` buffers data from publisher based on the mentioned buffer size. Overrides the `request()` in `subscribe()` event.




