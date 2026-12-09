---
UID: NF:gamingexperience.UnregisterGamingFullScreenExperienceChangeNotification
title: UnregisterGamingFullScreenExperienceChangeNotification function (gamingexperience.h)
description: Unregisters a callback for gaming full screen experience state changes.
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
 - UnregisterGamingFullScreenExperienceChangeNotification
 - gamingexperience/UnregisterGamingFullScreenExperienceChangeNotification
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
 - UnregisterGamingFullScreenExperienceChangeNotification
---

## -description

Unregisters a callback for gaming full screen experience state changes.

## -parameters

### -param registration [in, out]

Type: **GAMING_FULL_SCREEN_EXPERIENCE_REGISTRATION**

The registration handle returned by [RegisterGamingFullScreenExperienceChangeNotification](nf-gamingexperience-registergamingfullscreenexperiencechangenotification.md).

A **NULL** handle has no effect. A non-**NULL** handle is no longer valid after it is unregistered. Do not reuse it or unregister it again.

The handle is passed by value. This function does not reset the caller's variable; set your stored handle to **NULL** after unregistering it.

## -returns

None.

## -remarks

Before calling this function, check whether its API set is implemented by calling [IsApiSetImplemented](/windows/win32/api/apiquery2/nf-apiquery2-isapisetimplemented) with `"api-ms-win-gaming-experience-l1-1-0"`. If the check returns **TRUE**, you can call the function with a registration handle obtained as described above. If it returns **FALSE**, do not call the function. Use this runtime availability check instead of checking a Windows version number. For an example, see [Gamingexperience.h header](index.md).

Call this function when your application no longer needs gaming full screen experience change notifications. The registration handle is not a kernel object handle; do not pass it to **CloseHandle**.

You can call this function from the registered callback.

> [!IMPORTANT]
> Do not assume that returning from this function means that every in-flight callback has completed. Coordinate callback shutdown and the lifetime of application-owned context data. Do not free context data, destroy objects used by callbacks, or unload code containing the callback while an in-flight callback can still access them.

## -see-also

[RegisterGamingFullScreenExperienceChangeNotification](nf-gamingexperience-registergamingfullscreenexperiencechangenotification.md)

[PGAMING_FULL_SCREEN_EXPERIENCE_CHANGE_ROUTINE](nc-gamingexperience-pgaming_full_screen_experience_change_routine.md)

[IsGamingFullScreenExperienceActive](nf-gamingexperience-isgamingfullscreenexperienceactive.md)
