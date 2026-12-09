---
UID: NA:gamingexperience
title: Gamingexperience.h header
description: Reference for gaming full screen experience functions and change notification callbacks.
ms.date: 11/24/2026
ms.topic: overview
tech.root: gamingfullscreen
f1_keywords:
 - gamingexperience
 - gamingexperience/gamingexperience
---

# Gamingexperience.h header

## -description

This header provides functions for querying and changing the Windows gaming full screen experience and registering for state change notifications.

For an overview and programming guidance, see:

- [Gaming Full Screen Experience](../_gamingfullscreen/index.md)
- [Game launchers and handhelds](https://docs.xbox.com/build/gdk-and-engines/handheld/handheld-launchers#full-screen-experience)

### Check API availability

Before calling the functions in this header, use [IsApiSetImplemented](/windows/win32/api/apiquery2/nf-apiquery2-isapisetimplemented) to check whether `api-ms-win-gaming-experience-l1-1-0` is implemented. Use this runtime check instead of checking a minimum Windows version.

```cpp
#include <windows.h>
#include <gamingexperience.h>
#include <apiquery2.h>
#pragma comment(lib, "windowsapp.lib")

void CheckGamingFullScreenExperience()
{
    if (IsApiSetImplemented("api-ms-win-gaming-experience-l1-1-0"))
    {
        const BOOL active = IsGamingFullScreenExperienceActive();
        // Use active to adapt the application's behavior.
        (void)active;
    }
    else
    {
        // Continue without calling gaming full screen experience APIs.
    }
}
```

If the check returns **TRUE**, the application can proceed to use the APIs, subject to each function's requirements. If it returns **FALSE**, do not call these APIs.

API-set availability is separate from device support, the current experience state, and permission to change that state. Continue to check function return values and notification registration handles.

### Check device support

After checking API availability, call [IsGamingFullScreenExperienceSupported](nf-gamingexperience-isgamingfullscreenexperiencesupported.md) to determine whether the device is capable of entering and exiting the gaming full screen experience.

A supported result does not mean that the user has enabled the setting that allows the experience, that the experience is active, or that the caller can change the state. Use [IsGamingFullScreenExperienceActive](nf-gamingexperience-isgamingfullscreenexperienceactive.md) to query the active state and [CanSetGamingFullScreenExperience](nf-gamingexperience-cansetgamingfullscreenexperience.md), subject to its access requirements, to check caller eligibility.

### Gaming app extension on all form factors

On all device form factors, apps calling **CanSetGamingFullScreenExperience** or **SetGamingFullScreenExperience** must declare the **Windows.GamingApp** extension in their package manifest.

Add the following entry to the calling application's **Extensions** element, under **Package > Applications > Application**:

```xml
<uap3:Extension
    xmlns:uap3="http://schemas.microsoft.com/appx/manifest/uap/windows10/3"
    Category="windows.appExtension">
    <uap3:AppExtension
        Name="windows.gamingApp"
        Id="GamingApp"
        DisplayName="Gaming app" />
</uap3:Extension>
```

The manifest extension name is case-sensitive: use `windows.gamingApp` exactly as shown. **Windows.GamingApp** is the associated activation contract name. The **Id** and **DisplayName** values above are examples; use values appropriate for your application. For manifest syntax, see [uap3:Extension](/uwp/schemas/appxpackage/uapmanifestschema/element-uap3-extension) and [uap3:AppExtension](/uwp/schemas/appxpackage/uapmanifestschema/element-uap3-appextension).

This extension requirement applies on both handheld and non-handheld devices, independently of LAF authorization and the gaming home app capability requirement below. Declaring the extension alone does not grant permission to change the experience. The extension is not required for **IsGamingFullScreenExperienceSupported**, **IsGamingFullScreenExperienceActive**, **RegisterGamingFullScreenExperienceChangeNotification**, or **UnregisterGamingFullScreenExperienceChangeNotification**.

### Limited Access Feature requirements

**CanSetGamingFullScreenExperience** and **SetGamingFullScreenExperience** are Limited Access Feature (LAF) APIs. **Starting with the February 2027 Windows update, these APIs require LAF approval and an unlock on non-handheld devices.** This date identifies the start of LAF enforcement, not when the APIs first became available.

**LAF checks are not performed on gaming handheld devices.** Applications do not need LAF approval or an unlock token to call these two APIs on gaming handheld devices. This exemption does not remove API availability or device-support requirements and does not guarantee that a state change will succeed.

For this exemption, a gaming handheld device is identified by the OEM-configured **DeviceForm** value `46` (Gaming handheld). OEMs can specify this classification through the **Microsoft-Windows-Deployment\\DeviceForm** setting in the Windows unattended installation answer file (`unattend.xml`). See [DeviceForm](/windows-hardware/customize/desktop/unattend/microsoft-windows-deployment-deviceform) for configuration details.

The DeviceForm reference recommends provisioning the value through a driver or another persistent mechanism because Windows does not migrate an unattend-only value during an OS upgrade. OEMs should follow that guidance to preserve the device classification.

### Gaming home app capability on handheld devices

The configured gaming home app requires the custom capability `Microsoft.appCategory.gamingHome_8wekyb3d8bbwe` **only on gaming handheld devices** to enter the gaming full screen experience. This capability is **not required on non-handheld devices**. The handheld LAF exemption does not remove this capability requirement.

On gaming handheld devices, declare this capability by adding the following entry to the configured gaming home app's existing package manifest **Capabilities** element:

```xml
<uap4:CustomCapability
    xmlns:uap4="http://schemas.microsoft.com/appx/manifest/uap/windows10/4"
    Name="Microsoft.appCategory.gamingHome_8wekyb3d8bbwe" />
```

This is a custom capability declared with [uap4:CustomCapability](/uwp/schemas/appxpackage/uapmanifestschema/element-uap4-customcapability), not a `rescap:Capability` declaration. Declaring the capability does not by itself grant access.

The capability requirement concerns the configured gaming home app. The caller must also be authorized to change the experience; the handheld exemption skips only the LAF check. Call [CanSetGamingFullScreenExperience](nf-gamingexperience-cansetgamingfullscreenexperience.md) to check caller eligibility and handle errors returned by [SetGamingFullScreenExperience](nf-gamingexperience-setgamingfullscreenexperience.md).

This gaming home app capability is not required to query device support or the active state, or to register or unregister change notifications.
