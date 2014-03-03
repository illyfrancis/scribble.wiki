## Tech library
### Multicore and threads
http://www.ibm.com/developerworks/library/j-nothreads/

## Tutorials
### Java concurrency
http://www.ibm.com/developerworks/training/kp/j-kp-concurrency/

- [5 things didn't know about j.u.c part 1](http://www.ibm.com/developerworks/library/j-5things4/index.html)
  - `TimeUnit`
  - `CopyOnWriteArrayList`
  - `BlockingQueue`
  - `ConcurrentMap`
  - `SynchronousQueues`
- [5 things... part 2](http://www.ibm.com/developerworks/java/library/j-5things5/index.html)
  - `Semaphore` for throttling
  - `CountDownLatch`
  - `Executor` instead of creating `Thread`s directly
    - `Executor exec = getAnExecutorFromSomeplace(); exec.execute(new Runnable() { ... });`
    - `ExecutorService` 
      - `ExecutorService executor = Executors.newFixedThreadPool(..)`
    - `Callable` and `Future`
  - `ScheduledExecutorService`
  - Timeout methods
  - also look at `.locks` and `.atomic` package, `CyclicBarrier`
- [Java concurrency bug patterns for multicore systems](http://www.ibm.com/developerworks/library/j-concurrencybugpatterns/)

### Actor concurrency
http://www.ibm.com/developerworks/training/kp/j-kp-actorconcurrency/