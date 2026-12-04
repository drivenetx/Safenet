# SafeNet — Enterprise PKI Middleware, Smart Card & Hardware Token Suite for Windows



**SafeNet (`SafeNet Authentication Client`)** is an enterprise-grade **cryptographic middleware and smart card driver suite** for Windows endpoints and servers. Engineered for Active Directory domains, SSL/TLS VPN authentication, digital document signing, and Windows Smart Card Logon, it enables secure hardware-backed authentication using **Thales / Gemalto SafeNet** USB tokens and smart cards.

---

### Core Components & Cryptographic Interfaces

| Layer / Module | File / Provider | Enterprise Function |
| :--- | :--- | :--- |
| **PKCS#11 Engine** | `eTPKCS11.dll` (`System32` / `SysWOW64`) | Cross-platform cryptographic interface for OpenSSL, SSH clients, Firefox, Java, and VPNs. |
| **Windows CNG / KSP** | `SafeNet Key Storage Provider` | Native Windows 10/11 cryptographic provider for Smart Card Logon, RDP, and BitLocker. |
| **Smart Card Minidriver** | `etoken.dll` / `idprime.dll` | Plug-and-Play kernel/LSA minidriver compatible with Windows Credential Guard. |
| **Background Service** | `SACSrv.exe` (`SafeNet Authentication Service`) | Monitors USB/NFC reader insertion events, token state, and certificate propagation. |
| **Tray Management UI** | `SACMonitor.exe` | User-facing token manager for PIN changes, PUK unlocks, and X.509 certificate inspection. |

---

### Supported SafeNet Authenticators

* **USB Cryptographic Tokens:** `eToken 5110`, `eToken 5110 CC`, `eToken 5110+ FIPS 140-2/3`, `eToken 5300` (USB-A / USB-C / Micro).
* **Contact & Contactless Smart Cards:** `SafeNet IDPrime MD 830 / 840 / 930 / 940`, `IDPrime 3940 FIDO`, and `eToken 4100`.
* **Supported Key Algorithms:** Hardware-isolated `RSA 2048/4096`, `ECDSA P-256/P-384/P-521`, `SHA-256/512`, and Post-Quantum Cryptography (PQC) firmware profiles.

---

### Unattended Enterprise Deployment (Intune / SCCM / GPO)

```cmd
:: Silent 64-bit installation with verbose logging and suppressed reboot
msiexec.exe /i "SafeNetAuthenticationClient-x64.msi" /qn /norestart /L*v "%ProgramData%\SafeNet_Setup.log"

:: Silent deployment without auto-launching the system tray monitor
msiexec.exe /i "SafeNetAuthenticationClient-x64.msi" /qn /norestart SACMONITORAUTOSTART=0

:: Silent repair of Smart Card Minidriver & PKCS#11 registrations
msiexec.exe /fa "SafeNetAuthenticationClient-x64.msi" /qn /norestart
```

---

### Quick Diagnostics & Common Fixes

* **Fix `"No smart card readers found"`:** Start the native Windows Smart Card service and restart the SafeNet service:
  ```cmd
  sc config SCardSvr start= auto && net start SCardSvr && net stop SACSrv && net start SACSrv
  ```
* **Enable PIN Caching for Single Sign-On (SSO):** Configure `HKLM\SOFTWARE\SafeNet\Authentication\SAC\General` to manage PIN cache timeouts across RDP and VPN sessions.
* **Verify Token Status via CLI:** Inspect connected readers and certificates using native Windows `certutil -scinfo`.

---

> **Search Keywords:** `SafeNet` • `SafeNet Authentication Client` • `SafeNet eToken 5110 Driver` • `SafeNet eToken 5300` • `eTPKCS11.dll` • `Thales SafeNet Windows 11` • `Smart Card Minidriver` • `PKI USB Token Middleware` • `Windows Smart Card Logon` • `Silent MSI SafeNet`
