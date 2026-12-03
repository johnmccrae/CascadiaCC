# Florigon Intune pilot runbook

<!-- cspell:words Intune dsregcmd fdesetup reprovision reprovisioning -->

Internal working document · December 3, 2026 · [Endpoint management proposal](florigon-endpoint-management.md)

The pilot should show that a new employee can open a company-owned laptop, sign in, receive the right apps and settings, and get to work. It should also show that Florigon can recover a locked device, explain a failed deployment, and hand the machine to the next employee. Use physical lab hardware and test identities in a Florigon-controlled tenant. Keep real tenant details, serial numbers, recovery keys, and logs in an access-controlled workspace. The website deployment excludes this directory, and the GitHub repository is public.

## 1. Choose the four test devices

In this runbook, x86 refers to the **64-bit Intel/AMD family**. Windows on Arm can be tested with an optional 32-bit x86 application if a customer depends on one. A 32-bit Windows installation is outside this Windows 11 pilot.

| Lab ID | Hardware and OS | Enrollment target | Architecture checks |
|---|---|---|---|
| WIN-X64 | Intel or AMD PC, Windows 11 Pro or Enterprise x64 | User-driven Windows Autopilot, Microsoft Entra join | Native x64 package, hardware-dependent tools in scope |
| WIN-ARM | Arm PC, Windows 11 Pro or Enterprise Arm64 | Same Autopilot scenario | Native Arm64 package, any required emulated app, native drivers and security agents |
| MAC-INTEL | Intel Mac, supported macOS version for that model | Apple Automated Device Enrollment (ADE) with user affinity | Intel or universal package, actual OS and update eligibility |
| MAC-ARM | Apple silicon Mac, supported macOS version | Same ADE scenario | Apple silicon or universal package, any approved Rosetta-dependent app |

- [ ] Record model, CPU architecture, OS build, available storage, ownership, current enrollment, and whether each machine can be erased. Verify the model against Apple or OEM support and the OS against Intune's current support matrix. Use the same supported OS release across architectures where practical. Record any version difference so it doesn't get mistaken for an architecture issue.
- [ ] Prefer hardware that resembles customer stock. Use physical devices for first-run setup, encryption recovery, and reset. If a device or enrollment route is unavailable, mark that row **Blocked** and record what remains to test.
- [ ] Identify any prior management assignment or Mac Activation Lock. Confirm authority and a recovery path with the owner before erasing. Prepare supported reinstall media or macOS Recovery access and confirm the Windows Arm PC has appropriate OEM recovery media.

[Intune supported platforms](https://learn.microsoft.com/en-us/intune/fundamentals/ref-supported-platforms) · [Apple macOS versions and model compatibility](https://support.apple.com/en-us/109033)

## 2. Prepare the tenant and test identities

1. **Confirm tenant and licensing.** Use a dedicated lab tenant where possible. In Microsoft 365 and Intune, confirm that test users have Intune and the Entra entitlements required for automatic Windows enrollment and the Conditional Access tests. Record which entitlements are included and which would add customer cost. Sign in to the [Intune admin center](https://intune.microsoft.com/) and verify the tenant before changing assignments.
2. **Create test roles.** Assign one founder to operate and the other to observe or review. Use a licensed standard test employee, a separate administrator, and a scoped support identity for key retrieval and remote actions. Confirm an emergency access path and access to a second device before testing access policies.
3. **Scope assignments.** Create a pilot user group and device groups for Windows and macOS. Use architecture-specific groups or app requirements for packages. Confirm memberships, enrollment restrictions, limits, and join permissions. Keep assignments scoped to pilot identities and devices. Record each policy's name, owner, target, and recovery action.
4. **Set a baseline.** Start with a clean device on reliable internet. Record the time from first boot to usable desktop. Keep required apps to a browser or productivity app and one architecture-sensitive app. Use signed packages from approved sources and test a known version. Add policies in batches so you can isolate conflicts.

[Windows enrollment guide](https://learn.microsoft.com/en-us/intune/device-enrollment/windows/guide) · [macOS deployment guide](https://learn.microsoft.com/en-us/intune/fundamentals/platform-guide-macos)

## 3. Enroll both Windows devices

1. In Intune's Windows enrollment settings, scope automatic MDM enrollment to the lab users. Confirm those users can join devices to Entra and that company-owned device restrictions allow the selected enrollment path.
2. Register both company-owned devices in Windows Autopilot. Prefer OEM or reseller registration where available. For the lab, use Microsoft's manual device registration process and keep hardware hashes out of Git. Confirm both devices appear in the Autopilot device list and that the deployment profile is assigned before starting setup.
3. Configure a **user-driven, Microsoft Entra joined** Autopilot profile with a standard user account. If using an Enrollment Status Page, block setup only on essential items you have validated for that architecture. Keep optional apps available after sign-in.
4. Boot each ready-to-reset device into Windows out-of-box setup, connect it to the internet, and sign in as the pilot employee. Confirm the employee's Entra account has standard user rights on the PC. Record the sign-in and setup experience and how long the required apps take.
5. Confirm the device appears in both Entra and Intune with the expected ownership, user, OS build, and recent check-in. On the device, verify join state with `dsregcmd /status`, confirm architecture in **Settings > System > About**, and verify that the employee can sign in and launch the required apps.
6. Record a separate result for existing-device onboarding. Inventory user data and the current join and MDM state first. If in-place migration is part of the offering, test the exact starting state and enrollment route. Otherwise, document the backed-up reset and reprovisioning path as the supported route.

This runbook uses classic Windows Autopilot. If the intended offering also uses Windows Autopilot device preparation, give it a separate test case with its own prerequisites and assignments. [Autopilot registration](https://learn.microsoft.com/en-us/autopilot/add-devices) · [Deployment profiles](https://learn.microsoft.com/en-us/autopilot/profiles) · [Device preparation overview](https://learn.microsoft.com/en-us/autopilot/device-preparation/overview)

## 4. Enroll both Macs

1. **Set up Apple push.** In **Devices > Device onboarding > Enrollment > Apple**, download the certificate signing request. Use the Apple Push Certificates Portal to create the MDM push certificate, then upload it to Intune. Use an organization-controlled account, record the renewal owner and date, and renew the existing certificate with the same Apple account.
2. **Connect Apple Business.** In Apple Business, create or select the Intune device management service. Exchange the public key and enrollment token using the Intune enrollment program token setup. Assign the two lab Macs to that service in Apple Business, sync in Intune, and confirm both are assigned the intended enrollment profile. Record token ownership and renewal separately from the push certificate.
3. **Configure enrollment.** Create a macOS ADE profile with user affinity for the lab Macs. Follow the current Microsoft instructions for the selected authentication flow, Company Portal deployment, and the order in which Platform SSO is registered. Start with a working enrollment baseline. If sign-in during Setup Assistant is part of what you sell, test that end-to-end configuration separately.
4. **Run Setup Assistant.** Start with new or authorized wiped lab Macs. Verify Remote Management identifies the intended organization, the employee completes authentication, and each Mac registers and checks in with the correct ownership, OS, and assigned user. Check **About This Mac**, then confirm the management profile with `profiles status -type enrollment`.
5. **Exercise Platform SSO.** Assign its settings to the lab first. Test initial registration, access to a test Microsoft 365 resource, reboot, and the agreed offline sign-in behavior. Record the authentication method and OS requirements for each Mac. Define how support restores access before making sign-in policy mandatory.
6. **Test the existing-device scenario separately.** Record the existing MDM, encryption, user data, and Apple Business assignment first. If ADE is unavailable, follow Microsoft's documented enrollment route for the specific ownership and device state. Record manual enrollment and automated Setup Assistant as separate outcomes.

[Apple push certificate](https://learn.microsoft.com/en-us/intune/device-enrollment/apple/create-mdm-push-certificate) · [Mac enrollment options](https://learn.microsoft.com/en-us/intune/device-enrollment/apple/guide-macos) · [Set up Mac ADE](https://learn.microsoft.com/en-us/intune/device-enrollment/apple/setup-automated-macos) · [Platform SSO during enrollment](https://learn.microsoft.com/en-us/intune/device-configuration/settings-catalog/configure-platform-sso-during-enrollment)

## 5. Apply policies and run the same tests on all four devices

Record **Pass**, **Fail**, **Blocked**, or **Out of scope** per device and scenario. For a pass, capture the expected result, observed result, elapsed time, and evidence location. Check the device and the admin portal because their reports may update at different times.

| Test | Procedure and pass criteria |
|---|---|
| Required app | Publish one approved app to the pilot group. Use an Intune Win32 package where appropriate for Windows, with architecture requirements and a version-aware detection rule. For Mac, choose the supported PKG or DMG app type and check the installed bundle and version. Verify it installs, launches as a standard user, and reports the correct version after a restart. |
| Architecture-sensitive app | Prefer a vendor-supported native build. Test Arm64 drivers, VPN clients, and endpoint security agents on the actual Windows Arm device if they are in scope. For Mac, verify the package contains the intended Intel, Apple silicon, or universal payload. Record which apps explicitly require emulation or Rosetta and exercise the customer's real workflow before including them in support. |
| App maintenance | Upgrade a test app and confirm the new version and detection status. Then assign a deliberately unsatisfiable requirement or a harmless failing lab package to a single device. Verify Intune reports why it skipped or failed, and validate recovery after correcting the assignment or package. |
| Disk encryption and recovery | Apply BitLocker on Windows and FileVault on Mac. Verify protection locally with `Get-BitLockerVolume` or `fdesetup status`, and verify escrow for the correct device in Intune or Entra. Test retrieval with the approved support role from a second machine and record audit evidence without recording the key. On approved lab hardware, rehearse recovery and rotation under the vendor procedure, then verify the new key is escrowed. |
| Compliance and access | Create simple platform-specific rules such as minimum OS version and encryption. Confirm compliant and deliberately noncompliant lab cases, the reason shown in Intune, and recovery after remediation. If testing Conditional Access, begin in report-only, review sign-in logs, and then enforce only for the pilot group and chosen test resource. Validate both allowed and blocked access and the emergency path. |
| OS updates | Put Windows in a pilot update ring and Macs on an applicable Intune software update policy. Prefer supported declarative management for eligible Macs. Where an update is available, verify the offer, user prompt or deferral, restart, new build, and eventual reporting. Record an actual install before claiming update behavior is validated. Test settings independently from third-party application patching. |
| Offline and reconnect | Take the device offline, issue a harmless policy change, and verify local sign-in behavior. Reconnect and record when the device receives the policy and reports back. Treat elapsed time as observed lab data. |
| Offboarding and reuse | Use a test account to rehearse blocking sign-in and revoking sessions, then verify loss of access to the test resource. Before any erase, confirm the hardware ID, backup, recovery, and intended disposition. Use the platform's supported reset or wipe on approved lab devices, verify the result locally, then reprovision the machine and confirm it is ready for a different test employee. |

[Win32 app packaging and requirements](https://learn.microsoft.com/en-us/intune/app-management/deployment/add-win32) · [Intune app types](https://learn.microsoft.com/en-us/intune/app-management/deployment/) · [BitLocker](https://learn.microsoft.com/en-us/intune/device-configuration/endpoint-security/encrypt-bitlocker-windows) · [FileVault](https://learn.microsoft.com/en-us/intune/intune-service/protect/encrypt-devices-filevault) · [macOS management and updates](https://learn.microsoft.com/en-us/intune/solutions/end-to-end-guides/macos-endpoints-get-started)

## 6. Troubleshoot in a consistent order

1. Verify the tenant, user, device architecture and build, licensing, clock, and internet access. Capture the exact error and time.
2. Check group membership, assignment and exclusions, device check-in, and whether enrollment and app deployment are both complete. Compare with a passing machine and change one thing at a time.
3. For Windows enrollment, check Autopilot profile assignment and Entra join state. For Win32 installs, review the Intune Management Extension logs under `C:\ProgramData\Microsoft\IntuneManagementExtension\Logs` and confirm requirements, execution context, and detection logic.
4. For Macs, check the Apple push certificate and ADE token, Apple Business assignment and Intune sync, Company Portal registration, and any pending user approval. Compare the device's enrollment status and installed app version with Intune's reports. Check Platform SSO registration separately from enrollment when investigating sign-in.
5. For access failures, compare the Entra sign-in log with the device compliance report and inspect the applied policies. Document the safe recovery path and collect sanitized evidence before resetting the device.

## 7. Decide what the pilot supports

- [ ] Each platform and architecture advertised for rollout has a successful enrollment, app install and update outcome, encryption and key recovery result, compliance result, and offboarding or reset rehearsal. Re-run any failed core case after correcting it.
- [ ] Each founder reviews the results. Record tested models and OS versions, exclusions, licensing assumptions, time spent, ongoing support effort, and who owns exceptions and renewals.
- [ ] Separate customer commitments by evidence. The readiness assessment can cover evaluating any fleet. Rollout scope should name the validated configurations. Recurring care should name the apps and tasks Florigon will support and how it escalates failures.
- [ ] Carry third-party patching, advanced remediation, multi-tenant administration, and custom reporting into follow-on pilots if customers need them. Establish a separate acceptance test before offering each capability.

Use one restricted result record per run: **date and operator | lab ID | OS build and architecture | enrollment route | test | expected result | actual result | elapsed time | evidence location | next action**.
