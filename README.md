# OCLP root patching stops with a build mismatch

> **Original work and credits**
>
> **[Dortania and the OpenCore Legacy Patcher contributors](https://github.com/dortania/OpenCore-Legacy-Patcher)** maintain the patcher and its [troubleshooting documentation](https://dortania.github.io/OpenCore-Legacy-Patcher/TROUBLESHOOT-APP.html). This page records one build mismatch case.

[![focus · OCLP](https://img.shields.io/badge/focus-OCLP-166b72?style=flat)](https://github.com/kaoskinkae/Fix-for-SystemVersion.plist-build-version-mismatch-#readme)

I encountered two messages together during post-install root patching.

> SystemVersion.plist build version mismatch: found 12.6 (21G115), expected 26.4.1 (25E253)
>
> An update is in progress

## Check the update state first

1. Record your patcher name and version. Check the running system with `sw_vers` and compare the build with the error.
2. Open **System Settings → General → Software Update**. If an installation is underway, let it finish before retrying.
3. If the mismatch persists, back up your data and follow [Dortania’s troubleshooting guide](https://dortania.github.io/OpenCore-Legacy-Patcher/TROUBLESHOOT-APP.html) under **System version mismatch error when root patching**. Check separate compatibility notes if you use OCLP-Plus.
4. After restarting, confirm the build again. Retry **Post-Install Root Patch** only with a patcher that supports that build.

My original workaround involved Safe Mode and manually clearing update data. Recursive deletion can remove files needed by an unfinished update. Use the documented recovery procedure for your patcher instead.

<img width="428" height="591" alt="Screenshot" src="https://github.com/user-attachments/assets/601a1641-d427-421b-8c1b-bb331e456165" />

<img width="581" height="819" alt="Screenshot" src="https://github.com/user-attachments/assets/57ab9311-ef3c-49f9-90e3-cdb54dd95154" />

[![GitHub · kaoskinkae | YouTube · Hackintosh España — More than a club...](https://raw.githubusercontent.com/kaoskinkae/kaoskinkae/main/assets/signature.svg)](https://www.youtube.com/channel/UC9ZWGmlQehkUruNIhNRYwBw)
