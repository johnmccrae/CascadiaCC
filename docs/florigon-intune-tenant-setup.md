# Set up the Florigon Intune pilot tenant

Internal setup runbook · December 3, 2026

Use this runbook first to prepare the cloud environment. Then use the [four-device pilot runbook](florigon-intune-pilot.md) to enroll and test Windows x64, Windows Arm64, Intel Mac, and Apple silicon Mac hardware. All four devices use the same pilot tenant.

**What to create:** a Microsoft Entra workforce tenant with an active Microsoft Intune entitlement. Intune is hosted and operated by Microsoft. The native pilot requires no Azure resource group, virtual machine, storage account, or Azure compute subscription. A Microsoft 365 or Intune product subscription provides the service entitlement. The Azure subscription that hosts the Florigon website serves a separate purpose.

## 0. Know which portal to use

| Portal | Use it for |
|---|---|
| [Microsoft 365 admin center](https://admin.microsoft.com/) | Verify subscription and billing, create users, and assign licenses. |
| [Microsoft Entra admin center](https://entra.microsoft.com/) | Verify the directory, configure access and admin roles, and create security groups. |
| [Microsoft Intune admin center](https://intune.microsoft.com/) | Verify MDM authority, configure enrollment, and manage devices, apps, and policies. |
| [Apple Business](https://business.apple.com/) | Assign eligible Macs to Intune for Automated Device Enrollment (ADE). |
| [Apple Push Certificates Portal](https://identity.apple.com/pushcert/) | Create and renew the Apple MDM push certificate. |

Use a separate browser profile for the lab. Create a private record shared by the two founders for the tenant ID, initial domain, subscription and renewal dates, named owners, and policy assignments. Keep passwords, tokens, hardware hashes, serial numbers, device logs, and recovery keys out of this repository. The Azure deployment excludes `docs/`, and the GitHub repository is public.

## 1. Choose the tenant before you activate a license

1. **Prefer a dedicated Florigon lab tenant.** If one already exists, sign in to Entra with its administrator account, open **Entra ID > Overview**, and record the tenant name, tenant ID, and initial `onmicrosoft.com` domain. Check that you can switch back to it from the portal account menu.
2. **If you need a new lab, choose the signup route first.** Open [Microsoft's Intune trial setup guide](https://learn.microsoft.com/en-us/intune/fundamentals/free-trial-sign-up) and follow its link to the **Microsoft Intune Plan 1 Trial** setup page. Choose the new-account path if you want an isolated organization. Signing in with an existing work account adds the entitlement to that organization's tenant. Review trial availability, included service plans, expiration, billing terms, and the tenant shown before accepting. The Entra admin center's separate **Create tenant** flow has eligibility requirements for creating additional workforce tenants.
3. **When signing up,** enter Florigon's organization and contact details, choose the correct country or region, complete the verification prompts, and create the initial administrator under the new `onmicrosoft.com` name. Save the credentials through your approved password manager and complete MFA registration. Use the default domain for the pilot. A custom domain, mail migration, or website DNS change can wait.
4. Open the three Microsoft portals in the lab browser profile. In Entra, confirm the tenant ID and domain. In Microsoft 365, confirm your organization and subscription. In Intune, verify that the top-right account belongs to the same directory. Pause if any portal shows a customer tenant or your production organization.
5. If intentionally using an existing Florigon business tenant, inventory any active Intune policies, existing MDM authority, current Windows MDM user scope, and existing Apple connectors first. Scope the new work to lab identities and devices. Preserve the existing defaults and settings that other users depend on.

**Done when:** both founders know which tenant owns the pilot, and the administrator can sign in to all three Microsoft portals in that directory. [Intune signup](https://learn.microsoft.com/en-us/intune/fundamentals/account-sign-up) · [Entra tenant creation requirements](https://learn.microsoft.com/en-us/entra/fundamentals/sign-up-organization)

## 2. Verify subscription and licensing

1. In Microsoft 365 admin center, open **Billing > Your products**. Verify the product is active. Check the seats available, renewal or trial end date, and who owns billing. If the selected tenant already includes Intune, use those seats where appropriate.
2. Plan for a licensed test employee for each founder if you will test independent enrollments. For this user-driven pilot, verify the plan includes **Microsoft Intune Plan 1** or equivalent for device management and **Microsoft Entra ID P1 or P2** for automatic Windows enrollment and the Conditional Access tests. If the trial or existing plan provides only part of this, verify the missing entitlement before activating or purchasing another product.
3. If the pilot depends on a Microsoft 365 resource for sign-in testing, verify the test user also has access to that specific app or resource. Verify any separately licensed capability before adding it to the pilot.
4. Assign a billing owner to review subscriptions before the trial ends. Decide then whether to retain the tenant with licenses or wrap up the lab and recover its devices.

**Done when:** you have an active product with available seats and know which services each test user needs. [Intune licensing and assignment](https://learn.microsoft.com/en-us/intune/fundamentals/assign-licenses) · [Windows automatic enrollment requirements](https://learn.microsoft.com/en-us/intune/device-enrollment/windows/enable-automatic-mdm)

## 3. Set up named accounts and confirm recovery

1. In Microsoft 365 admin center, choose **Users > Active users > Add a user**. Create one standard test employee per founder if you want to test both locations independently. Use the lab's initial domain. Set the correct usage location. Assign the appropriate product on the licenses screen, keep the account a standard user, and complete the wizard.
2. Reopen each test user under **Users > Active users > Licenses and apps**. Verify the selected product and the Intune and Entra service plans. If a service is missing, check the plan and available seats before continuing. Test first sign-in and MFA in a separate browser session.
3. Create a named admin account for each founder who will operate the lab. Use **Entra ID > Roles & admins > Intune Administrator > Add assignments** for the account setting up Intune. Use the required Microsoft 365 or Entra role only for steps that need it, such as licensing or role assignment. Daily enrollment tests should use the standard test identity.
4. Set up the lab's emergency access before experimenting with access policy. Follow Microsoft's procedure for independent cloud-only emergency access accounts, verify sign-in from a separate session or device, and record the recovery owner and where credentials are stored. Test this path again before enforcing any Conditional Access policy. If the lab still uses security defaults, review Microsoft's transition guidance before replacing them with Conditional Access.
5. Once the initial setup works, use scoped Intune roles for routine review or support tests. In **Tenant administration > Roles**, open the role, review its permissions, and create an assignment with a named operator group and the pilot scope groups. Check from that operator account that it sees only the intended scope. Test recovery-key retrieval and remote actions separately because permissions differ by task.

**Done when:** both founders have named access appropriate to their roles, the test employees can sign in, and an independent emergency access path works. [Create and license a test user](https://learn.microsoft.com/en-us/intune/intune-service/fundamentals/quickstart-create-user) · [Assign an Intune role](https://learn.microsoft.com/en-us/intune/fundamentals/role-based-access-control/assign-role) · [Entra emergency access accounts](https://learn.microsoft.com/en-us/entra/identity/role-based-access-control/security-emergency-access)

## 4. Verify MDM authority and create pilot groups

1. Open Intune, then **Tenant administration > Tenant status > Tenant details**. Confirm the expected tenant and that **MDM authority** reads **Microsoft Intune**. A new trial may already be configured. If it is unset, follow Microsoft's current setup prompt as Intune Administrator and confirm the result. If it shows a different authority in an existing business tenant, resolve the migration implications before changing it.
2. In Entra, open **Entra ID > Groups > All groups > New group**. Set **Group type** to **Security** and **Membership type** to **Assigned**. Create these initial groups. Set named founder owners for membership review.

   | Group | Initial members and purpose |
   |---|---|
   | `Florigon Intune Pilot Users` | Standard lab employee accounts only. Used for Windows automatic enrollment and carefully scoped user testing. |
   | `Florigon Intune Pilot Windows` | Pilot Windows devices only. Add the appropriate device objects as registration or enrollment makes them available. |
   | `Florigon Intune Pilot Macs` | Pilot Macs only. Add enrolled device objects when they appear. ADE profile assignment happens through the Apple enrollment token. |
   | `Florigon Intune Pilot Operators` | Named operator accounts only. Used for scoped Intune role assignments when needed. |

3. Reopen each group to verify membership. An empty device group is normal before registration. Use architecture requirements on apps where the app type supports them, or create separate device groups once the inventory confirms architecture. Use explicit assignments for the first four devices so the scope is easy to audit.

**Done when:** Intune is the MDM authority, the two test account types are distinct, and pilot policy groups contain only intended members. [Set MDM authority](https://learn.microsoft.com/en-us/intune/fundamentals/setup-mdm-authority) · [Intune tenant status](https://learn.microsoft.com/en-us/intune/governance/tenant-status)

## 5. Enable Windows enrollment for the pilot

1. In a dedicated lab, open Entra **Entra ID > Devices > All devices > Device settings**. For **Users may join devices to Microsoft Entra ID**, select **Selected**, then include the pilot user group. Check the device limit for the number of registrations and resets you intend to test. In a shared tenant, verify that pilot users are already permitted before considering any tenant-wide change.
2. In Intune, open **Devices > Device onboarding > Enrollment**, choose **Windows**, then open **Automatic Enrollment**. In a dedicated lab, set **MDM user scope** to **Some** and select **Florigon Intune Pilot Users**. Keep the default MDM URLs. Leave the WIP scope at **None** for this lab if the setting is shown. Save and reopen the screen to confirm. In a shared tenant, preserve existing users' coverage and confirm the pilot group is in scope.
3. Review Windows enrollment restrictions and device limits in Intune. Confirm the chosen company-owned enrollment path is allowed for the pilot group. Check existing app or policy assignments before booting a test device, especially settings applied to all users or devices.
4. For classic Windows Autopilot, open **Devices > Enrollment > Windows > Windows Autopilot > Devices**. Register the device through the OEM, reseller, or documented manual lab process. Verify it appears before assigning a user-driven Microsoft Entra joined deployment profile. Verify the profile shows as assigned, then use the [pilot runbook's Windows steps](florigon-intune-pilot.md#3-enroll-both-windows-devices).

**Done when:** Windows automatic enrollment is scoped as intended and the first test PC is registered and assigned before first boot. [Entra device settings](https://learn.microsoft.com/en-us/entra/identity/devices/manage-device-identities) · [Automatic MDM enrollment](https://learn.microsoft.com/en-us/intune/device-enrollment/windows/enable-automatic-mdm) · [Autopilot registration](https://learn.microsoft.com/en-us/autopilot/add-devices)

## 6. Enable macOS enrollment for the pilot

1. **Set up the push certificate first.** In Intune open **Devices > Device onboarding > Enrollment > Apple > Apple MDM Push Certificate**. Download the certificate signing request. Sign in to the Apple Push Certificates Portal with an organization-controlled Apple account, create the certificate with the request, and download the resulting certificate. Return to Intune, enter the Apple account used, upload the certificate, and confirm active status and expiration. Record the issuing account and renewal owner. Renew that same certificate with the same account. If Intune already has a valid certificate, verify it and reuse it.
2. **Prepare Apple Business for ADE.** Confirm your organization and the appropriate admin access in Apple Business. Check whether both lab Macs are eligible and already listed. A Mac that belongs to another organization or management service needs its ownership and assignment resolved before the lab uses it.
3. **Connect the ADE token.** In Intune's Apple enrollment tab, open **Enrollment program tokens** and start adding a token. Download the Intune public key. In Apple Business, create the Intune device management service, upload the public key, and download its server token. Return to Intune, supply the Apple account information requested by the wizard, and upload the token. Verify active status and record its owner and expiration separately from the push certificate.
4. **Assign and sync.** In Apple Business, assign only the lab Macs to the Intune service. In Intune, open the enrollment program token, sync devices, and verify both Macs appear by their lab inventory identifiers. Review the sync status if either one is missing.
5. **Create and assign the enrollment profile.** Under the token, create a macOS ADE profile with user affinity. Follow the current Microsoft instructions for authentication and Company Portal. Assign the profile to the two synced devices and verify assignment before erasing or booting them into Setup Assistant. In a shared tenant, avoid changing the default profile used by other Macs.
6. **Keep a separate path for existing Macs.** If ADE is unavailable, keep the push certificate in place and use Microsoft's supported manual enrollment path for the intended ownership and OS. Record that outcome as manual enrollment. Follow the [pilot runbook's Mac steps](florigon-intune-pilot.md#4-enroll-both-macs) for Setup Assistant, sign-in, and Platform SSO tests.

**Done when:** push certificate is active, the ADE token is active for automated enrollment, and each ADE Mac is visible and has the right profile. [Apple push certificate setup](https://learn.microsoft.com/en-us/intune/device-enrollment/apple/create-mdm-push-certificate) · [macOS ADE setup](https://learn.microsoft.com/en-us/intune/device-enrollment/apple/setup-automated-macos) · [macOS enrollment alternatives](https://learn.microsoft.com/en-us/intune/device-enrollment/apple/guide-macos)

## 7. Handoff from tenant setup to the device pilot

- [ ] **Before first enrollment.** Confirm the tenant, both founders' access, the licensed standard test users, Intune MDM authority, scope groups, Windows registration, and Apple certificate and enrollment profile as applicable. Verify that reset permission and recovery media are available before wiping anything.
- [ ] **First two devices.** Enroll one Windows PC and one Mac. Confirm a recent check-in, the correct user and ownership, and a small test app deployment. Resolve tenant-wide setup issues here before repeating enrollment on the other two architectures.
- [ ] **Then complete the matrix.** Run the four-device checklist, record actual architecture and OS build, and keep core enrollment separate from app compatibility and update results. If a specific model, enrollment route, or architecture is missing, record that limit in the offering.
- [ ] **Apply security in order.** Start with enrollment and app delivery, then test encryption and recovery, then compliance. Add Conditional Access in report-only mode after the devices report compliance. Review sign-in logs and test recovery before enforcing it on the test group and test resource. [Conditional Access report-only mode](https://learn.microsoft.com/en-us/entra/identity/conditional-access/concept-conditional-access-report-only)
- [ ] **Review and close out.** Record the ongoing licensing plan and the Apple renewal owners. At the end of the pilot, decide whether each lab device will stay enrolled, be reset for another test, or be returned. Confirm the intended device and recovery state before retiring or erasing it. Remove only the lab assignments and licenses you no longer need.

If native Intune reporting or policy delivery leaves a measurable gap, document that gap first. Evaluate optional Azure automation, logging, or storage as a separate design with its own costs, permissions, and acceptance criteria. This tenant setup is complete once the service can enroll the first Windows and Mac lab devices and they report back successfully.
