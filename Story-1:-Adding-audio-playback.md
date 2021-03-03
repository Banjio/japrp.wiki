# Task

Implement one or different audio backend to play an audio stream provided via an url. 

## Implementation

The audio backends are implemented in japrp/audio_backends and consist of one abstract base_class and currently 2 implementenations of the ABC. 

### VLC Backend

Uses the pyhton-vlc bindings &Rightarrow; So far supported all types of audio streams (mp3, acc, m3u, m8u) and is thus the standard but may be problematic when porting to other OS.

### PyQT5::QMediaPlayer 

Is the standard media player supplied by pyqt &Rightarrow; Should work on all OS and when we build it as standalone program but only supports .mp3 Streams.