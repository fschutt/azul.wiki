## What is two-way data binding?

Two way data binding (at least Azul's definition of it) is when a component (for this example
let's say a text field or a spreadsheet) can update it's own state (for example, to react to
key input or mouse events) **without** the user of the text field doing anything.

For example, a user could write a text field like this:

```rust
struct DataModel {
     text_field_string: String,
}

impl Layout for DataModel {
    fn layout(&self, _info: WindowInfo<Self>) -> Dom<Self> {
        Dom::new(NodeType::Label(self.text_field_string))
            .with_callback(On::KeyDown, Callback(update_text_field))
    }
}

fn update_text_field(state: &mut AppState<DataModel>, event: WindowEvent) -> UpdateScreen {
     let last_char = state.windows[event.window].get_keyboard_state().last_key;
     state.modify(|state| state.text_field_string.push(last_char));
     UpdateScreen::Redraw
}
```

However, this has some serious drawbacks - the **user** of the library has to write the 
`update_text_field` callback in his application code, because the callback needs access 
`state.text_field_string` - and how could this be abstracted, you can't access `<T>.text_field_string`
before you know what the generic type `T` is going to be. Traditional toolkits use inheritance here - 
if the user derives from the `TextInput` class, then the callback can access `<T>.text_field_string`,
but this also ties the inheriting class tightly to the `TextInput` (or use something like 
`ObservableProperty` in JavaFX). Dynamically typed languages can avoid this by essentially accessing fields
that don't exist at the time of writing the `TextInput` component, stringifying the fields of the component, 
accessing the field as `T["text_field_string"]`. This however, comes at a serious performance cost 
and the loss of strict typing.

The second problem is that you'd have to write a new callback for each text field you add. If you'd want
to make a second text field, you'd have to make a second callback, or possibly hack around this with macros.
There would be no way to  abstract this further, so if that would be the final solution, every 
library user would be required to copy-paste this code somewhere in his application in order 
to get just one text field working. Luckily, there is a way around this, however, the implementor of the 
`TextInput` has to use unsafe code in order to implement it. 

> ### **Important**
> The **creator** of the `TextInput` has to use unsafe code, but the **user** (the programmer 
> who instantiates the component in his application) does not. If certain guidelines are met 
> (described further below), any component can expose a perfectly safe interface that can't be misused.
>
> This document is only useful if you want to **creator** custom components, not if you just
> want to **use** them.

## Writing a text input yourself

For this example, we will write our own text input. Text input is the simplest way to explain 
and show how two-way data binding works. All standard-library widgets (such as `Spreadsheet`
and `Calendar`) are implemented in the same way, there isn't any special-casing for standard
widgets - every "standard widget" is a custom component in itself (which is a part of what 
makes azul stand out in terms of composability).

![Azul Default Callback Memory Model Stack Heap](https://raw.githubusercontent.com/maps4print/azul/master/doc/azul_default_callbacks_1.png)

![Azul Default Callback - Registering a new default callback](https://raw.githubusercontent.com/maps4print/azul/master/doc/azul_default_callbacks_2.png)

![Azul Default Callback - Invoking default callbacks](https://raw.githubusercontent.com/maps4print/azul/master/doc/azul_default_callbacks_3.png)