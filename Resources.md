### Key Label Set

**Usage**
- Allows users to define a custom label for any [Key](https://docs.godotengine.org/en/stable/classes/class_%40globalscope.html#enum-globalscope-key).
- Not every label needs to be set. A blank label will return Godot's value.

**Functions**
- `get_label(event: InputEventKey) -> String`
  - Get the custom label for a key. If not set, return the default label.

***

### Mouse Label Set

**Usage**
- Allows users to define a custom label for any [MouseButton](https://docs.godotengine.org/en/stable/classes/class_%40globalscope.html#enum-globalscope-mousebutton).
- Not every label needs to be set. A blank label will return Godot's value.

**Functions**
- `get_label(event: InputEventMouseButton) -> String`
  - Get the custom label for a mouse button. If not set, return the default label.