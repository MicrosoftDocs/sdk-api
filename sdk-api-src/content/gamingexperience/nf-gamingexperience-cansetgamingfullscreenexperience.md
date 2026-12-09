---
UID: NF:gamingexperience.CanSetGamingFullScreenExperience
title: CanSetGamingFullScreenExperience function (gamingexperience.h)
description: Determines whether the calling application can change the gaming full screen experience state.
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
 - CanSetGamingFullScreenExperience
 - gamingexperience/CanSetGamingFullScreenExperience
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
 - CanSetGamingFullScreenExperience
---

## -description

Determines whether the calling application can change the gaming full screen experience state.

## -returns

Type: **BOOL**

Returns **TRUE** if the calling application can change the gaming full screen experience state. Otherwise, returns **FALSE**.

The function returns **FALSE** when the experience is not supported, the caller lacks required access, or the function cannot determine whether a change is allowed.

## -remarks

On all device form factors, apps calling **CanSetGamingFullScreenExperience** or **SetGamingFullScreenExperience** must declare the **Windows.GamingApp** extension in their package manifest. Use a `uap3:Extension` with `Category="windows.appExtension"` containing a `uap3:AppExtension` with the case-sensitive `Name="windows.gamingApp"`. See [Gaming app extension on all form factors](index.md#gaming-app-extension-on-all-form-factors) for an example. The handheld LAF exemption does not remove this extension requirement.

> [!IMPORTANT]
> **Limited Access Feature (LAF) requirements and handheld exemption.** **CanSetGamingFullScreenExperience** and **SetGamingFullScreenExperience** are controlled by the `com.microsoft.windows.gamingfullscreen` Limited Access Feature.
>
> **Starting with the February 2027 Windows update, your app must obtain LAF approval and unlock the feature before using these APIs on non-handheld devices.** This date identifies the start of LAF enforcement, not when the APIs first became available. For more information or to request an unlock token, use the [LAF Access Token Request Form](https://go.microsoft.com/fwlink/?linkid=2271232&clcid=0x409). See [LimitedAccessFeatures](/uwp/api/windows.applicationmodel.limitedaccessfeatures).
>
> **On gaming handheld devices, LAF checks are not performed**, so your app does not need LAF approval or an unlock token to use these two APIs.
>
> For this exemption, a gaming handheld device is identified by the OEM-configured **DeviceForm** value `46` (Gaming handheld). OEMs can specify this classification through the **Microsoft-Windows-Deployment\\DeviceForm** setting in the Windows unattended installation answer file (`unattend.xml`). See [DeviceForm](/windows-hardware/customize/desktop/unattend/microsoft-windows-deployment-deviceform) for configuration details and guidance on preserving the value across OS upgrades.
>
> The configured gaming home app requires the custom capability `Microsoft.appCategory.gamingHome_8wekyb3d8bbwe` **only on gaming handheld devices** to enter the experience. This capability is **not required on non-handheld devices**. The handheld LAF exemption does not remove this capability requirement.

On devices that require LAF authorization, after obtaining approval, call [LimitedAccessFeatures.TryUnlockFeature](/uwp/api/windows.applicationmodel.limitedaccessfeatures.tryunlockfeature) with the feature ID `com.microsoft.windows.gamingfullscreen` and the token and attestation issued for your application. Proceed only if the returned status is **Available** or **AvailableWithoutToken**. This unlock step is not required on gaming handheld devices.

On gaming handheld devices, the configured gaming home app declares `Microsoft.appCategory.gamingHome_8wekyb3d8bbwe` in its package manifest by using [uap4:CustomCapability](/uwp/schemas/appxpackage/uapmanifestschema/element-uap4-customcapability), not `rescap:Capability`. See the [manifest example](index.md#gaming-home-app-capability-on-handheld-devices). This requirement applies to the configured gaming home app; declaring the capability alone does not authorize an arbitrary caller to change the experience. Use this function to determine whether the caller is permitted.

Before calling this function, check whether its API set is implemented by calling [IsApiSetImplemented](/windows/win32/api/apiquery2/nf-apiquery2-isapisetimplemented) with `"api-ms-win-gaming-experience-l1-1-0"`. If the check returns **TRUE**, you can proceed subject to the LAF requirements above. If it returns **FALSE**, do not call the function; continue without this functionality. Use this runtime availability check instead of checking a Windows version number. For an example, see [Gamingexperience.h header](index.md).

API-set availability does not establish that the experience is supported on the device or that the caller has permission to change it.

To query device support without checking caller eligibility, call [IsGamingFullScreenExperienceSupported](nf-gamingexperience-isgamingfullscreenexperiencesupported.md).

Call this function before offering a control that changes the gaming full screen experience. It does not activate or deactivate the experience, request approval, or unlock the LAF.

A **TRUE** result is not a guarantee that a subsequent call to [SetGamingFullScreenExperience](nf-gamingexperience-setgamingfullscreenexperience.md) will succeed. Conditions can change between calls. Always check the **HRESULT** returned by that function.

To query whether the experience is currently active, call [IsGamingFullScreenExperienceActive](nf-gamingexperience-isgamingfullscreenexperienceactive.md).

## -see-also

[IsGamingFullScreenExperienceSupported](nf-gamingexperience-isgamingfullscreenexperiencesupported.md)

[SetGamingFullScreenExperience](nf-gamingexperience-setgamingfullscreenexperience.md)

[IsGamingFullScreenExperienceActive](nf-gamingexperience-isgamingfullscreenexperienceactive.md)

[LimitedAccessFeatures.TryUnlockFeature](/uwp/api/windows.applicationmodel.limitedaccessfeatures.tryunlockfeature)

[LimitedAccessFeatureStatus](/uwp/api/windows.applicationmodel.limitedaccessfeaturestatus)
