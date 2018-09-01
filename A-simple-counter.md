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

... which is shorter and more descriptive. Through this
mechanism you can build your UI by composition instead
of inheritance, composing larger and more complex
components together, for example a component `ChatMessage`.


## Handling callbacks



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