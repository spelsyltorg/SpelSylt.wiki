# Threading with SpelSylt

SpelSylt has its own system for creating and running threads and uses the contexts of **workers** and **operations**.

## The CSSThread Object

To create a thread you simply declare a `SpelSylt::CSSThread` object. These are **non-copyable**.
You can add workers through the method explained under the **Workers** category of this page.

To start a thread you call `SpelSylt::CSSThread::Start` and you can tell it to stop execution by calling `SpelSylt::CSSThread::RequestStop`. Due to the nature of threaded operations this does not mean the thread will immediately stop what its doing, instead it will finish it's remaining work. You can check if the thread is fully stopped by calling the `SpelSylt::CSSThread::HaveStopped` function which returns `true` if stopped and `false` if still running.

Not calling stop will potentially lead to you application freezing when trying to call the destructor for the thread object.

An important caveat to the SpelSylt threads is that they can only store workers that total up to 1kB of data.

## Workers
A worker is continuously running from the moment it is added (and the thread is started) until the thread is stopped. You create a custom made worker by deriving from `SpelSylt::CAsyncWorker` and overriding the `void SpelSylt::CAsyncWorker::DoWork()` function. 

All data and services that your worker should use should be injected to it through its constructor. **It is your responsibility to ensure that these are thread safe**.

When you then have your `SpelSylt::CSSThread` object you call `SpelSylt::CSSThread::EmplaceWorker<TWorkerType>( ... )` to add it to that thread's worker list.

### Worker intervals
Workers also have a utility function for setting an interval at which the work should be done. This is expressed in milliseconds and you set it through calling `SpelSylt::CAsyncWorker::SetInterval(FWorkInterval)`. These do exactly what their name implies and ensures that the worker will not do any work until the set amount of time has passed since the last working time.

## Operations
_**TBD**_