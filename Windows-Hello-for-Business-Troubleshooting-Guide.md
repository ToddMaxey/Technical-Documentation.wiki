
## Windows Hello for Business Troubleshooting Guide

This guide covers troubleshooting for Windows Hello for Business (WHfB) on Windows 10/11 and Windows Server 2016/2019/2022 across all deployment models (key trust, certificate trust, hybrid, cloud). Each section lists diagnostics and remediation steps, precisely annotated with numeric references to Microsoft documentation.

### 1. Configuration and Policy Issues

1. **Verify WHfB policy settings**. Ensure the Group Policy or Intune profile enabling WHfB is applied. In AD Group Policy (Computer or User → Windows Components → Windows Hello for Business), set **Use Windows Hello for Business** to *Enabled* \[7]. For on-prem certificate trust, enable **Use certificate for on-premises authentication** \[4]. Additionally, **Enable biometrics** and **Enable convenience PIN sign-in** should be *Enabled* if using fingerprint/face or PIN \[7]. Use `gpresult /H report.html` or RSOP to confirm settings.

2. **Check Intune configuration**. In Microsoft Intune’s Windows Hello enrollment policy, ensure **Windows Hello for Business** is *Enabled* \[5]. If *Disabled*, devices cannot provision WHfB. Verify **Use a TPM** setting; default is *Required*, mandating TPM 2.0 (set to *Preferred* if no TPM) \[5]. Also configure PIN requirements consistently between Intune and GPO.

3. **Validate device registration settings**. WHfB hybrid/cloud requires device registration. Run `dsregcmd /status` for “AzureAdJoined” or “HybridAzureADJoined” state \[8]. If not registered, rejoin with `dsregcmd /leave` then `/join`. Ensure Azure AD Connect syncs objects properly (see Section 5).

### 2. Biometric Hardware and Driver Issues

1. **Check device hardware and drivers**. In Device Manager, verify biometric devices have current drivers. Missing Windows Hello options in **Settings > Sign-in options** often indicate driver issues. Remove stored fingerprints, uninstall/reinstall the device and driver \[10].

2. **Camera or fingerprint failures**. Confirm camera supports Windows Hello (IR/depth). In **Settings > Privacy > Camera**, allow access. Update camera driver/firmware. Check **HelloForBusiness** diagnostic logs via Event Viewer.

### 3. TPM and Device Registration Issues

1. **Verify TPM availability**. WHfB requires TPM 2.0; open `tpm.msc` to verify. Enable TPM in BIOS/UEFI if disabled \[6].

2. **Initialize or reset TPM**. If TPM initialization fails, use **Clear TPM** in `tpm.msc`. Ensure firmware compliance and remove non-Microsoft TPM drivers \[11].

3. **Device join and sync**. For hybrid, verify Hybrid Azure AD Join status and Azure AD Connect sync. Use:

   ```powershell
   Get-ADUser <user> -Properties msDS-KeyCredentialLink
   ```

   to confirm key credential syncing \[2]\[3].

### 4. Authentication and Sign-in Failures

1. **"Option temporarily unavailable" error**. In hybrid key-trust deployments, check `msDS-KeyCredentialLink` before/after sign-in. Install WS2016/WS2019 updates to prevent key deletion \[12]\[13].

2. **Event log indicators**. In Event Viewer:

   * **Event ID 300**: Successful provisioning \[9].
   * **Events 362/360**: Check device authentication with AD FS \[14].
   * **Kerberos/Winlogon errors** indicate certificate/clock issues.

3. **Certificate-based errors**. Ensure DC cert includes correct subject or SAN entries. Remove stale root CA certificates \[1].

4. **Windows Hello sign-in errors**. Check connectivity issues. Common errors:

   * `0x80090005`, `0x8009000F`, `0x80090011`: Unjoin/rejoin device \[10].
   * `0x80090029`: Prepare TPM via `tpm.msc` \[10].
   * `NTE_NO_MEMORY` or `NTE_AUTHENTICATION_IGNORED`: Close apps or reboot \[10].

### 5. Azure AD, AD FS, and Hybrid Integration Issues

1. **Azure AD Connect and Hybrid Join**. Ensure correct syncing and time synchronization. Check Azure AD Admin Center for Hybrid Join status \[8].

2. **Network and credentials**. Verify stable connectivity. Clear outdated credentials from Credential Manager to resolve cached credential issues \[8].

3. **AD FS issues**. Error 1021: add the `ugs` scope in AD FS management \[14].

4. **Certificate Trust Enrollment**. Ensure WHfB certificate template is correctly published/enrolled. Verify certificates using `certmgr.msc`.

### 6. Group Policy / Intune Configuration Problems

1. **Conflicting policies**. Use `gpresult` or Intune reports to find conflicting WHfB settings. Ensure consistency between GPO and Intune settings \[7]\[5].

2. **Intune profile conflicts**. Align Intune account protection settings with WHfB profile \[5].

3. **Device scope and filtering**. Confirm correct targeting of users/devices/groups with consistent security groups \[4].

### 7. Key and Certificate Provisioning Errors

1. **Check msDS-KeyCredentialLink**. Use provided Microsoft scripts to verify correct provisioning:

   ```powershell
   Import-Module ActiveDirectory
   Get-ADUser -Filter * -Properties msDS-KeyCredentialLink | ForEach-Object { ... }
   ```

   \[2]\[3].

2. **Certificate Trust enrollment**. Verify enrollment via CA templates, AD FS logs, and User Device Registration logs.

3. **KDC/DC certificates**. Ensure valid DC authentication certificates from trusted CA \[1].

4. **Event log troubleshooting**. Enable detailed logs (User Device Registration, HelloForBusiness, Kerberos operational logs).

5. **Fallback provisioning steps**. Remove and reconfigure PIN/biometrics in **Settings > Sign-in options** if persistent failures occur.

---

## References

\[1] security/identity-protection/hello-for-business/hello-deployment-issues
\[2] troubleshoot/windows-client/user-profiles-and-logon/retrieve-certificate-to-troubleshoot-windows-hello-for-business
\[3] troubleshoot/windows-server/support-tools/script-to-view-msds-keycredentiallink-attribute-value
\[4] security/identity-protection/hello-for-business/deploy/on-premises-cert-trust-enroll
\[5] intune/intune-service/protect/windows-hello
\[6] Windows Client Q\&A (TPM requirements)
\[7] Windows Client Q\&A (GPO settings)
\[8] Windows Client Q\&A (Cloud Trust)
\[9] troubleshoot/windows-client/user-profiles-and-logon/event-id-300
\[10] troubleshoot/windows-client/user-profiles-and-logon/windows-hello-errors-during-pin-creation
\[11] security/hardware-security/tpm/initialize-and-configure-ownership-of-the-tpm
\[12] KB4593226 (WS2016 update)
\[13] KB4592440 (WS2019 update)
\[14] Active Directory Federation Services diagnostics

