SubtitleData nodes have two different modes for handling audio node events. There is the Event Driven which relies on custom signals, and the processed mode which checks every frame whether or not the audio stream player node has just started playing.

The node will attempt to setup event driven but will fall-back on processed mode. The following tradeoffs exist for each style.

| | Process Mode | Event Driven |
|--- | --- | --- |
|idle processing | ~1 ms per node | ~0 ms per node |
| ease of setup | minimal | requires custom script on all audio-stream-player nodes |
|requirements | parent node has "playing" boolean variable | parent has "audio_start" signal that passes no arguments |

