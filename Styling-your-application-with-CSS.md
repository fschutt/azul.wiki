Azul has default visual styles that mimic the OS-native style.
However, you can overwrite parts (or everything) with your custom CSS styles:

```rust
let default_css = Css::native();
let custom_css = Css::new_from_str(include_str!("my_custom.css")).unwrap();
let both_combined = format!("{}{}", NATIVE_CSS, include_str!("my_custom.css"));
let both_combined_css = Css::new_from_str(&both_combined ).unwrap();
```

Note that we have to prepend the `NATIVE_CSS`, since the parser works from
top to bottom - every style of the builtin styles can be overwritten this way,
there is nothing inherently special about the built-in styles.

The only thing special about the native styles is that their CSS class names
all start with `__azul-native`, i.e. `__azul-native-button` for styling 
buttons, etc. If you want to override the styles of these built-in classes,
you simply need to create a new class in your `my_custom.css` file that has
the same CSS class name and any property of the default style will be overwritten.

## Supported CSS attributes

This is a list of CSS attributes that are currently implemented. They work in
the same way as on a regular web page, except if noted otherwise:

- `border-radius`
- `background-color`
- `color`
- `border`
- `background`                              [see #1]
- `font-size`
- `font-family`                             [see #1]
- `box-shadow`
- `line-height`
- `width`, `min-width`, `max-width`
- `height`, `min-height`, `max-height`
- `align-items`                             [see #2]
- `overflow`, `overflow-x`, `overflow-y`
- `text-align`                              [see #3]
- `flex-direction`

Notes:

1. `image()` takes an ID instead of a URL. Images and fonts are external resources
    that have to be cached. Use `app.add_image("id", my_image_data)` or
    `app_state.add_image()`, then you can use the `"id"` in the CSS to select
    your image.
    If an image is not present on a displayed div (i.e. you added it to the CSS,
    but forgot to add the image), the following happens:
    - In debug mode, the app crashes with a descriptive error message
    - In release mode, the app doesn't display the image and logs the error
2.  Currently `align-items` is only implemented to center text vertically
3.  Justified text is not (yet) supported

## Layout system

TODO: Explain how the layout works

## Dynamic CSS properties

You can override CSS properties from Rust during runtime, but after every frame
the modifications are cleared again. You do not have to "unset" a CSS style once the
state of your application changes. Example:

```rust
struct Discord { light_theme: bool }

impl Layout for Discord {
    fn layout(&self, _: WindowInfo) -> Dom<Discord> {
        Dom::new(NodeType::Div)
            .with_class("background")
            .with_event(On::MouseOver, Callback(mouse_over_window))
    }
}

fn mouse_over_window(_: &mut AppState<Discord>, window: WindowEvent) -> UpdateScreen {
    window.css.set("theme_background_color", ("color", "#fff")).unwrap();
    UpdateScreen::Redraw
}

fn main() {
    let css = Css::new_from_string("
        .hovered {
            color: [[ theme_background_color | #333 ]];
        }
    ").unwrap();
    let mut app = App::new(Discord { light_theme: false })
    app.create_window(WindowCreateOptions::default(), css).unwrap();
    app.run().unwrap();
}
```

The `[[ variable | default ]]` denotes a "dynamic CSS property". If the
`theme_background_color` variable isn't set for this frame, it will use the
default. The reason why the CSS state is unset on every frame is to prevent
forgetting to unset it. Especially with highly conditional styling, this
can easily lead to bugs (i.e. only set this button to green if a certain setting
is set to true, but not if today is Wednesday).

The second reason is to make CSS properties testable, i.e. in the same way that
you can test state properties, you can test CSS properties. Azuls philosophy is
that the state of the previous frame never affects the current frame. Only the
data model can affect the visual content, there is no `.setBackground("blue")`
because at some point, you'd have to write a function to un-set the background
again - this stateful design can quickly lead to visual bugs.

## Remarks

1. Any measurements can be given in `px`, `pt` or `em`. `pt` does not
   respect high-DPI scaling, while `em` and `px` do. The default is `1em` =
   `16px * high_dpi_scale`
2. CSS rules are (within a block), parsed from top to bottom, ex:
   ```css
   #my_div {
       background: image("Cat01");
       background: linear-gradient("");
   }
   ```
   This will draw a linear gradient, not the image, since the `linear-gradient` rule
   overwrote the `image` rule.
3. Maybe the most important thing, cascading is currently extremely buggy,
   the best result is done if you do everything via classes / ids and not mix them:
   ```css
   /* Will work */
   .general .specific .very-specific { color: black; }
   /* Won't work */
   .general #specific .very-specific { color: black; }
   ```

The CSS parser currently only supports CSS 2.1, not CSS3 attributes. Animations
are not done in CSS, but rather by using dynamic CSS properties (see above)