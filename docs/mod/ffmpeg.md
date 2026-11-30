---
url: /mod/ffmpeg.md
---
# x ffmpeg

This module prioritizes the use of the ffmpeg command in the environment

If the current environment does not have the ffmpeg command, the module will use the pixi module to quickly install and call ffmpeg in a way that does not affect the current environment.

## Examples

Converts video from mp4 format to avi format

```sh
x ffmpeg -i test.mp4 test.avi
```

Extract the sound from a video and save it as MP3

```sh
x ffmpeg -i test.mp4 -vn test.mp3
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x ffmpeg --](/mod/ffmpeg/--.md) | Run the 'ffmpeg' command directly |
