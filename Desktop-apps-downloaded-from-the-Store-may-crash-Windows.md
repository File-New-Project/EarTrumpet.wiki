# Desktop apps downloaded from the Store may crash Windows

## Symptom

Upon launching a desktop app downloaded from the Store (e.g. [EarTrumpet](https://www.microsoft.com/en-us/store/p/eartrumpet/9nblggh516xp)), Windows may stop working and display error KERNEL_SECURITY_CHECK_ERROR.

![kernel_security_check_error](https://cloud.githubusercontent.com/assets/475132/19028786/ddcf4eda-88f4-11e6-8386-ec9c9f43a2a2.jpg)

## Cause

This occurs due to a design flaw in the registry redirection component of Windows. Specifically, it does not account for drivers that call [RtlQueryRegistryValues](msdn.microsoft.com/en-us/library/windows/hardware/ff562046.aspx) in an unsafe manner (sans the RTL_QUERY_REGISTRY_TYPECHECK flag).

## Resolution

There is no fix for this problem as of **October 2, 2016.**

Microsoft has acknowledged the issue and is working on a fix.