---
UID: NF:gamingexperience.IsGamingFullScreenExperienceActive
title: IsGamingFullScreenExperienceActive function (gamingexperience.h)
description: Determines whether the gaming full screen experience is currently active.
tech.root: gamingfullscreen
ms.date: 11/24/2026
targetos: Windows
req.header: gamingexperience.h
req.target-type: Windows
req.target-min-winverclnt:
req.target-min-winversvr:
req.lib: Windowsapp.lib
req.dll: Gamemode.dll
f1_keywords:
 - IsGamingFullScreenExperienceActive
 - gamingexperience/IsGamingFullScreenExperienceActive
dev_langs:
 - c++
topic_type:
 - APIRef
 - kbSyntax
api_type:
 - DllExport
api_location:
 - api-ms-win-gaming-experience-l1-1-0.dll
 - gamemode.dll
api_name:
 - IsGamingFullScreenExperienceActive
---

## -description

Determines whether the gaming full screen experience is currently active.

## -returns

Type: **BOOL**

Returns **TRUE** if the gaming full screen experience is active. Otherwise, returns **FALSE**. The function also returns **FALSE** if the experience is not supported or its state cannot be determined.

## -remarks

Before calling this function, check whether its API set is implemented by calling [IsApiSetImplemented](/windows/win32/api/apiquery2/nf-apiquery2-isapisetimplemented) with `"api-ms-win-gaming-experience-l1-1-0"`. If the check returns **TRUE**, you can call the function. If it returns **FALSE**, do not call the function; continue without this functionality. Use this runtime availability check instead of checking a Windows version number.

API-set availability does not mean that the gaming full screen experience is supported or active on the device.

To distinguish device support from the active state, call [IsGamingFullScreenExperienceSupported](nf-gamingexperience-isgamingfullscreenexperiencesupported.md). A supported experience can be inactive.

The gaming full screen experience (FSE) is a Windows experience designed for gaming. When FSE is active, Windows can suppress desktop experiences, such as the taskbar and some startup apps, to provide a gaming-focused environment.

This function queries the Windows gaming experience state. It does not determine whether a particular game or application window is full screen.

The state can change after this function returns. To receive notifications when it changes, call [RegisterGamingFullScreenExperienceChangeNotification](nf-gamingexperience-registergamingfullscreenexperiencechangenotification.md). Query this function again when your callback runs.

### Examples

The following example checks API availability before querying the state.

```cpp
#include <windows.h>
#include <gamingexperience.h>
#include <apiquery2.h>
#pragma comment(lib, "windowsapp.lib")

BOOL IsFullScreenExperienceActiveIfAvailable()
{
    if (IsApiSetImplemented("api-ms-win-gaming-experience-l1-1-0"))
    {
        return IsGamingFullScreenExperienceActive();
    }

    return FALSE;
}
```

This example returns **FALSE** when the API set is unavailable; that result is distinct from querying a supported system and finding that FSE is inactive.

## -see-also

[IsGamingFullScreenExperienceSupported](nf-gamingexperience-isgamingfullscreenexperiencesupported.md)

[RegisterGamingFullScreenExperienceChangeNotification](nf-gamingexperience-registergamingfullscreenexperiencechangenotification.md)

[CanSetGamingFullScreenExperience](nf-gamingexperience-cansetgamingfullscreenexperience.md)

[SetGamingFullScreenExperience](nf-gamingexperience-setgamingfullscreenexperience.md)

[Game launchers and handhelds](https://docs.xbox.com/build/gdk-and-engines/handheld/handheld-launchers#full-screen-experience)
