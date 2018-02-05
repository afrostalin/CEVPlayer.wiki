# Step by step
* Download latest CryVideoPlugin release version [here](https://github.com/afrostalin/CryVideoPlugin/releases)
* Copy `CryVideoPlugin.dll`, `avutil-54.dll`, `swscale-3.dll` from `bin/win_x64` folder to you project bin folder

![](https://pp.userapi.com/c841631/v841631477/6496a/X7OIUYaQEZM.jpg)
* Also copy `avutil-54.dll`, `swscale-3.dll` to `CRYENGINE/bin/win_x64` folder

![](https://pp.userapi.com/c841631/v841631477/64972/SCIw_6QKwAQ.jpg)
* Include CryVideoPlugin in you .cryproject file
```bash
{
    "type": "EPluginType::Native",
    "path": "bin/win_x64/CryVideoPlugin.dll"
}
```
* Go to assets folder and create `Videos` folder
* Copy any video file in WebM format to `Videos` folder (You can get example crylogo.webm from archive "Assets/Videos/crylogo.webm")

![](https://pp.userapi.com/c841631/v841631477/64958/bm-7r8PiQmU.jpg)
* Start editor by you .cryproject file
* Open flowgraph window and create UIAction

![](https://pp.userapi.com/c841631/v841631471/63db4/wj8E8NlFRSM.jpg)
* Save it

![](https://pp.userapi.com/c841631/v841631477/64948/3k9NMXXzE2A.jpg)
* Create simple logic and save it. When system start - play you logo. See also flownode overview [here](https://github.com/afrostalin/CryVideoPlugin/wiki/2DVidePlayer-flownode-overview)

![](https://pp.userapi.com/c841631/v841631477/64951/NCeRbQE0H0g.jpg)
* Start you game and test it!

![](https://pp.userapi.com/c841631/v841631477/6497c/seIU5JnaR8k.jpg)