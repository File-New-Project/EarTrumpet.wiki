# Symptom

Upon launching a desktop app downloaded from the Store (e.g. [EarTrumpet](https://www.microsoft.com/en-us/store/p/eartrumpet/9nblggh516xp)), Windows may stop working and display KERNEL_SECURITY_CHECK_FAILURE.

![kernel_security_check_failure](https://cloud.githubusercontent.com/assets/475132/19031219/b12bb946-8907-11e6-80f6-29f0a750197d.jpg)

# Cause

This occurs due to a design flaw in the registry redirection component of Windows.

Specifically, it does not account for drivers that call [RtlQueryRegistryValues](https://msdn.microsoft.com/en-us/library/windows/hardware/ff562046.aspx) in an unsafe manner (sans the RTL_QUERY_REGISTRY_TYPECHECK flag).

# Resolution

There is no fix for this problem as of **October 2, 2016.**

Microsoft has acknowledged the issue and is working on a fix.