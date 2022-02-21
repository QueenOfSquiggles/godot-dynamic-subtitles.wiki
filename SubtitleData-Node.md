The `SubtitleData` node is the backbone of the subtitles system.
## Initial Setup
Assuming the plugin is installed and enabled, you can simply add a `SubtitleData` node as a child of any `AudioStreamPlayer` or any variant such as AudioStreamPlayer3D. This node will automatically detect and trigger based off of what information is available on its parent node. It may cause errors if the node is attached to a node not recognized as an audio player node. There are some tool buttons that perform monotonous tasks automatically. 

## Exported Properties
| Name | Type | Description |
| --- | --- | :--- |
| subtitle_key | String | a string key for the subtitle. There are some formatting specifications detailed later |
| subtitles_padding | float | the time in seconds to add/subtract from the length of the audio stream time. This can make the subtitle appear for shorter or longer than the played audio depending on need. |
| is_character_dialogue | boolean | marks the subtitle as a character dialogue which passes it to the character dialogue subtitle layer regardless of position data. This will ensure the subtitle is shown to the player in a consistent location and is queued to ensure the player can read all of the dialogue subtitles. The queuing system may affect time accuracy of certain subtitles if many character dialogue subtitles are played at the same time |
| subtitle_position_override | NodePath | A node path to another node of the same position type (2D or 3D) that the subtitle will derive position from. This is intended to be used for scenes where a certain object makes a noise but the actual position of the object is somewhere else. |
| subtitle_theme_override | Theme | A theme resource that overrides the theme for this subtitle only. This allows different subtitles to use a different theme style to denote specific information to the player. |

## Subtitle Key Formatting

The subtitle key is intended to be used alongside Godot's built-in [Internationalization System](https://docs.godotengine.org/en/stable/tutorials/i18n/internationalizing_games.html). However, it is simply the text that is passed, unchanged, to the `Label` node used internally. In case of a jam game or if there is no intention for translating the game in the future, the literal text intended to display can be written into the key variable. Keepo wary of ":" because it is a special character used for splitting the string for character names.

### Character Names

Optionally, a subtitle can be constructed with a charactcer's name above the subtitle. The format is `character_name:subtitle_key`. 


## Tool Buttons

Under `Project -> Tools` there are two options for this addon. One adds SubtitleData nodes to all recognized audio player nodes. The other attaches a script for enabling event driven subtitles to all viable audio player nodes (Built-in audio player nodes that do not currently have a script attached). Both of these tools operate on the entire scene at once.