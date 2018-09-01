## WebRender and OpenGL

The general concept of interacting between OpenGL and webrender is conceptually simple - you draw to a texture,
hand it to webrender and webrender draws it when necessary. What can be quite confusing however, is the
way that the process of drawing to an OpenGL texture is structured. 

The general problem is that if we'd allow directly pushing a `Texture` into the DOM, there would be no way of
knowing how large that texture needs to be, which is important for aspect ratio correction and preventing 
stretched / blurry textures. Because of this, you can instead push a `GlTextureCallback`, which contains a
function pointer to a function that, given the app state + the width and height of the layouted rectangle,
generates a texture. This way we can run the layout step first, then draw the texture based on the now-layouted 
rectangle.

A general OpenGL texture call looks something like this:

```rust
fn render_texture(state: &OpenGlAppState, info: WindowInfo, width: usize, height: usize) -> Option<Texture> {
    let mut texture = info.window.create_texture(width as u32, height as u32);
    texture.as_surface().clear_color(0.0, 1.0, 0.0, 1.0);
    Some(texture)
}

impl Layout for OpenGlAppState {
    fn layout(&self, _info: WindowInfo) -> Dom<Self> {
        Dom::new(NodeType::GlTexture(render_texture))
    }
}
```

This should give you a window with a green texture spanning the entire window. Remember than if a `Div` isn't
limited in width / height, it will try to fill its parent, in this case the entire window. Try adding another
`Div` and laying them out horizontally in CSS and you'll start to see why this approach to OpenGL was chosen.

## Raw OpenGL

For ease of use, azul exposes primitives of the `glutin` library, which provide functions, such as for example `.clear_color()` - usually it's easier to work with that than with raw OpenGL - glutin provides primitives for 
GLSL shader compilation and linking.

Right now OpenGL is the only supported backend and that will probably stay this way in the future - since webrender
is only portable to platforms that can target OpenGL, it wouldn't make sense to support other rendering backends,
since webrender, the main appeal of this entire library, wouldn't run on them. There are experiments of porting 
webrender to Vulkan / DirectX or Metal, however these are, as the name implies, experimental indeed.