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
