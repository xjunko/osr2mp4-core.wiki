stuff happened so i had to create this just incase.

# Blank Error
...

# IndexOutOfRange
Usually happens when you're rendering a failed replay, changing the `endtime` (in the settings) before the fail part should fix this.

# Cannot start writing video, make sure your video fourcc...
## 1st fix
Enable the `ffmpeg video writer`. If you didn't have ffmpeg installed (which you probably did) refer to [**here**](https://github.com/FireRedz/osr2mp4-core/wiki/Links#ffmpeg).

## 2nd fix
In some rare case scenarios, osr2mp4 may fucked the path for the output folder, make sure to check it to see if it's right.



