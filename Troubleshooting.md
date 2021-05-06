stuff happened so i had to create this just incase.

# Blank Error
The skin you're using have a bad audio files, usually caused by a fucked blank audio in some cyperdark's skins. <br/>
Replacing those file with a actual blank audio with audacity should fix the problem. <br/>

## Common broken audio files
* soft-slidertick
* soft-sliderwhistle
* soft-sliderslide
* normal-sliderwhistle
* normal-sliderslide
* drum-sliderslide

# IndexOutOfRange
Reduce the `End Time` bar in the osr2mp4 options until you find where you failed, it should fix if your problem is trying to render a failed replay.


# Cannot start writing video, make sure your video fourcc...
## 1st fix
Enable the `ffmpeg video writer` in the settings. <br/>
If you didn't have ffmpeg installed (which you probably did) refer to [**here**](https://github.com/FireRedz/osr2mp4-core/wiki/Links#ffmpeg).

## 2nd fix
In some rare case scenarios, osr2mp4 may fucked the path for the output folder, make sure to check it to see if it's right.


# osr2mp4 using default skin sound instead of skin's
Re-export the audio files with audacity should fix the problem
