In this tutorial we are going to build a simple application where the user can
click on a button and increment a counter.

## The data model

As in the previous tutorial, we're going to start designing what the data model
should look like. In our case it's going to be really simple:

```rust
use azul::prelude::*;
use azul::widgets::*;

struct CounterApplication {
    counter: usize,
}
```

Once your app grows beyond the hello-world case, you will possibly also store
UI-related information in here, i.e. how many pixels wide a certain window pane
is open and so on.

## Layout

The layout part is split in two parts: The CSS and the DOM tree. For rapid
development, azul has a XML-based mode which lets you iterate quickly on the
UI layout of new features and compile XML to Rust, so you don't have to suffer
the problem of long compile times which can hinder rapid UI development.
However, right now we will focus on doing it in pure Rust instead of mixed
Rust / XML. 

```rust
impl Layout for CounterApplication {
    fn layout(&self, _info: WindowInfo) -> Dom<Self> {
        let label = Label::new(format!("{}", self.counter)).dom();
        let button = Button::with_label("Update counter").dom()
            .with_callback(On::MouseUp, Callback(update_counter));

        Dom::new(NodeType::Div)
            .with_child(label)
            .with_child(button)
    }
}
```

Notice the `.dom()` function on the `Button` and the `Label`. This 
function name is just a convention - most standard widgets have a 
`.dom()` function, which converts the `Button` into a `Dom`. There
is no special trait for this because some functions need to take
additional parameters into account, for example the `Svg` widget
needs access to an `SvgCache` and access to the current window, since
it needs to manage and draw OpenGL and cache SVG polygon shapes.
However, not every widget needs the same type of parameters, so the 
`.dom()` function is simply a conventionally named function that
transforms the given widget into a DOM.

At its core, each `Dom` node holds a certain `NodeType`. There are
relatively few core node types:

- `Div` - a simple rectangle
- `Label` - holds a small string (not suited for large texts)
- `Text` - holds a `TextId` for caching larger amounts of text
- `GlTexture` - holds a callback to a rendering function that 
   yields an OpenGL texture
- `Image` - holds and image ID, kind of like `<img src="..." />` in HTML
- `Dom` - holds a sub-DOM (which is not the same as a child 
   DOM, we'll get into the difference later)

Any DOM node can be styled via CSS and the standard widgets simply
have special CSS class names attached to them - if you wanted to,
you could overwrite the layout of standard widgets, but for now,
we are going to leave everything at the default.

The goal here is to compose widgets / layouts by appending DOM
objects to each other. Abstractions such as the `Button` and 
`Label` can then be built on top of that, so instead of writing:

```rust
Dom::new(NodeType::Div)
.with_class("__azul-native-label")
.with_child(Dom::new(NodeType::Label("Hello".into())))
```

... we can write:

```rust
Label::new("Hello").dom()
```

... which is shorter and more descriptive. Through this mechanism you 
can build your UI by composition instead of inheritance, composing widgets
into your own widget types, so that you can build really high-level abstractions
and let the rest get handled by the widget itself.

This also allows you to dynamically show / hide widgets, based on the current
application state:

```rust
if self.should_show_component {
     Label::new("Component is shown!").dom()
} else {
     Label::new("Component is hidden!").dom()
}
```

Azul automatically hashes and diffs the `Dom` - while there is
a small performance hit for re-creating the `Dom` every frame, Rust is
fast enough that you'll likely never notice it.

Composing these widgets into a `Dom` can be done in several ways:

- `add_child(child_dom)` - appends the new DOM as a child to the current DOM
- `add_sibling(sibling_dom)` - appends the new DOM as a sibling 
- `x_list.iter().map(|x| Dom).collect()` - very good for lists / maps, appending each DOM node as a sibling to the previous one

Noticably the iterative approach has better performance than just doing 
an `.add_sibling()` for each element in the list, so if you have a 
list (e.g. let's say a news feed with a list of items), try using that.

For example:

```rust
(0..5).map(|number| Label::new(format!("{}", number + 1)).dom()).collect()
```
... will build a list with the numbers `1, 2, 3, 4, 5` in seperate labels.
Later on you can then layout this list horizontally or vertically or
however you like in CSS. Or you could do:

```rust
(0..5).map(|number| Dom {  
    class: if number % 2 == 0 { format!("even") } else { format!("odd") }
    node_type: NodeType::Div
    ... Default::default() 
}).collect()
```

... this would allow you to style the component from CSS based on even / 
odd-ness, for example to get alternating colors.

A thing to note is that the UI is thread-safe. While the `layout()`
function is active, no other thread has access to the data model. It is good 
practice to **not** cheat the borrow checker by using `Rc` or `RefCell` to update
your data model inside the `.layout()` function.

This should be enough information about the DOM, later on we'll get into
performance optimization, things to consider and best practices when working
with the `Dom`. For now, let's see how we can make our UI actually do something.

## Handling callbacks

To recap, here's what our app looks like right now:

```rust
use azul::prelude::*;
use azul::widgets::*;

struct CounterApplication {
    counter: usize,
}

impl Layout for CounterApplication {
    fn layout(&self, _info: WindowInfo) -> Dom<Self> {
        let label = Label::new(format!("{}", self.counter)).dom();
        let button = Button::with_label("Update counter").dom()
            .with_callback(On::MouseUp, Callback(update_counter));

        Dom::new(NodeType::Div)
            .with_child(label)
            .with_child(button)
    }
}
```

You might have already noticed the `.with_callback()` method with the mysterious 
`update_counter` argument. `update_counter` is the name of a function that we 
haven't written yet. Callbacks are internally function pointers, but they are not
the same as callbacks in other languages or frameworks, which is a defining difference
of azul. 

In many other frameworks, you do something like this (pseudocode):

```python
def main():
    my_gui = Gui()
    button = Button()
    button.set_onclick(print_hello)
    my_gui.add_button(button)
    my_gui.run()

def print_hello():
    print("Hello World")
```

... while this makes for very short Hello-World examples this model
has one big problem: Where is the application data being stored? 
How can the callback change the data of other widgets or communicate
between widgets (i.e. a text input updating a text label)? Many frameworks
leave this up as an "excercise to the reader", which leads to very crude
solutions involving static mutable data, global variables and 
complex inheritance hierarchies or meta-compilers that modify your source
code to make passing messages between widgets somewhat bearable.

Azul does a very simple thing: Since it already owns the entire data model,
it simply passes a mutable reference to the data model to any callback.
This means that any callback can change any component in the app model.
While this may sound scary and unmaintainable at first, in practice it works
very well due to Rusts mutability guarantees. Communication between widgets
works based on the shared memory of the data model, for example:

If we have a visual widget `TextInput` and a widget `Label`, they don't know
about each other. The `TextInput` only knows that it should update a `String`
in the data model, and the `Label` only knows that it shoul re-render a certain 
`String`. But there is no `label.set_text(text_input->get_current_text())`, 
because that would require the label to know about the text input field, 
thereby coupling them together.

A callback function has to have a certain signature (the arguments it takes):
It takes a mutable reference to the `AppState<T>` and a `WindowEvent` (which 
is not a traditional event like `MouseOver` or something like that, more on
that design choice later).

```rust
fn my_callback(state: &mut AppState<CounterApplication>, event: WindowEvent) -> UpdateScreen { /**/ }
```

The first thing you've probably noticed is that we don't have a `&mut CounterApplication`,
but rather a `&mut AppState<CounterApplication>`. Why is that? Early versions of azul had
exactly that, however, the problem with this came with drawing custom shapes and text. 
For that to work, you usually need access to resources that aren't part of your data model,
such as fonts or images. The `AppState` stores these resources and the `&mut` allows you
to dynamically load / unload fonts and images. 

Another reason is multithreading - earlier I mentioned that the data model is thread-safe.
The `AppState` stores an `Arc<Mutex<CounterApplication>>` - callbacks can start threads and
hand out a clone of that `Arc` to a different thread, meaning while a callback is running
and the data model isn't locked, it is possible that a different thread is currently modifying
the data model - but more on threads later. Some resources can be shared across threads
while others can't (specifically OpenGL drawing is not thread-safe). There are some things 
that you can only do on the main thread, and other things that you can offload to other threads.
This distinction led to the current design of handing an `&mut AppState<T>` to the callbacks,
not only a `&mut T`.

The callback returns an `UpdateScreen` enum. This serves as a performance optimization - 
if the returned value of all callbacks is set to `UpdateScreen::DontRedraw`, then azul
doesn't need to redraw the screen. Azul will automatically redraw the entire screen on
events such as window resizing. Redrawing the screen involves calling the `.layout()`
function again, so a general rule is that if your callback changes the visual contents
of the screen, it should return `UpdateScreen::Redraw`. Azul doesn't redraw the screen
more than necessary, so you shouldn't need to worry about potential performance concerns
- redrawing the screen often takes only 1 - 4 ms.

Right now, a callback needs to be wrapped in a `Callback` tuple-struct, because Rust 
has a few problems with copying and cloning generic function pointers. Additionally,
it enhances readability of the code, so it's likely to be kept in the framework anyways.

But let's look at our callback for the counter application:

```rust
fn update_counter(app_state: &mut AppState<MyDataModel>, _event: WindowEvent) -> UpdateScreen {
    app_state.data.modify(|state| state.counter += 1);
    UpdateScreen::Redraw
}
```

The main weirdness about this is the `.modify` function, which takes in a closure.
This is nothing but a syntax sugar for:

```rust
let lock = app_state.data.lock().unwrap();
lock.counter += 1;
// note: The lock (MutexGuard) is still in scope so the app data would still be locked here
```

Because I said earlier that the app data model is thread-safe and wrapped in an 
`Arc<Mutex<>>` - as long as you don't modify the data model, you shouldn't lock 
it, so that other threads can run. A good practice is to only lock the data model 
for the shortest amount of time possible. The `.modify()` function makes this easy 
because it unlocks the data model as soon as the callback is run. Another benefit
is that this makes your codebase easy to grep for points where the data model is
actually modified. However, you shouldn't use `.modify()` too often, since that
can degrade performance by having too many `.lock()` and `.unlock()` cycles.

## Unit testing our app

This is one of the places that azul shines at - because the callback is a simple
function, you can test in which places the callback modifies your data model. This
partly solves the problem of scalability: How do you, in a large application verify
what callbacks work correctly in any order? How do you know what data they modify,
what state they touch?

Azul allows (by default) that any callback modifies the whole application state.
This has the advantage that if one component has to talk to another component,
it doesn't need to know about the other component - both share the same data model.

```rust
#[test]
fn test_it_should_increment_the_button() {
    let mut app_state = AppState::new(CounterApplication { counter: 0 });
    my_button_click_handler(&mut app_state, WindowEvent::default());
    assert_eq!(app_state.data.lock().unwrap().counter, 1);
}
```

It is highly, **highly** recommended that you implement the `Default` trait on your
data model, because it makes the testing functions and initializing the data model
a lot easier:

```rust
let mut app_state = AppState::default();
my_button_click_handler(&mut app_state, WindowEvent::default());
assert_eq!(app_state.data.lock().unwrap().counter, 1);
```

and:

```rust
let mut app = App::new(AppState::default());
app.create_window(WindowCreateOptions::default(), Css::native());
app.run().unwrap();
```