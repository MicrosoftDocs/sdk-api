---
UID: NC:gamingexperience.PGAMING_FULL_SCREEN_EXPERIENCE_CHANGE_ROUTINE
title: PGAMING_FULL_SCREEN_EXPERIENCE_CHANGE_ROUTINE callback function (gamingexperience.h)
description: An application-defined callback that receives notifications when the gaming full screen experience state changes.
tech.root: gamingfullscreen
ms.date: 11/06/2026
targetos: Windows
req.header: gamingexperience.h
req.construct-type: function
req.target-type: Windows
req.target-min-winverclnt:
req.target-min-winversvr:
f1_keywords:
 - PGAMING_FULL_SCREEN_EXPERIENCE_CHANGE_ROUTINE
 - gamingexperience/PGAMING_FULL_SCREEN_EXPERIENCE_CHANGE_ROUTINE
dev_langs:
 - c++
topic_type:
 - APIRef
 - kbSyntax
api_type:
 - LibDef
api_location:
 - gamingexperience.h
api_name:
 - PGAMING_FULL_SCREEN_EXPERIENCE_CHANGE_ROUTINE
---

## -description

An application-defined callback that receives notifications when the gaming full screen experience state changes. The **PGAMING_FULL_SCREEN_EXPERIENCE_CHANGE_ROUTINE** type defines a pointer to this callback.

Register the callback by calling [RegisterGamingFullScreenExperienceChangeNotification](nf-gamingexperience-registergamingfullscreenexperiencechangenotification.md).

## -parameters

### -param context [in]

Type: **PVOID**

The application-defined value supplied in the *context* parameter of **RegisterGamingFullScreenExperienceChangeNotification**. This value can be **NULL** if you registered without a context value.

## -returns

None.

## -remarks

The callback indicates that the gaming full screen experience state changed; it does not supply the new state. Call [IsGamingFullScreenExperienceActive](nf-gamingexperience-isgamingfullscreenexperienceactive.md) to query the current state.

The callback runs on a system notification thread. Keep it brief, synchronize shared data, and marshal work that must run on a particular application thread. Do not allow exceptions to escape the callback.

Keep the callback code and any application-owned context valid while callbacks can access them. Unregistration does not guarantee that all in-flight callbacks have completed.

## -see-also

[RegisterGamingFullScreenExperienceChangeNotification](nf-gamingexperience-registergamingfullscreenexperiencechangenotification.md)

[UnregisterGamingFullScreenExperienceChangeNotification](nf-gamingexperience-unregistergamingfullscreenexperiencechangenotification.md)

[IsGamingFullScreenExperienceActive](nf-gamingexperience-isgamingfullscreenexperienceactive.md)
