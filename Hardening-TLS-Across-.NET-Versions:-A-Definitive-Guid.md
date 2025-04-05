# **Hardening TLS Across .NET Versions: A Definitive Guide**

## 1. Introduction

Transport Layer Security (TLS) underpins the confidentiality and integrity of data transmitted over networks. Over time, vulnerabilities have prompted the deprecation of older protocols (e.g., SSLv3, TLS 1.0, TLS 1.1) and weaker cipher suites. The .NET ecosystem offers multiple ways to enforce modern, secure TLS configurations—both at the **operating system (OS) level** (via Schannel in Windows, configurable through the Registry or Group Policy) and within .NET code or configuration files.

This guide outlines how to:

1. Disable outdated protocols (SSL 3.0, TLS 1.0, TLS 1.1) at the OS level, using Group Policy or direct registry edits.  
2. Enforce TLS 1.2 or TLS 1.3 in .NET Framework 3.5, 4.x, and .NET (Core) 5/6/7+ projects.  
3. Configure cipher suites and advanced cryptographic settings for a secure posture.  

By implementing the methods presented here, you can mitigate the risk posed by known cryptographic vulnerabilities and ensure robust data protection.

---

## 2. Enforcing TLS at the Operating System Level

On Windows, the Schannel Security Support Provider is the underlying subsystem that implements TLS/SSL. Modern .NET versions often rely on Schannel’s settings by default, making it crucial to configure the OS properly. You can do this either **manually (via registry)** or **centrally (via Group Policy)**.

### 2.1 Configuring TLS via Group Policy

Modern Windows versions (Windows 10, 11, Windows Server 2016, 2019, 2022) allow some Schannel protocol and cipher settings to be managed through Local Group Policy or domain-based Group Policy Objects (GPOs). Below are key paths and steps.

1. **Local Group Policy**  
   - Run `gpedit.msc`.  
   - Navigate to:  
     ```
     Computer Configuration
       → Administrative Templates
         → Network
           → SSL Configuration Settings
     ```
   - Depending on your Windows version, you may see **“SSL Cipher Suite Order”** or similar policy settings. You can edit these settings to specify or reorder cipher suites and disable older protocols.

2. **Domain Group Policy**  
   - Open the **Group Policy Management Console** (`gpmc.msc`) on a domain controller.  
   - Create or edit a GPO linked to the OU or domain where you wish to enforce TLS settings.  
   - Navigate to the same path as above:  
     ```
     Computer Configuration
       → Policies
         → Administrative Templates
           → Network
             → SSL Configuration Settings
     ```
   - Configure the **SSL Cipher Suite Order** and any additional TLS/SSL settings available.  
   - If you need to disable specific TLS versions via GPO, you may need an ADMX template or consider direct Registry-based GPO settings (see 2.2 below).

> **Important**: Not all protocol-level Schannel settings are exposed via the default SSL Configuration policy in every Windows version. In some cases, you may still have to employ registry-based GPO preferences to disable TLS 1.0/1.1 or SSL 3.0. 

### 2.2 Registry Settings (Manual or via GPO Preferences)

If Group Policy’s native “SSL Configuration Settings” do not cover all your needs (e.g., disabling TLS 1.0 or TLS 1.1 specifically), you can configure the registry directly. This can be done manually on each server, or more efficiently by using **Group Policy Preferences** to push the registry changes to multiple machines.

**Key Registry Paths** for Schannel on Windows:

- **Protocol Control**  
  ```
  HKEY_LOCAL_MACHINE\SYSTEM\CurrentControlSet\Control\SecurityProviders\SCHANNEL\Protocols
  ```
- **Cipher Suite Configuration**  
  ```
  HKEY_LOCAL_MACHINE\SYSTEM\CurrentControlSet\Control\SecurityProviders\SCHANNEL\CipherSuites
  HKEY_LOCAL_MACHINE\SYSTEM\CurrentControlSet\Control\SecurityProviders\SCHANNEL\Ciphers
  ```

#### 2.2.1 Disabling SSL 3.0, TLS 1.0, TLS 1.1

Under each protocol folder (for example, `SSL 3.0`, `TLS 1.0`, `TLS 1.1`), you have **Server** and **Client** subkeys. Create or set these `DWORD` values:

- **Enabled** = `0`  
- **DisabledByDefault** = `1`  

For instance, to disable TLS 1.0 for the **Server** role:
```
[HKEY_LOCAL_MACHINE\SYSTEM\CurrentControlSet\Control\SecurityProviders\SCHANNEL\Protocols\TLS 1.0\Server]
"Enabled"=dword:00000000
"DisabledByDefault"=dword:00000001
```
And similarly for the **Client** subkey. This ensures your machine neither offers nor attempts these older protocols.

#### 2.2.2 Enabling Only TLS 1.2 (and/or TLS 1.3)

Make sure for `TLS 1.2` (and `TLS 1.3` if supported by your Windows version) you have:
```
"Enabled"=dword:00000001
"DisabledByDefault"=dword:00000000
```
TLS 1.3 is fully supported on Windows Server 2022 and Windows 11, and partially on newer builds of Windows 10/Server 2019 with specific updates installed.

#### 2.2.3 Cipher Suites and Forward Secrecy

Modern security practice demands the use of **elliptic-curve Diffie-Hellman ephemeral (ECDHE)** key exchange and strong ciphers. You can configure the cipher suite order via this registry path:
```
HKEY_LOCAL_MACHINE\SOFTWARE\Policies\Microsoft\Cryptography\Configuration\SSL\00010002
```
(Set the `Functions` or `Enabled` string value to your desired cipher suite order.)

A typical modern cipher suite list (truncated example) emphasizing forward secrecy might include:
- `TLS_ECDHE_RSA_WITH_AES_128_GCM_SHA256`  
- `TLS_ECDHE_RSA_WITH_AES_256_GCM_SHA384`  
- `TLS_CHACHA20_POLY1305_SHA256` (if available)  

Remove or deprioritize weak suites like `3DES`, `RC4`, or non-ephemeral DH.

---

## 3. Configuring .NET Framework 3.5 and 4.x

### 3.1 Overview of Differences

- **.NET Framework 3.5/4.0**: Do not automatically use modern TLS versions unless explicitly enabled via registry or code.  
- **.NET Framework 4.5 to 4.6**: Support TLS 1.2 but often require an update or manual opt-in.  
- **.NET Framework 4.7+**: By default, these versions use the OS TLS settings if not overridden by application code or config.

### 3.2 Force .NET to Use System-Default TLS (Recommended for 4.7+)

Starting with .NET 4.7, the recommended approach is to rely on the system’s TLS defaults. This is controlled by `SchUseStrongCrypto` and `SystemDefaultTlsVersions` registry keys:

```
[HKEY_LOCAL_MACHINE\SOFTWARE\Microsoft\.NETFramework\v4.0.30319]
"SystemDefaultTlsVersions"=dword:00000001
"SchUseStrongCrypto"=dword:00000001

[HKEY_LOCAL_MACHINE\SOFTWARE\Wow6432Node\Microsoft\.NETFramework\v4.0.30319]
"SystemDefaultTlsVersions"=dword:00000001
"SchUseStrongCrypto"=dword:00000001
```
When enabled, .NET automatically aligns with the OS-level configuration (e.g., if Windows is set to TLS 1.2 only, the .NET app will also only use TLS 1.2).  
These registry settings can likewise be deployed via **Group Policy Preferences** to manage them across multiple servers/workstations.

### 3.3 Programmatic Overrides (All .NET Framework Versions)

In code, you can force the protocol version, for instance:
```csharp
using System.Net;
using System.Net.Security;

// .NET Framework 4.5+ sample
ServicePointManager.SecurityProtocol = SecurityProtocolType.Tls12;

ServicePointManager.CheckCertificateRevocationList = true;

// If you're using SslStream:
SslProtocols enabledSslProtocols = SslProtocols.Tls12;
var sslStream = new SslStream(networkStream, false,
    new RemoteCertificateValidationCallback(ValidateServerCertificate),
    null);
sslStream.AuthenticateAsClient("example.com", null, enabledSslProtocols, true);
```
**Note**: If using older frameworks (3.5 or 4.0), ensure you have the patches/updates that add TLS 1.2 support.

### 3.4 App.Config or Machine.Config

For **.NET Framework 4.5+** applications, you can also enforce certain cryptographic behaviors in the `.config` file:
```xml
<configuration>
  <runtime>
    <!-- .NET 4.6+ TLS 1.2 enforcement -->
    <AppContextSwitchOverrides value="Switch.System.Net.DontEnableSystemDefaultTlsVersions=false"/>
  </runtime>
</configuration>
```
Additionally, ensure that your application does not explicitly force older protocols in code.

---

## 4. Hardening in .NET (Core) 5, 6, and Later

### 4.1 Defaults Align with OS

By default, modern .NET (Core) versions rely on the **underlying OS** (e.g., Schannel on Windows, OpenSSL on Linux) for SSL/TLS configuration. Thus, if Windows is configured to allow only TLS 1.2 and TLS 1.3, .NET code typically adheres to that automatically.

### 4.2 Programmatic Control

If you need to specify protocols directly, you can do so via `SslProtocols` or `HttpClientHandler`:
```csharp
using System.Net.Http;
using System.Net.Security;
using System.Security.Authentication;

var handler = new HttpClientHandler
{
    // For example, strictly enforce TLS 1.2
    SslProtocols = SslProtocols.Tls12,
    CheckCertificateRevocationList = true
};

using var client = new HttpClient(handler);
// ...
```
**Note**: Over-specifying protocols can reduce future flexibility (e.g., blocking adoption of TLS 1.3). Generally, rely on system defaults unless you must enforce a specific version.

---

## 5. Advanced Considerations

### 5.1 Certificate Pinning and Verification

Besides enforcing TLS versions, you can bolster security by implementing **certificate pinning** (verifying the server’s public key or certificate fingerprint against a known set of values). While complex to maintain, pinning can mitigate sophisticated man-in-the-middle (MITM) attacks.

### 5.2 Handling Legacy Clients

If you must support older clients or .NET applications that only speak TLS 1.0 or 1.1, consider:

1. **Dedicated Legacy Endpoints**: A separate server or load balancer that accommodates older protocols, while your main environment remains hardened.  
2. **Phase-Out Strategy**: Plan for the sunset of older protocols. Provide timelines and migration paths for stakeholders.

### 5.3 Testing and Validation

1. **Local Testing**: Tools like `openssl s_client` on Linux or `testssl.sh` can verify which protocols/ciphers your server offers.  
2. **External Scanning**: Online services such as SSLLabs provide a rating and highlight weak ciphers or deprecated protocols.  
3. **Application Logging**: In .NET, enable verbose network logging or use diagnostic traces to confirm which TLS versions are negotiated.

---

## 6. Summary Checklist

1. **OS-Level Hardening**  
   - Use **Group Policy** (if domain-joined) or **Local Group Policy** to manage TLS settings and cipher suites.  
   - Disable SSL 3.0, TLS 1.0, and TLS 1.1. Enable only TLS 1.2 (and possibly TLS 1.3).  
   - Order cipher suites to prioritize ECDHE + AES-GCM.  
2. **.NET Framework 3.5/4.x**  
   - Install patches for TLS 1.2 support if on older versions.  
   - Use registry keys `SchUseStrongCrypto` and `SystemDefaultTlsVersions` for .NET 4.7+.  
   - Optionally set `ServicePointManager.SecurityProtocol = Tls12` in code.  
3. **.NET (Core) / 5+**  
   - Rely on OS defaults for simpler maintenance and automatic adoption of new standards.  
4. **Testing**  
   - Use local and external scanning tools to confirm only modern protocols are available.  
   - Monitor .NET logs or diagnostic traces.  
5. **Certificate Hygiene**  
   - Keep certificates updated (2048-bit RSA or ECDSA).  
   - Implement strict revocation checks (OCSP or CRL).

By leveraging both **Group Policy** and **registry-based** management of Schannel settings on Windows—coupled with thoughtful .NET application configurations—you can eliminate older, vulnerable encryption protocols and protect data-in-transit effectively. This multi-layered approach ensures that .NET applications, from legacy frameworks to the latest .NET releases, remain aligned with best practices for TLS and cryptographic security.