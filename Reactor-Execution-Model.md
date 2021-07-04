## Pointers:

* Single thread by default, uses the thread that subscribes to the stream.
* For delay operations, reactor initiates pool of threads. Scheduler does that behind the scene.
* `Scheduler`(part of reactor) determines reactor executor model.
* Threads = No. of available cores in a CPU.
* `Scheduler` is used for switching threads.
* `Schedulers.parallel()` -> fixed size, threads -> cores , used by time based operators.
* `Schedulers.boundElastic()` -> threads can grow as needed(beyond cores). Perfect for blocking io calls.
* `publishOn(Scheduler s)` for hopping threads.
* App operators after `publishOn` will be in parallel thread.
* `subscribeOn(Subscriber s)` -> impacts the **complete** reactive pipeline, unlike `publishOn(Scheduler s)` it affects operators below it.
* Using `subscribeOn(Subscriber s)` we can get data from sources in multiple threads, for `publishOn(Scheduler s)` multiple threads are initiated below `publishOn`.

* **For Blocking Calls** -> Wrap it with Mono/Flux and use `subscribeOn` for making in non blocking. It will be handled in different thread.
* We can achieve concurrent execution using `flatMap` with reactive type and `subscribeOn`.
```
Flux.fromIterable(namesList)
                .flatMap(
                        name -> {  // another approach for concurrent execution; FlatMap + reactive + subscribeOn
                            return Mono.just(name)
                                    .map(this::upperCase)
                                    .subscribeOn(Schedulers.parallel());
                        }
                )
```