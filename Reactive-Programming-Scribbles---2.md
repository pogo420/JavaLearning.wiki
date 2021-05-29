## Reactive streams:
* Reactive streams are immutable in nature.

## `Map` vs `FlatMap`:
* Flatmap for 1 to N transform and asynchronous.
* Map for 1 to 1 transforms, simple and synchronous. 

## `ConcatMap`:
* Similar like `FlatMap` but preserves the ordering of streams unlike `FlatMap`.
* Takes more time than `FlatMap`, because of ordering.

## `FlatMapMany`
* Operator for Mono to Flux conversions.
* Returning `Flux` in `Mono` Pipeline.
