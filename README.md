# Microsoft Intune 2611 Download for Windows (x64)

![version](https://img.shields.io/badge/version-2611-00C853) ![platform](https://img.shields.io/badge/platform-Windows%2010%20%7C%2011%20%7C%20Server-0078D4) ![installer](https://img.shields.io/badge/installer-checksums%20only-informational) ![SHA-256](https://img.shields.io/badge/SHA--256-published-00a86b)

## Overview

**Microsoft Intune** is the cloud service that enrols, configures and secures Windows 11 devices: compliance rules, configuration profiles, app delivery, update rings and remote actions all run from the tenant, and the device-side components arrive during enrolment rather than from a single installer.

<p align="center">
  <a href="https://learn.microsoft.com/en-us/intune/intune-service/fundamentals/whats-new" rel="nofollow">
    <img src="https://img.shields.io/badge/DOWNLOAD-Microsoft_Intune_2611_%C2%B7_SHA256SUMS-00C853?style=for-the-badge&logo=windows&logoColor=white" alt="Download Microsoft Intune">
  </a>
</p>

| | |
|---|---|
| **Version** | Service release 2611 (week of 16 November 2026) |
| **OS** | Windows 11, Windows 10 (Pro, Enterprise, Education), Windows Server via hybrid join |
| **License** | Commercial subscription (Intune Plan 1/2, or included in Microsoft 365 E3/E5) |
| **Size** | No single package; components install during enrolment |
| **SHA-256** | published in the release assets |

## Description

Intune is a management plane, not a program you double-click. An administrator creates policies in the tenant; the device checks in and applies them. On Windows 11 three pieces make that work. The **Intune Management Extension** is the agent that runs PowerShell scripts, Win32 apps and remediation tasks. **Company Portal** is the user-facing app for installing optional software and reading compliance status. The **MDM channel** built into Windows handles policy, certificates and update rings without any extra service.

Enrolment is the step that puts a device under management. Automatic enrolment through Microsoft Entra join covers new hardware, Windows Autopilot covers provisioning out of the box, and Group Policy or a provisioning package covers existing domain machines. After enrolment the extension installs itself within minutes; nothing is copied by hand.

What administrators actually configure: compliance policies (BitLocker, Defender, minimum build, firewall), configuration profiles (Wi-Fi, VPN, certificates, Edge settings), Windows Update rings with deferral and maintenance windows, app deployment (MSI, MSIX, Win32, Store), endpoint security policies and scripts that run once or on a schedule.

Release 2611, published in the week of 16 November 2026, adds Windows update maintenance windows that can be scoped per ring, wider script targeting across device groups, faster macOS check-ins and event-driven automation for Android. The Windows side of the service keeps the same agent and the same policy set; the changes are in scheduling and targeting.

The service has no offline installer. A tenant is provisioned in the Microsoft 365 admin centre, licences are assigned to users, and devices enrol themselves. Anything that claims to be an "Intune installer" outside the tenant is either Company Portal or a repack with no relation to the service.

## Works with

| | |
|---|---|
| OS | Windows 11, Windows 10 1809+ (Pro, Enterprise, Education); Home cannot enrol |
| Architecture | x64, ARM64 |
| Identity | Microsoft Entra ID (cloud join) or Active Directory + Entra hybrid join |
| Network | Outbound HTTPS 443 to Microsoft endpoints; no inbound ports |
| Disk | ~150 MB for Company Portal and the extension combined |
| Rights | Local administrator for Win32 app installs; standard user for Company Portal |

## Install

1. Confirm the device has a licence: the user needs an Intune or Microsoft 365 plan in the tenant.
2. Join the device to Microsoft Entra ID (**Settings → Accounts → Access work or school → Connect**), or enrol through Autopilot at first boot.
3. Wait for automatic MDM enrolment. `dsregcmd /status` shows `AzureAdJoined : YES` and `MdmUrl` filled in.
4. Company Portal installs from the Microsoft Store during enrolment. If the Store is blocked, deploy the offline MSIX bundle through your own channel.
5. The Intune Management Extension appears under `C:\Program Files (x86)\Microsoft Intune Management Extension` after the first policy sync. Its log is `IntuneManagementExtension.log` in the same folder tree.

## Silent install

There is no silent switch for the service itself; the unattended equivalent is enrolment without user interaction:

```powershell
# Existing domain device: apply a provisioning package that enrols into Intune
Install-ProvisioningPackage -PackagePath .\IntuneEnrollment.ppkg -QuietInstall -ForceInstall

# Verify the result
dsregcmd /status | Select-String "AzureAdJoined|MdmUrl"
Get-Service "Microsoft Intune Management Extension" | Select-Object Status, StartType
```

For new hardware, Autopilot does the same job with a JSON profile and an Entra group; the device boots, joins and enrols with no clicks. Bulk enrolment of existing machines is a Group Policy task that triggers automatic MDM enrolment for domain-joined devices.

## Verify the download

The release carries checksums rather than binaries. To verify the components already on a device:

```powershell
Get-AuthenticodeSignature "C:\Program Files (x86)\Microsoft Intune Management Extension\Microsoft.Management.Services.IntuneWindowsAgent.exe" | Select-Object Status, SignerCertificate
Get-AppxPackage Microsoft.CompanyPortal | Select-Object Name, Version, SignatureKind
```

Both must show a valid Microsoft signature. Compare the extension version against the minimum in the release notes; a device below the floor stops receiving scripts and Win32 apps.

## Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| Device shows as "Not enrolled" after join | No Intune licence on the user, or MDM scope not enabled | Assign a licence, enable MDM user scope in Entra |
| Extension folder is missing | Enrolment incomplete or policy never synced | Run `Get-ScheduledTask -TaskName "*Intune*"`, trigger a sync from the tenant |
| Company Portal fails with 0x80070005 | Store install blocked by policy or no admin rights | Deploy the offline MSIX bundle, or check AppLocker rules |
| Scripts never run | Extension below the minimum version | Update the agent, wait for the next check-in |
| Compliance shows stale status | Device has not checked in | Force sync from Company Portal, then wait 8 minutes |

## FAQ

**Is Intune free?** No. It is a subscription service; trials exist, but production use requires a licence per user.

**Can I install it on Windows 11 Home?** No. Home editions cannot enrol in Intune; Pro, Enterprise and Education can.

**Do I need a server on site?** No. Management runs from the cloud; a domain controller is only needed for hybrid join.

**Where do the logs live?** `C:\ProgramData\Microsoft\IntuneManagementExtension\Logs` holds the agent logs, and Company Portal writes its own under `%LocalAppData%\Packages`.

Open the tenant, assign a licence to one test user, and enrol a single Windows 11 device before touching the rest of the estate.
