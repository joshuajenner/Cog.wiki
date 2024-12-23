### Key Bind Button
extends [Button](https://docs.godotengine.org/en/stable/classes/class_button.html)

**Usage**
- Allows the user to edit keybindings for a particular action.
- Click on the button to start editing, then press any keyboard or mouse button to set the event.

**Variables**
- `action`: String
- `index`: int
  - Set to 0 for the primary binding. 1 for a secondary binding etc.
- `editing_text`: String
  - Text to display in the button when editing.
- `cancel_action`: String
  - Action that will cancel editing.
- `delete_action`: String
  - Action that will delete the current event when editing.
- `key_label_set`: KeyLabelSet
  - Define custom text for keyboard bindings.
- `mouse_label_set`: MouseLabelSet
  - Define custom text for mouse button bindings.


**Functions**
- `_ready()`
  - Asserts that `action`, `cancel_action`, and `delete_action` exist in the Input Map.
  - Connects to the following signals in [InputSettings](https://github.com/joshuajenner/Cog/wiki/Autoloads#inputsettings):
    - `settings__changed`
    - `editing_text_changed(text: String)`
    - `key_label_set_changed(set: KeyLabelSet)`
    - `mouse_label_set_changed(set: MouseLabelSet)`
- `set_ready()`
  - Display current keybinding.
- `set_editing()`
- `set_key_label_set(set: KeyLabelSet)`
- `set_mouse_label_set(set: MouseLabelSet)`

***
### Resolution Select
extends [OptionButton](https://docs.godotengine.org/en/stable/classes/class_optionbutton.html)

**Usage**
- Allows the user to choose from a list of resolutions.
- Applies the new resolution on selection.

**Variables**
- `_resolutions`: Array[Vector2i]
  - Edit to change which resolutions the user can select.

**Functions**
- `_ready()`
  - Loads items in `_resolutions` as the selectable options.
  - Connects to the [VideoSettings](https://github.com/joshuajenner/Cog/wiki/Autoloads#videosettings) `settings_loaded` signal.

***

### Volume Slider
extends [HSlider](https://docs.godotengine.org/en/stable/classes/class_hslider.html)

**Usage**
- A valid Audio Bus must be set.
- Allows the user to adjust the volume of an Audio Bus.
- Applies the new volume on drag ended.

**Variables**
- `audio_bus`: String
  - The name of the Audio Bus to be adjusted. Must match one set in the Audio Panel or an error will be thrown.

**Functions**
- `_ready()`
  - Gets the bus index based on `audio_bus`.
  - Sets the slider properties `max_value` to 1, and `step` to 0.01.
  - Connects to the [AudioSettings](https://github.com/joshuajenner/Cog/wiki/Autoloads#audiosettings) `settings_loaded` signal.

***

### Window Mode Select
extends [OptionButton](https://docs.godotengine.org/en/stable/classes/class_optionbutton.html)

**Usage**
- Allows the user to choose from a list of Window Modes.
- Applies the new Window Mode on selection.

**Variables**
- `_window_modes`: Dictionary
  - Edit to change which [Window Modes](https://docs.godotengine.org/en/stable/classes/class_displayserver.html#enum-displayserver-windowmode) the user can select.

**Functions**
- `_ready()`
  - Loads items in `_window_modes` as the selectable options.
  - Connects to the [VideoSettings](https://github.com/joshuajenner/Cog/wiki/Autoloads#videosettings) `settings_loaded` signal.
