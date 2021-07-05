## Reative streams types:
* Cold Streams: It returns elements from start to end for every new subscription.
   * Http call with same request.
   * Db call with same request.

* Hot Streams:
   * Data is returned continuously.
   * Any subscriber will get the current state of data.
   * Types:
       * Wait for first subscriber to start emitting data.
       * Emit data continuously without need for subscription.
