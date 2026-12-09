---
UID: NF:gamingexperience.IsGamingFullScreenExperienceSupported
title: IsGamingFullScreenExperienceSupported function (gamingexperience.h)
description: Determines whether the device is capable of entering and exiting the gaming full screen experience.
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
 - IsGamingFullScreenExperienceSupported
 - gamingexperience/IsGamingFullScreenExperienceSupported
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
 - IsGamingFullScreenExperienceSupported
---

## -description

Determines whether the device is capable of entering and exiting the gaming full screen experience.

## -returns

Type: **BOOL**

Returns **TRUE** if the device is capable of entering and exiting the gaming full screen experience. Otherwise, returns **FALSE**. The function also returns **FALSE** if support cannot be determined.

## -remarks

Before calling this function, check whether its API set is implemented by calling [IsApiSetImplemented](/windows/win32/api/apiquery2/nf-apiquery2-isapisetimplemented) with `"api-ms-win-gaming-experience-l1-1-0"`. If the check returns **TRUE**, you can call the function. If it returns **FALSE**, do not call the function; continue without this functionality. Use this runtime availability check instead of checking a Windows version number.

API-set availability means that the API can be called, not that the gaming full screen experience is supported on the device.

This function checks device capability, not the user's preference. Checks may include software licensing policy and device type. A **TRUE** result does not mean that the user has enabled the setting that allows the experience.

A **TRUE** result does not mean that the experience is active. Call [IsGamingFullScreenExperienceActive](nf-gamingexperience-isgamingfullscreenexperienceactive.md) to query the active state. Call [CanSetGamingFullScreenExperience](nf-gamingexperience-cansetgamingfullscreenexperience.md), subject to its access requirements, to check caller eligibility before offering controls that change the state. Always handle errors from [SetGamingFullScreenExperience](nf-gamingexperience-setgamingfullscreenexperience.md).

This function does not require the gaming app extension or the `Microsoft.appCategory.gamingHome_8wekyb3d8bbwe` capability on any device.

### Examples

The following example checks API availability before querying device support.

```cpp
#include <windows.h>
#include <gamingexperience.h>
#include <apiquery2.h>
#pragma comment(lib, "windowsapp.lib")

BOOL IsFullScreenExperienceSupportedIfAvailable()
{
    if (IsApiSetImplemented("api-ms-win-gaming-experience-l1-1-0"))
    {
        return IsGamingFullScreenExperienceSupported();
    }

    return FALSE;
}
```

The example returns **FALSE** if the API set is unavailable or the support query returns **FALSE**. It does not distinguish these cases.

## -see-also

[Gamingexperience.h header](index.md)

[IsGamingFullScreenExperienceActive](nf-gamingexperience-isgamingfullscreenexperienceactive.md)

[CanSetGamingFullScreenExperience](nf-gamingexperience-cansetgamingfullscreenexperience.md)

[SetGamingFullScreenExperience](nf-gamingexperience-setgamingfullscreenexperience.md)
