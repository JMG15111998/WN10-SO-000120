# WN10-SO-000120

# Windows 10 Vulnerability Management Lab: WN10-SO-000120

## Overview

This report details the full lifecycle of identifying, simulating, remediating, and verifying the STIG vulnerability **WN10-SO-000120 – The Windows SMB server must be configured to always perform SMB packet signing** using Azure and Tenable. The lab includes provisioning, scan setup, remediation via PowerShell, and confirmation through authenticated re-scan.

---

## Table of Contents

1. [Lab Setup](#lab-setup)
2. [Vulnerability Simulation](#vulnerability-simulation)
3. [Tenable Scan Configuration](#tenable-scan-configuration)
4. [Vulnerability Discovery](#vulnerability-discovery)
5. [Remediation](#remediation)
6. [Post-Remediation Verification](#post-remediation-verification)
7. [Security Rationale](#security-rationale)
8. [Screenshots](#screenshots)
9. [Cleanup Recommendations](#cleanup-recommendations)

---

## Lab Setup

### Azure VM Provisioning

- **OS**: Windows 10 (latest available image)
- **VM Size**: Standard B2s or higher
- **Resource Group**: Place all related assets in a dedicated group
- **Credentials**: Use secure, unique credentials — **never use `labuser/Cyberlab123!`**
- **NSG Configuration**:
  - Allow inbound RDP (TCP/3389) from secure IP
  - Allow inbound from Tenable scanner
  - Deny all other unnecessary ports

### VM Configuration

#### Disable Windows Firewall (for scanning only)

```shell
wf.msc
```

#### Enable Remote Access via Registry

```powershell
Set-ItemProperty -Path "HKLM:\SOFTWARE\Microsoft\Windows\CurrentVersion\Policies\System" `
-Name "LocalAccountTokenFilterPolicy" -Value 1 -Type DWord -Force
```

---

## Vulnerability Simulation

### WN10-SO-000120 – SMB Server Must Require Signing

**Description**: SMB signing ensures the authenticity and integrity of SMB communications. This STIG requires the server to enforce it.

#### Simulate Vulnerable State

To simulate the vulnerability, set the registry key to a non-compliant value:

```powershell
Set-ItemProperty -Path "HKLM:\SYSTEM\CurrentControlSet\Services\LanmanServer\Parameters" `
-Name "RequireSecuritySignature" -Value 0
```

📸 *Screenshot Placeholder: `1_simulate_smb_signature_disabled.png`*

---

## Tenable Scan Configuration

### Template: Advanced Network Scan

- **Basic Settings**:
  - Remote Registry: Enabled
  - Admin Shares: Enabled
  - Server Service: Enabled

- **Discovery Settings**:
  - Ping remote host
  - Fast network discovery
  - TCP port scanners

- **Assessment Settings**:
  - Use admin credentials for authenticated scans
  - Enable thorough tests

- **Compliance Checks**:
  - Apply **DISA Microsoft Windows 10 STIG**

---

## Vulnerability Discovery

After executing the scan:

- Search for **WN10-SO-000120**
- Result: Tenable will report the registry value is set incorrectly (i.e., not `1`)

📸 *Screenshot Placeholder: `2_discovery_tenable_smb_signing.png`*

---

## Remediation

Apply the required registry configuration:

```powershell
Set-ItemProperty -Path "HKLM:\SYSTEM\CurrentControlSet\Services\LanmanServer\Parameters" `
-Name "RequireSecuritySignature" -Value 1
```

📸 *Screenshot Placeholder: `3_registry_fix_smb_signing.png`*

---

## Post-Remediation Verification

1. **Re-scan the system** with the same Tenable template.
2. **Manual verification** via PowerShell:

```powershell
Get-ItemProperty -Path "HKLM:\SYSTEM\CurrentControlSet\Services\LanmanServer\Parameters" `
-Name "RequireSecuritySignature"
```

Expected Output:
```plaintext
RequireSecuritySignature : 1
```

📸 *Screenshot Placeholder: `4_verification_smb_signing_enabled.png`*

---

## Security Rationale

Failing to require SMB signing makes the system vulnerable to:

- Man-in-the-middle attacks (MITM)
- SMB session hijacking
- Packet tampering without detection

Requiring packet signing strengthens data integrity in SMB communications, especially on untrusted or shared networks.

---

## Screenshots

| Step                          | Screenshot Placeholder                  |
|-------------------------------|------------------------------------------|
| Simulated Vulnerability       | `1_simulate_smb_signature_disabled.png`  |
| Tenable Vulnerability Scan    | `2_discovery_tenable_smb_signing.png`    |
| Registry Fix Applied          | `3_registry_fix_smb_signing.png`         |
| Verification After Remediation| `4_verification_smb_signing_enabled.png` |

---

## Cleanup Recommendations

- Delete the Azure resource group to remove VM, NICs, NSGs, disks.
- Clear RDP access and scanner IP rules.
- Rotate credentials used in scan and lab environment.
- Archive Tenable results before teardown.

---

## Notes

- **Vulnerability ID**: WN10-SO-000120
- **Category**: SMB Security / STIG Compliance
- **Fix Time**: <1 minute
- **System Restart**: Optional
- **Risk Level**: High if exploited in unmanaged environments

---
