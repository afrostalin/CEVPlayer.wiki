* Download latest CEVPlayer release version [here](https://github.com/afrostalin/CryVideoPlayer/releases) or in [marketplace](https://www.cryengine.com/marketplace/cryvideo-plugin)
* Copy `CEVPlayer.dll`, `avutil-54.dll`, `swscale-3.dll` from `bin/win_x64` folder to you project bin folder

![](https://pp.userapi.com/c847019/v847019247/9077/4oBCJoTtyWY.jpg)
* Also copy `avutil-54.dll`, `swscale-3.dll` to `CRYENGINE/bin/win_x64` folder

![](https://pp.userapi.com/c847019/v847019247/9092/nsOpdhPn9ZI.jpg)
* Include CEVPlayer.dll in you .cryproject file
```bash
{
    "type": "EPluginType::Native",
    "path": "bin/win_x64/CEVPlayer.dll"
}
```
![](https://pp.userapi.com/c847019/v847019247/909a/roeUSL6rPf8.jpg)
* Go to assets folder and create `Videos` folder
* Copy any video file in WebM format to `Videos` folder (You can get example `crylogo.webm` from archive `Assets/Videos/crylogo.webm`)

![](https://pp.userapi.com/c841631/v841631477/64958/bm-7r8PiQmU.jpg)