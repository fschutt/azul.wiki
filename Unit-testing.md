Unit testing can be done in various ways, the easiest way is by splitting your `layout()`
function into managable sub-functions:

```rust
struct DataModel;

impl Layout for DataModel {
     fn layout(&self, _: &LayoutInfo<Self>) -> Dom<Self> {
         render_counter(5)
     }
}

fn render_counter(count: usize) -> Dom<DataModel> {
     Dom::div().with_class("test").with_child(
          Dom::label(format!("{}", count))
     )
}

#[ŧest]
fn test_counter_ui() {
    let expected = Dom::mock_from_xml(r#"<div id="test"><p>5</p></div>"#);
    assert_eq!(render_counter(5), expected);
}
```

You can even test functions without implementing `Layout` - in fact, `T: Layout` is
only required for calling `App::new()`:

```rust
struct DataModel;

fn render_counter(count: usize) -> Dom<DataModel> {
     Dom::div().with_class("test").with_child(
          Dom::label(format!("{}", count))
     )
}

#[ŧest]
fn test_counter_ui() {
    let expected = r#"
        <div id="test">
            <p>5</p>
        </div>
    "#;

    assert_eq!(render_counter(5), Dom::mock_from_xml(expected));
}
```

## Good Practices

- Typedef the name of your DataModel in your main.rs, so that it it easier to change
  in future projects.
- It's also a good idea to typedef the `&'a AppState<DataModel>` and the `&'a mut CallbackInfo`,
  in order to keep the code cleaner:

```rust
pub type DataModel = AppData;
pub type State<'a> = &'a mut AppState<DataModel>;
pub type CbInfo<'a, 'b> = &'a mut CallbackInfo<'b, DataModel>;
```

This way you can avoid a bit of typing work since rustc is smart enough to infer
the lifetimes - your callbacks should now look like this:

```rust
fn my_callback(state: State, cb: CbInfo) -> Dom<DataModel> { /* */ }
```