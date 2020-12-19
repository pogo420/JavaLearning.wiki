Pointers:
* Garbage collection is automated in all modern programming languages like java, python , GO etc.
* What is Garbage?: Unreachable object is garbage.
* Tricolor mark and sweep is most popular:
   * When an object is created its marked Black.
   * When An object is not reachable we make it black.
   * If an black object has reference to white we make it grey.
   * Grey can point to black as well as white.(_Need clarification_)
   * Black can point to only black.
   * White can point to black as well as grey(_Need clarification_)
   * We clean the white objects.
* Searching all the objects is time consuming, what if we can reduce it?
* Assumption: Old objects needs less monitoring then new objects.
* We define a threshold for object's age and move old objects to different section in heap.
* We will monitor more for new objects, this reduces the objects to monitor.
* In young area we divide it by generations.
* If a object survives g1 we promote into g2 and finally old region.
* There can be cases when a young object marked dead has reference in old sector.
* We need to promote it to alive, and to do that we need to check all old objects.
* This is reverse of our optimization.
* We divide old region into sectors, if a old object has reference to young dead we mark that sectors dirty. (_How do they do that ? Need clarification_)
* We check only that sector in old region not complete region.

***

Eligibility of GC:
* Nullify the reference variable or no reference.
* Reassign the reference variable.
* Objects created inside methods.
* Island of isolation: Group of objects with only internal references.

GC usually runs in demon threads.

Request to JVM to Run GC:
* System.gc()
* runtime class gc()
   * Singleton object feasible and created using factory method.
   * Factory method --> (creating object using class name)
   * `Runtime r = Runtime.getRuntime()`
   * `r.freeMemory()`,  `r.totalMemory()` and `r.gc()`.
   * 

Finalization. 



