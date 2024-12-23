### Base
  
All Autoloads provide the following signals, and functions.

**Signals**
- `settings_changed`
  - Called when any setting has been changed or loaded.
- `settings_loaded`
  - Called when all settings have been loaded from the user or default source.  

**Functions**
- `load_default_settings()`
- `load_user_settings()`
- `save_user_settings()`

***

### AudioSettings

**Supported Settings**
 - Volume

**Functions**
- `set_bus_volume(bus_index: int, value: float)`
- `get_bus_volume(bus_index: int) -> float`

***

### VideoSettings

**Supported Settings**
 - Window Mode
 - Resolution

**Variables**
- `_window_mode`: DisplayServer.WindowMode
- `_resolution`: Vector2i

**Functions**
- `set_resolution(value: Vector2i)`
- `get_resolution() -> Vector2i`
- `set_window_mode(value: DisplayServer.WindowMode)`
- `get_window_mode() -> DisplayServer.WindowMode`

***

### InputSettings

**Supported Settings**
 - Keybindings

**Signals**
- `editing_text_changed(text: String)`
  - Update text shown when editing key binding.
- `key_label_set_changed(set: KeyLabelSet)`
  - Update what Key Label Set is used when displaying key bindings.
- `mouse_label_set_changed(set: MouseLabelSet)`
  - Update what Mouse Label Set is used when displaying key bindings.

**Functions**
- `assign_event(action: String, event: InputEvent, index: int)`
  - Assign event to action at index. Index represents which slot (primary, secondary etc.) to edit.
- `unassign_event(action: String, index: int)`
  - Unassign event at index from action. Index represents which slot (primary, secondary etc.) to edit.
