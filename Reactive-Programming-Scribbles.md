### Why Reactive Programming?
* It's a non blocking paradigm.
* No downtime.
* Data flow as event/message driven mode.
* Push and pull based data stream model.
* Back pressure: data source is controlled(data flow) by data sink or app.
* High load , High availability  
* Netty -> Non blocking server.

## Reactive streams specification:
**Details of interfaces, below:**
* Publisher -> Data source `subscribe()`
* Subscriber -> `onNext()/onError()/onComplete()/onSubscribe()`
* Subscription -> `request()/cancel()`
* Processor -> Extends `Subscriber` and `Publisher`

## Reactive stream success case:
* Subscriber subscribe> Publisher
* Subscriber <onSubscribe Publisher
* Subscriber request> Publisher
* Subscriber <onNext Publisher
* Subscriber <onNext Publisher
* Subscriber <onComplete Publisher

## Reactive streams error case:
* Subscriber subscribe> Publisher
* Subscriber <onSubscribe Publisher
* Subscriber request> Publisher
* Subscriber <onError Publisher
* In reactive streams: Error/ Exception is treated as data not like traditional exception.
* No data flow after exception.

## Reactive types:
* Flux and mono are reactive types for reactive streams specifications.
* Flux -> 0 to N elements
* Mono -> 0 to 1 element.
* Reactive classes have operators for data processing.

## Reactive streams:
* Reactive streams are immutable in nature.

## Map vs Flatmap:
* Flatmap for 1 to N transform and asynchronous.
* Map for 1 to 1 transforms, simple and synchronous. 