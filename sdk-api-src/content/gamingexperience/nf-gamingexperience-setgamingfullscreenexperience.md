---
UID: NF:gamingexperience.SetGamingFullScreenExperience
title: SetGamingFullScreenExperience function (gamingexperience.h)
description: Requests that Windows activate or deactivate the gaming full screen experience.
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
 - SetGamingFullScreenExperience
 - gamingexperience/SetGamingFullScreenExperience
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
 - SetGamingFullScreenExperience
---

## -description

Requests that Windows activate or deactivate the gaming full screen experience.

## -parameters

### -param active [in]

Type: **BOOL**

**TRUE** to activate the gaming full screen experience, or **FALSE** to deactivate it.

## -returns

Type: **HRESULT**

Returns **S_OK** if the operation succeeds, or a failure **HRESULT** otherwise.

Possible failure results include the following. Other failure values can also be returned.

| Return value | Description |
| --- | --- |
| **E_ACCESSDENIED** | The caller is not authorized to change the experience. This can include missing LAF access on a non-handheld device that enforces the restriction, or failure of the gaming experience access checks. Gaming handheld devices skip LAF checks, but other access checks still apply. |
| **HRESULT_FROM_WIN32(ERROR_NOT_SUPPORTED)** | The gaming full screen experience is not supported on the system. |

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

On gaming handheld devices, the configured gaming home app declares `Microsoft.appCategory.gamingHome_8wekyb3d8bbwe` in its package manifest by using [uap4:CustomCapability](/uwp/schemas/appxpackage/uapmanifestschema/element-uap4-customcapability), not `rescap:Capability`. See the [manifest example](index.md#gaming-home-app-capability-on-handheld-devices). This requirement applies to the configured gaming home app; declaring the capability alone does not authorize an arbitrary caller to change the experience.

Before calling this function, check whether its API set is implemented by calling [IsApiSetImplemented](/windows/win32/api/apiquery2/nf-apiquery2-isapisetimplemented) with `"api-ms-win-gaming-experience-l1-1-0"`. If the check returns **TRUE**, you can proceed subject to the LAF requirements above. If it returns **FALSE**, do not call the function; continue without this functionality. Use this runtime availability check instead of checking a Windows version number. For an example, see [Gamingexperience.h header](index.md).

API-set availability does not guarantee that the experience is supported on the device or that a request to change its state will succeed.

Call [CanSetGamingFullScreenExperience](nf-gamingexperience-cansetgamingfullscreenexperience.md) to determine whether the calling application can change the experience state. Always check this function's return value even if the capability query returns **TRUE**.

This function changes the Windows gaming experience; it is not a function for making an individual application window full screen.

Use [IsGamingFullScreenExperienceActive](nf-gamingexperience-isgamingfullscreenexperienceactive.md) to query the current state. To observe state changes, register a callback with [RegisterGamingFullScreenExperienceChangeNotification](nf-gamingexperience-registergamingfullscreenexperiencechangenotification.md).

## -see-also

[IsGamingFullScreenExperienceSupported](nf-gamingexperience-isgamingfullscreenexperiencesupported.md)

[CanSetGamingFullScreenExperience](nf-gamingexperience-cansetgamingfullscreenexperience.md)

[IsGamingFullScreenExperienceActive](nf-gamingexperience-isgamingfullscreenexperienceactive.md)

[RegisterGamingFullScreenExperienceChangeNotification](nf-gamingexperience-registergamingfullscreenexperiencechangenotification.md)

[LimitedAccessFeatures.TryUnlockFeature](/uwp/api/windows.applicationmodel.limitedaccessfeatures.tryunlockfeature)
