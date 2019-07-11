# Threading with SpelSylt

SpelSylt has its own system for creating and running threads and uses the contexts of **workers** and **operations**.

## Workers
A worker is continuously running from the moment it is added (and the thread is started) until the thread is stopped. You create a custom made worker by deriving from `SpelSylt::CAsyncWorker` and overriding the `void SpelSylt::CAsyncWorker::DoWork()` function. 

All data and services that your worker should use should be injected to it through its constructor. **It is your responsibility to ensure that these are thread safe**.

When you then have your `SpelSylt::CSSThread` object you call `SpelSylt::CSSThread::EmplaceWorker<TWorkerType>( ... )` to add it to that thread's worker list.

### Worker intervals
Workers also have a utility function for setting an interval at which the work should be done. This is expressed in milliseconds and you set it through calling `SpelSylt::CAsyncWorker::SetInterval(FWorkInterval)`. These do exactly what their name implies and ensures that the worker will not do any work until the set amount of time has passed since the last working time.