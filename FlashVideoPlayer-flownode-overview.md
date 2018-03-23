![](https://pp.userapi.com/c847019/v847019159/86fc/Zp3c_FYZPEY.jpg)

# Description
* This flownode used for playing video to flash movie clip. 

# Inputs
* `Play` - start play video to texture
* `Pause` - pause playing video
* `Resume` - resume paused video
* `Stop` - stop video
* `Filename` - video file name without extension and folder (all videos should be in `Videos` folder)
* `Out Texture Name` - output texture name. **Need start from $**. Example : `$videotest`
* `Flash Movie Clip` - movie clip name for streaming video
* `Instance ID` - flash instance id
* `Preload File` - if set to true - before playing video will be download to memory
* `Loop File` - set it to true for looping video
* `Play In Editor` - set it to true for playing video in sandbox

# Outputs
* `Start play` - execute when video start playing
* `Paused` - execute when video paused
* `Resumed` - execute when video resumed
* `Stopped` - execute when video stopped