* [Install plugin](https://github.com/afrostalin/CryVideoPlayer/wiki/Installing)
* Clone/Download source code from github
* Add to you project includes video player includes ("Includes" folder in root)
* Create new class for work with plugin. Example : 
```bash
#pragma once

struct IVideoPlugin;
struct IVideoPlayerEventListener;

class CVideoPluginIntegration
{
public:
	CVideoPluginIntegration();
	~CVideoPluginIntegration();
public:
	void Play2DVideo(const char * videoName, bool preload = false, bool looped = false, int audioTrack = 0,
		bool isSkippable = false, bool canBePaused = false, IVideoPlayerEventListener* pVideoPlayerListener = nullptr);
	void Pause2DVideo();
	void Resume2DVideo();
	void Stop2DVideo();
	bool Is2DVideoCurrentlyPlaying();
public:
	bool IsInit() const { return m_isInit; };
private:
	IVideoPlugin* pVideoPlugin;
	bool          m_isInit;
};
```

* Get plugin in constructor 

```bash
#include "StdAfx.h"
#include "VideoPluginIntegration.h"

#include <CryExtension/ICryPluginManager.h>
#include <VideoPlugin/IVideoPlugin.h>

#define TITLE "[CVideoPluginIntegration] "

CVideoPluginIntegration::CVideoPluginIntegration()
	: pVideoPlugin(nullptr)
	, m_isInit(false)
{
	if (gEnv->IsDedicated())
		return;

	if (ICryPluginManager* pPluginManager = gEnv->pSystem->GetIPluginManager())
	{
		if (IVideoPlugin* pPlugin = pPluginManager->QueryPlugin<IVideoPlugin>())
		{
			pVideoPlugin = pPlugin;

			if (pVideoPlugin == nullptr)
			{
				CryWarning(VALIDATOR_MODULE_NETWORK, VALIDATOR_ERROR, TITLE "Error init video plugin - Can't get plugin interface pointer!");
			}
			else
			{
				CryLog(TITLE "Video plugin integration sucssefully loaded");
				m_isInit = true;
			}
		}
		else
			CryWarning(VALIDATOR_MODULE_NETWORK, VALIDATOR_ERROR, TITLE "Error init video plugin integration - Can't get plugin!");
	}
	else
		CryWarning(VALIDATOR_MODULE_NETWORK, VALIDATOR_ERROR, TITLE "Error init video plugin - Can't get factory!");
}
```

* Add logic for base functions
```bash
void CVideoPluginIntegration::Play2DVideo(const char * videoName, bool preload, bool looped, int audioTrack, bool isSkippable, bool canBePaused, IVideoPlayerEventListener * pVideoPlayerListener)
{
	if (gEnv->IsDedicated())
		return;

	if (pVideoPlugin != nullptr)
	{
		pVideoPlugin->Play2DVideo(videoName, preload, looped, audioTrack, isSkippable, canBePaused, pVideoPlayerListener);
	}
	else
	{
		CryWarning(VALIDATOR_MODULE_NETWORK, VALIDATOR_ERROR, TITLE "Can't play 2D video because video plugin not loaded");
	}
}

void CVideoPluginIntegration::Pause2DVideo()
{
	if (gEnv->IsDedicated())
		return;

	if (pVideoPlugin != nullptr)
	{
		pVideoPlugin->Pause2DVideo();
	}
	else
	{
		CryWarning(VALIDATOR_MODULE_NETWORK, VALIDATOR_ERROR, TITLE "Can't pause 2D video because video plugin not loaded");
	}
}

void CVideoPluginIntegration::Resume2DVideo()
{
	if (gEnv->IsDedicated())
		return;

	if (pVideoPlugin != nullptr)
	{
		pVideoPlugin->Resume2DVideo();
	}
	else
	{
		CryWarning(VALIDATOR_MODULE_NETWORK, VALIDATOR_ERROR, TITLE "Can't resume 2D video because video plugin not loaded");
	}
}

void CVideoPluginIntegration::Stop2DVideo()
{
	if (gEnv->IsDedicated())
		return;

	if (pVideoPlugin != nullptr)
	{
		pVideoPlugin->Stop2DVideo();
	}
	else
	{
		CryWarning(VALIDATOR_MODULE_NETWORK, VALIDATOR_ERROR, TITLE "Can't stop 2D video because video plugin not loaded");
	}
}

bool CVideoPluginIntegration::Is2DVideoCurrentlyPlaying()
{
	if (pVideoPlugin != nullptr)
	{
		return pVideoPlugin->Is2DVideoCurrentlyPlaying();
	}
	else
	{
		CryWarning(VALIDATOR_MODULE_NETWORK, VALIDATOR_ERROR, TITLE "Can't get info about 2D video because video plugin not loaded");
	}

	return false;
}
```
* Create instance you class 
```bash
m_pVideoPluginIntegration = new CVideoPluginIntegration();
```

* Use it for playing video
```bash
g_pGame->GetVideoPluginIntegration()->Play2DVideo("logo", true, false, 0, false, false, this);
```