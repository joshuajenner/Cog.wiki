## Get Started
Enabling the plugin adds multiple Autoload scripts for common settings found in games.
- VideoSettings from `video_settings.tscn`
- AudioSettings from `audio_settings.gd`
- InputSettings from `input_settings.gd`
  
The Autoloads will try to load and apply user settings on startup.  
If user settings are not found, the default settings are saved as user settings.  
  
Default settings can be set for:
 - Video Settings in `video_settings.tscn`.  
 - Audio Settings in the Audio Bottom Panel (Alt+A) in the Editor.  
 - Input Settings in Project > Project Settings > Input Map.
  
  
The Classes extend Control nodes so they can interact with the Autoloads.  
 
## Directory
- [Autoloads](https://github.com/joshuajenner/Cog/wiki/Autoloads)
- [Classes](https://github.com/joshuajenner/Cog/wiki/Classes)
- [Resources](https://github.com/joshuajenner/Cog/wiki/Resources)
