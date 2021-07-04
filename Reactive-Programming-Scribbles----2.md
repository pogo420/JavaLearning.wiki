## Reactive streams:
* Reactive streams are immutable in nature.

## `Map` vs `FlatMap`:
* `FlatMap` for 1 to N transform and asynchronous.
* `FlatMapSequential` -> Maintains the order of elements.
* `Map` for 1 to 1 transforms, simple and synchronous. 

## `ConcatMap`:
* Similar like `FlatMap` but preserves the ordering of streams unlike `FlatMap`.
* Takes more time than `FlatMap`, because of ordering.

## `FlatMapMany`
* Operator for Mono to Flux conversions.
* Returning `Flux` in `Mono` Pipeline.

## `Transfrom`
* It takes function as input and return a reactive streams.
* Useful for complex logic. 

## `switchIfEmpty` and `defaultIfEmpty`
* Handles null data.
* `switchIfEmpty` excepts an Reactive Stream returns a Reactive Stream
* `defaultIfEmpty` returns a default value if data in pipeline is null.

## `concat()`/`concatWith()`/`merge()`/`mergeWith()`
* `concat()` and `merge()` is a static of flux class.
* `concat` subscribes to publisher sequentially but `merge` does in interleaved fashion(both publishers in one).
* `concatWith` and `mergeWith` is an instance method, present in mono as flux object. 
* We can generate another flux by adding mono/flux publisher via `concatWith` and `mergeWith`.

## Zip
* zip by taking one element from each publisher.
* Data will come as tuple.
* perfect for merging streams, or creating a new objects by combining streams.
