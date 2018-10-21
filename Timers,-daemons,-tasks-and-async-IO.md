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

The following example shows a daemon that updates the `state.stopwatch_time` field
based on the `state.stopwatch_start`:

```rust
fn timer_daemon(state: &mut MyDataModel, _app_resources: &mut AppResources) -> (UpdateScreen, TerminateDaemon) {
    state.stopwatch_time = Instant::now() - state.stopwatch_start;
    (UpdateScreen::Redraw, TerminateDaemon::Continue)
}
```

This timer, by itself, will count up towards infinity, but we can limit the timer to 
terminate itself after 5 seconds:

```rust
fn on_start_timer_btn_clicked(app_state: &mut AppState<MyDataModel>, _: WindowEvent<MyDataModel>) 
-> UpdateScreen 
{
    app_state.modify(|state| state.stopwatch_start = Instant::now());
    let daemon = Daemon::unique(DaemonCallback(timer_daemon))
                     .with_timeout(Duration::from_secs(5));
    app_state.add_daemon(daemon);
    UpdateScreen::Redraw
}
```

Now, in the `layout()` function, we can format our timer nicely:

```rust
impl Layout for TimerApplication {
    fn layout(&self, _: WindowInfo) -> Dom<Self> {

        let sec_total = self.stopwatch_time.as_secs();
        let min = sec_total / 60;
        let secs = sec_total % 60;
        let ms = self.stopwatch_time.subsec_millis();

        let current_time = Label::new(format!("{:02}:{:02}:{:02}", min, sec, ms)).dom();
        let start_button = Button::with_label("Start timer").dom()
                               .with_callback(On::Click, Callback(on_start_timer_btn_clicked));
        
        Dom::new(NodeType::Div)
            .with_child(current_time)
            .with_child(start_button)
    }
}
```

Here we have a fully featured stopwatch application - it's that easy. If the button is
clicked, a daemon will start that will automatically terminate itself after 5 seconds.
It will update the screen at the fastest possible framerate (since we haven't limited 
the interval of the daemon yet), so that might be something to improve.

Daemons are always run on the main thread, before the callbacks are run - they 
shouldn't be used for IO or heavy calculation, rather they should be used as timers
or as things that should check / poll for something every X seconds.

## Tasks

Tasks are a slight abstraction over self-terminating threads. When you start a 
`std::thread` in Rust, it doesn't automatically join or free the thread when the 
`JoinHandle` goes out of scope. Secondly, in a desktop application you don't really 
have the [C10k problem](https://en.wikipedia.org/wiki/C10k_problem) like you do with
web servers. For this reason, things like futures or tokio aren't entirely appropriate
for desktop applications - aside from the async ecosystem not being very stable 
(at the time of writing this) and difficult to learn.

The most likely reason you want to use a different thread is waiting for the disk or
database or network request to load a file, while still keeping your UI responsive.
A task callback takes two arguments: an `Arc<Mutex<T>>` and an extra `Arc<()>` - the latter
is necessary so that azul can determine if the thread has finished executing (when the
`Arc` is dropped, the thread is finished and azul can clean up by joining the thread). Please
simply ignore this argument and don't use it.

```rust
fn do_something_async(app_data: Arc<Mutex<DataModel>>, _: Arc<()>) {
    thread::sleep(Duration::from_secs(10));
    app_data.modify(|state| state.is_thread_finished = true);
}

fn start_thread_on_btn_click(app_state: &mut AppState<MyDataModel>, _: WindowEvent<MyDataModel>) 
-> UpdateScreen 
{
     app_state.add_task(connect_to_db_async, &[]);
     UpdateScreen::Redraw
}
```

A note: If you'd put the `thread::sleep` inside of the `.modify` closure, you'd block the main
thread from redrawing the UI. So please only use `modify` and lock the data when absolutely
necessary, i.e. when reading or writing data from / into the application data model. Also, after a
task is finished, the UI will always redraw itself, this should be configurable in the future
and is a work in progress.

Another weirdness to note are the `&[]` parameters in the `add_task()` call. These define daemons
(see above) that run (in order) immediately after the thread is finished. This is because when
working with multi-threaded data, there are often tasks that need to be done on the main thread
after the task has finished, like for example copying the newly received image data into a buffer
or something like that.

## Send or not Send?

It can happen that a data model can't be shared across threads. The easiest way to demonstrate this
is to use the `SvgCache` - since this cache stores OpenGL vertex buffers and OpenGL context aren't
thread-safe, the cache can't be shared across threads, even when it is wrapped inside of an `Arc<Mutex<>>`.
For this purpose, the `AppState` has a second function called `add_task_custom()`, that accepts 
thread-safe parts of your application, so you don't have to hand out references the **entire** data model, 
only the thread-safe subpart:

```rust
struct AppData {
    unsafe_cache: SvgCache<NotThreadSafeDataModel>,
    safe_subpart: Arc<Mutex<ImageDataCache>>,
}
```

Here, `SvgCache` isn't thread-safe, but `Arc<Mutex<ImageDataCache>>` is. This means we can clone the `Arc`
to the `ImageDataCache` and hand it to the task:

```rust
fn load_images_async(image_cache: Arc<Mutex<ImageDataCache>>, _: Arc<()>) {
    thread::sleep(Duration::from_secs(10)); // load images from network
    image_cache.modify(|cache| cache.images_have_loaded = true);
}

fn start_thread_on_btn_click(app_state: &mut AppState<AppData>, _: WindowEvent<AppData>) 
-> UpdateScreen
{
     app_state.add_task_custom(load_images_async, &[]);
     UpdateScreen::DontRedraw
}
```

As future work, it isn't acknowledged that it isn't very ergonomic to manage data models in this way, since
there is a high chance that your data model ends up being `!Send`. However, right now this is the only way
to satisfy the thread safety guarantees.

Note that you can use `.modify` on any `Arc<Mutex<T>>`, which we make use of in the above call 
to `image_cache.modify()`.

## Summary

In this chapter you've learned how to use timers, async IO and handle thread-safe and non-thread safe data
within your data model.