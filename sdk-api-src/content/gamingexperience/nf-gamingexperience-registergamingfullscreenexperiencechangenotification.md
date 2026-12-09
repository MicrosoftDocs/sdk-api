---
UID: NF:gamingexperience.RegisterGamingFullScreenExperienceChangeNotification
title: RegisterGamingFullScreenExperienceChangeNotification function (gamingexperience.h)
description: Registers a callback to receive notifications when the gaming full screen experience state changes.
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
 - RegisterGamingFullScreenExperienceChangeNotification
 - gamingexperience/RegisterGamingFullScreenExperienceChangeNotification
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
 - RegisterGamingFullScreenExperienceChangeNotification
---

## -description

Registers a callback to receive notifications when the gaming full screen experience state changes.

## -parameters

### -param routine [in]

Type: **PGAMING_FULL_SCREEN_EXPERIENCE_CHANGE_ROUTINE**

A pointer to an application-defined [PGAMING_FULL_SCREEN_EXPERIENCE_CHANGE_ROUTINE](nc-gamingexperience-pgaming_full_screen_experience_change_routine.md) callback. This parameter must not be **NULL**.

### -param context [in, optional]

Type: **PVOID**

An application-defined value passed to the callback. This parameter can be **NULL**. Keep any data referenced by this value valid while callbacks can access it.

### -param registration [out]

Type: **GAMING_FULL_SCREEN_EXPERIENCE_REGISTRATION***

A pointer to a variable that receives an opaque registration handle. This parameter must not be **NULL**.

Pass a non-**NULL** returned handle to [UnregisterGamingFullScreenExperienceChangeNotification](nf-gamingexperience-unregistergamingfullscreenexperiencechangenotification.md) when notifications are no longer needed.

If the gaming full screen experience is not supported, the function returns **S_OK** and sets this output to **NULL**. No callback is registered in that case.

## -returns

Type: **HRESULT**

Returns **S_OK** if the operation succeeds, or a failure **HRESULT** otherwise.

A successful return does not by itself indicate that a callback was registered. Check that *registration* is non-**NULL**.

## -remarks

Before calling this function, check whether its API set is implemented by calling [IsApiSetImplemented](/windows/win32/api/apiquery2/nf-apiquery2-isapisetimplemented) with `"api-ms-win-gaming-experience-l1-1-0"`. If the check returns **TRUE**, you can call the function. If it returns **FALSE**, do not call the function; continue without this functionality. Use this runtime availability check instead of checking a Windows version number. For an example, see [Gamingexperience.h header](index.md).

API-set availability does not guarantee that a notification registration will be created. Check both the returned **HRESULT** and the registration handle.

A notification indicates that the gaming full screen experience state has changed. The callback does not receive the new state. Call [IsGamingFullScreenExperienceActive](nf-gamingexperience-isgamingfullscreenexperienceactive.md) from the callback to query it.

Registration is not an initial-state query. Register first, and then query the current state so that changes during initialization can be observed.

Windows invokes the callback on a system notification thread, not necessarily your application's UI thread. Keep the callback brief and marshal UI work to the appropriate thread. Synchronize access to state shared between the callback and other application threads.

Unregistration does not provide a guarantee that all in-flight callbacks have completed. See [UnregisterGamingFullScreenExperienceChangeNotification](nf-gamingexperience-unregistergamingfullscreenexperiencechangenotification.md) for lifetime considerations.

## -see-also

[IsGamingFullScreenExperienceActive](nf-gamingexperience-isgamingfullscreenexperienceactive.md)

[UnregisterGamingFullScreenExperienceChangeNotification](nf-gamingexperience-unregistergamingfullscreenexperiencechangenotification.md)

[PGAMING_FULL_SCREEN_EXPERIENCE_CHANGE_ROUTINE](nc-gamingexperience-pgaming_full_screen_experience_change_routine.md)

[Game launchers and handhelds](https://docs.xbox.com/build/gdk-and-engines/handheld/handheld-launchers#full-screen-experience)
