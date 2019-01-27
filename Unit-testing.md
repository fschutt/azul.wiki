```rust
#[test]
fn test_layout_email_dom() {
    let dom = DataModel { is_email_sent: false }.layout();
    let arena = dom.arena.borrow();

    let expected = NodeType::Label(String::from("Send email"));
    let got = arena[arena[dom.root].first_child().unwrap()].data.data;

    assert_eq!(expected, got);
}
```

The inner workings of the DOM are only available in testing functions, not
regular code.

You might have noticed that a `CallbackInfo` gets passed to the callback.
This struct contains callback information that is necessary to determine what
item (of a bigger list, for example) was interacted with. Ex. if you have
100 list items, you don't want to write 100 callbacks for each one, but rather
have one callback that acts on which ID was selected. The `CallbackInfo`
gives you the necessary information to react to these events.