![](https://pp.userapi.com/c840029/v840029793/743ed/ns9wl7KwJ5I.jpg)

# Description
* This flownode used for playing video to screen (for logotypes/intro movies)

# Inputs
* `Play` - trigger for start play video to screen
* `Pause` - trigger for pause playing video
* `Resume` - trigger for resume paused video
* `Stop` - trigger for stop video
* `Filename` - video file name without extension and folder (all videos should be in `Videos` folder)
* `Preload File` - if set to true - before playing video will be download to memory
* `Loop File` - set it to true for looping video
* `Play In Editor` - set it to true for playing video in sandbox
* `Audio Track ID` - number audio track in video. Start from 0 (Can be used for changing audio for different language)
* `Is Skippable` - set it to true if video can be skipped by press enter/escape button
* `Can Be Paused` - set it to true if video can be paused/resumed by press space button

# Outputs
* `Start play` - executed when video start playing
* `Paused` - executed when video paused
* `Resumed` - executed when video resumed
* `Stopped` - executed when video stopped