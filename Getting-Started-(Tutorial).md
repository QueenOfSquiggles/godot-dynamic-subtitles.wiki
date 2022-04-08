# Getting started!
Implementing this add-on into a project should be incredibly simple, regardless of whether the project is new or already built.

I have used this addon in Godot 3.2, 3.3, and 3.4. It doesn't depend on too much so it _should_ be compatible with 3.X, but I haven't personally tested it.

## Downloads
You can always download the code from the [Releases Page](https://github.com/QueenOfSquiggles/godot-dynamic-subtitles/releases). Although there may be alternative options as well
### Alternative Downloads
[GodotExtra](https://godotextra.com/godot-dynamic-subtitles/)

# Really fast install & go

If you already have some `AudioStreamPlayer` nodes in existing scene trees, it is super easy to get them all set up for subtitles.

1. Open the scene that contains the `AudioStreamPlayer` nodes that you want subtitles on
2. Go to Project -> Tools -> "Generate SubtitleData in Scene"
    * This will add a `SubtitleData` node as a child to all `AudioStreamPlayer` nodes in the scene tree
3. The subtitle text/id is automatically populated with the name of your `AudioStreamPlayer` node, feel free to go through and change them to whatever you like
    * If you want to tweak more settings, refer to the [SubtitleData Node](https://github.com/QueenOfSquiggles/godot-dynamic-subtitles/wiki/SubtitleData-Node) page for more information
4. Go to Project -> Tools -> "Attach Event Scripts in Scene"
    * This will attach a script to all `AudioStreamPlayer` nodes in your scene tree that do not otherwise have a script attached. These scripts will allow the subtitles to work event-driven which greatly reduces the processing time for inactive subtitles (to roughly 0ms)
5. Play your `AudioStreamPlayer` nodes as you normally would, and the subtitle with the subtitle text you set should display.

![tool scripts preview](https://user-images.githubusercontent.com/8940604/162343226-780322a6-8c79-4f97-bf31-ec1b2144b9b0.png)

***

# Full procedure with explanations & pictures

## Overview of Steps
1. Download zipped archive of the addon
2. Extract addon folder into the addon folder of your project (Or create one if it doesn't already exist)
3. Enable the plugin in your Project Settings
4. Create an AudioStreamPlayer
5. Add a `SubtitleData` node as a child of the AudioStreamPlayer
6. Populate the exported settings in the AudioStreamPlayer with your preferences
7. Play the sound and it should work automatically!

# Steps
## Download zipped archive of the addon
![image0](https://user-images.githubusercontent.com/8940604/162102759-f49d776e-20eb-4263-a33d-373457946eac.png)
Here for an example I used version 1.1 but if there is a more recent version I highly recommend using that one.

## Extract addon folder into the addon folder of your project (Or create one if it doesn't already exist)
![image1](https://user-images.githubusercontent.com/8940604/162102828-ee7c667b-b502-4823-b25a-a594961eba58.png)

The addon folder needs to be created

![image2](https://user-images.githubusercontent.com/8940604/162102845-bd10d415-ad61-40c3-b454-6237c827c526.png)

The file is extracted into the filesystem (best to do with the OS)

![image3](https://user-images.githubusercontent.com/8940604/162102917-1b764052-99a5-4a7f-9d66-1b44d9e51980.png)

The filesystem in your project should look like this now

![image4](https://user-images.githubusercontent.com/8940604/162102974-64dfd444-6625-4842-8d1e-441b28b7ba41.png)
## Enable the plugin in your Project Settings
You need to click on Project -> Project Settings -> Plugins

![image5](https://user-images.githubusercontent.com/8940604/162103000-ecb13e35-b0c8-485d-ab3b-155c1b6bfc17.png)

![image6](https://user-images.githubusercontent.com/8940604/162103019-d417e891-9be9-4994-889e-62f32876b73d.png)

Make sure "Enabled" is checked like this

![image7](https://user-images.githubusercontent.com/8940604/162103042-9c054872-ccf5-4c70-9dec-da52ed98a52e.png)

If everything installed correctly, you should be able to see the `SubtitleData` node when you add a new node (Plus button or CTRL+A in scene tree view)

![image8](https://user-images.githubusercontent.com/8940604/162103064-7a492053-db2a-4ca0-9ccf-680116d043fa.png)

## Create an AudioStreamPlayer & add a `SubtitleData` node as a child of the AudioStreamPlayer

For my example I made a simple scene tree that demos the 3D subtitle. The MeshInstance is just to make it obvious where the audio is coming from

![image10](https://user-images.githubusercontent.com/8940604/162103158-32b3fe1a-9eb7-4bb7-86f7-dc3757377e05.png)

## Populate the exported settings in the AudioStreamPlayer with your preferences
Here are the options available to you. Refer to the [SubtitleData-Node page](https://github.com/QueenOfSquiggles/godot-dynamic-subtitles/wiki/SubtitleData-Node#exported-properties) for more details on what each of these properties details

![image9](https://user-images.githubusercontent.com/8940604/162103152-af3f7bb2-6ea1-4c30-8a4b-94998e060698.png)


These are the settings I used for the `AudioStreamPlayer`. I set it to autoplay so I didn't need to make any input logic to play the sound.

![image11](https://user-images.githubusercontent.com/8940604/162103380-ba04d1b8-692e-4dc2-abd4-5edd80726ca8.png)

## Play the sound and it should work automatically!

The subtitles system will take the `subtitle_key` from the `SubtitleData` node and display on screen using a `Label` node. If you chose to use tool scripts, the `subtitle_key` will automatically be set to whatever the name of the `AudioStreamPlayer` parent node was when the tool was run. Otherwise you can always go and edit it directly.   

Here is the subtitle with the default theme (Which uses a CC0 font made by Kenney)

![image12](https://user-images.githubusercontent.com/8940604/162103444-9df7f95a-c927-4040-9b61-67f2ce9ff12e.png)

# Possible Problems/Warnings

If you are using a default AudioStreamPlayer or a 2D/3D variant, it is likely that the Subtitles are running in "Process Mode" instead of "Event-Driven". More details are shown on the [Comparison Page](). But simply put, "Event-Driven" has significantly less overhead for SubtitleData nodes that are inactive and is therefore the recommended use. There is a warning in the editor's debugger from every SubtitleData node that detects that it is running in "Process Mode" like so:
![image](https://user-images.githubusercontent.com/8940604/162105101-57aa96dd-3b7f-4418-9548-3d806a061a29.png)

If you don't want to use "Event-Driven", then refer to the script edit that you can make to remove this warning.
Otherwise...
## Fixing the "call: SubtitleNode [...] will be running in process mode,..."
Reading the full warning, which is difficult on some displays, the recommended solution is to use the implemented tool script

### Using the Tool Script
There are two tool scripts added so far. They can be reached by going through Project -> Tools -> ???
They are "Generate Subtitle Data in Scene" and "Attach Event Scripts in Scene"
#### Generate Subtitle Data in Scene
Running this tool will iterate through the currently open scene tree and look for all AudioStreamPlayer nodes which do not currently have a SubtitleData child and add one. It also sets the subtitle text to the name of the AudioStreamPlayer so if your players are named in a cohesive manner, testing the subtitles should be fairly easy
 
#### Attach Event Scripts in Scene
Running this tool will iterate through the currently open scene tree and look for all AudioStreamPlayer nodes which have a SubtitleData child and do not have a script attached. A script is then attached that enables the EventDriven mode for the SubtitleData.

### Manually Attaching Scripts
You can attach the scripts manually if you know which one to attach.

| Player Type | Script Path |
| --- | --- |
| `AudioStreamPlayer` | res://addons/subtitles/scripts/ASP_Events.gd |
| `AudioStreamPlayer2D`* | res://addons/subtitles/scripts/ASP_2D_Events.gd |
| `AudioStreamPlayer3D` | res://addons/subtitles/scripts/ASP_3D_Events.gd |

* please note that 2D position data is not currently supported.

### Editing Existing Scripts
If for some reason the AudioStreamPlayer node you use already has a script attached, you can extend the script very simply.

All you need is an `audio_start` signal and for that signal to be emitted when the audio is played. Here is the (typed) code in GdScript.
```gdScript
signal audio_start

func play(start_time : float = 0.0) -> void:
	.play(start_time) # play parent's function
	emit_signal("audio_start") # emit signal
```
## Using Process Mode Without Warnings
This is the code for `SubtitleData`
![image](https://user-images.githubusercontent.com/8940604/162106357-49d07384-d449-4e0b-a868-8d7c02ef1f3a.png)

If you would like to remove the warning without using EventDriven (I highly recommend against this), then you can delete lines 44-46

So the `_ready` function will go from this:
```gdScript
func _ready() -> void:
	if parent.has_signal("audio_start"):
		parent.connect("audio_start", self, "trigger_audio_play")
		is_event_driven = true
		self.set_process(false)
	else:
		# if this is intended, feel free to delete the warning push
		push_warning("SubtitleNode [%s] will be running in process mode, use the 'Attach Event Scripts in Scene' tool to attach scripts to convert standard AudioStreamPlayers into event driven players. This will only work for built-in AudioStreamPlayer nodes" % get_path())
``` 

To this:

```gdScript
func _ready() -> void:
	if parent.has_signal("audio_start"):
		parent.connect("audio_start", self, "trigger_audio_play")
		is_event_driven = true
		self.set_process(false)
``` 
