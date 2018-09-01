## Timers

If you've ever had to develop a website with JavaScript, you might be familiar 
with the `setInterval` and `clearInterval` functions, which execute a callback 
every X milliseconds. Azul features a similar concept called "daemons" (similar
to Unix daemons, i.e. scripts or processes that run continouusly in the background),
but takes a different approach than JavaScript.

A daemon is simply a callback function that is run in the event loop. A daemon has
full mutable access to the data model and is equipped with an optional timeout (maximum
duration that the daemon should run) and a limiting duration (such as: run only every 
2 seconds). The callback of a daemon returns two values: `UpdateScreen` and `TerminateDaemon`.

`UpdateScreen` is - you guessed it - used to determine if the daemon has changed
any visually relevant data (and therefore the screen should be updated). `TerminateDaemon` 
is used to determine whether the daemon has finished (similar to `clearInterval`).

Additionally, daemons have a `DaemonId`, which can be used to identify instances 
of a daemon running, check if a daemon is currently running or terminate a daemon 
from the outside of the callback.

Daemons are always run on the main thread, before the callbacks are run - they 
shouldn't be used for IO or heavy calculation, rather they should be used as timers
or as things that should check / poll for something every X seconds.

## 

## Tasks

Tasks are self-terminating threads. When you start a `std::thread` in Rust, it doesn't
automatically join or free the thread when the `JoinHandle` goes out of scope.


