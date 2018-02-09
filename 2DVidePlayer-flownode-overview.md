![](https://pp.userapi.com/c841522/v841522104/66f58/_C39ay_Ry6g.jpg)

# Description
* This flownode used for playing video to screen (for logotypes/intro movies)

# Inputs
* `Play` - start play video to screen
* `Pause` - pause playing video
* `Resume` - resume paused video
* `Stop` - stop video
* `Filename` - video file name without extension and folder (all videos should be in `Videos` folder)
* `Preload File` - if set to true - before playing video will be download to memory
* `Loop File` - set it to true for looping video
* `Play In Editor` - set it to true for playing video in sandbox
* `Audio Track ID` - number audio track in video. Start from 0 (Can be used for changing audio for different language)
* `Is Skippable` - set it to true if video can be skipped by press enter/escape button
* `Can Be Paused` - set it to true if video can be paused/resumed by press space button

# Outputs
* `Start play` - execute when video start playing
* `Paused` - execute when video paused
* `Resumed` - execute when video resumed
* `Stopped` - execute when video stopped