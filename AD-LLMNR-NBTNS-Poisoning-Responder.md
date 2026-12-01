# Active Directory: LLMNR/NBT-NS Poisoning & Offline Hash Cracking (Responder)

| | |
|---|---|
| **Environment** | Windows Server 2022 Domain Controller (DC01) + Windows 10 domain client |
| **Severity** | 🔴 Critical |
| **Tool** | Responder, John the Ripper |
| **Status** | Confirmed — NTLMv2 hash captured and cracked offline |

[← Back to README](./README.md)

## Executive Summary

Built a small Active Directory lab consisting of a Windows Server 2022 domain controller (DC01) and a domain-joined Windows 10 client. Using Responder, poisoned LLMNR and NBT-NS name resolution traffic on the local network to impersonate a non-existent SMB share. When the Windows 10 client mistakenly tried to authenticate to that fake share, its NTLMv2 challenge/response hash was captured for the domain user `jsmith`. The captured hash was then cracked offline using John the Ripper, recovering the user's plaintext password.

## Technical Details

| Field | Value |
|-------|-------|
| **Vulnerability Class** | LLMNR/NBT-NS Poisoning → NTLMv2 Hash Capture → Offline Cracking |
| **Protocols Abused** | LLMNR (UDP 5355), NBT-NS (UDP 137) |
| **Target User** | `jsmith` (domain account) |
| **Capture Tool** | Responder |
| **Cracking Tool** | John the Ripper (offline, dictionary/wordlist attack) |

## Methodology

1. **Lab setup** — Deployed a Windows Server 2022 instance as a domain controller (`DC01`) and promoted it to run Active Directory Domain Services. Joined a Windows 10 VM to the domain as a standard client.
2. **Listening for broken name resolution** — When a Windows host mistypes a hostname or tries to reach a resource that doesn't exist via standard DNS, it falls back to LLMNR and then NBT-NS, broadcasting "does anyone know this name?" to the local network. By default, any host on the segment can answer.
3. **Poisoning the response** — Ran Responder on the attacking host, which listens for these LLMNR/NBT-NS broadcast queries and answers them, claiming to be whatever host the client was looking for. This causes the Windows 10 client to believe the attacker's machine is the legitimate resource.
4. **Coercing authentication** — The client, believing it had found the resource, attempted to authenticate to it over SMB as the logged-in domain user. Responder's built-in fake SMB server accepted the connection attempt and captured the resulting NTLMv2 challenge/response exchange, which is cryptographically tied to the user's password but not the plaintext itself.
5. **Offline cracking** — Took the captured NTLMv2 hash (format `jsmith::DOMAIN:...`) offline and ran it through John the Ripper against a wordlist, successfully recovering the plaintext password without ever touching the live domain controller or triggering a lockout policy.

## Evidence

- Responder logged a successful NTLMv2 capture for user `jsmith` during the SMB authentication attempt from the Windows 10 client.
- John the Ripper successfully cracked the captured hash offline (plaintext password redacted from this report; confirmed recovered via dictionary attack).

## Detection

- **Network monitoring** — A host answering an unusually high volume of LLMNR (UDP 5355) and NBT-NS (UDP 137) broadcast queries, especially one not expected to provide name resolution, is a strong indicator of Responder-style poisoning. This can be detected with Suricata/Zeek signatures or simply by baselining which hosts normally respond to these protocols.
- **Endpoint logging** — Windows Event ID 4648 (explicit credential logon) or unusual outbound SMB (445) connection attempts to unfamiliar hosts can indicate a client was tricked into authenticating somewhere unexpected.
- **Honeytoken accounts** — Seeding a domain with a decoy account and alerting on any authentication attempt against it is a reliable way to catch active LLMNR/NBT-NS poisoning in progress, since legitimate traffic should never reference it.

## Remediation Recommendations

1. **Disable LLMNR** — Via Group Policy: *Computer Configuration → Administrative Templates → Network → DNS Client → Turn OFF Multicast Name Resolution* → Enabled. This removes the fallback protocol entirely when DNS fails.
2. **Disable NBT-NS** — Per network adapter: Network adapter properties → TCP/IPv4 → Advanced → WINS tab → *Disable NetBIOS over TCP/IP*. Can be scripted/pushed via GPO across the domain for consistency.
3. **Enforce SMB signing** — Require SMB signing domain-wide (*Microsoft network client/server: Digitally sign communications (always)*) so a relayed or spoofed SMB session can't be trivially accepted even if a client is tricked into connecting.
4. **Strong, unique passwords + account protections** — NTLMv2 hashes captured this way are only valuable if they can be cracked; enforcing long, complex passwords and placing sensitive accounts in the **Protected Users** security group (which disables NTLM for them) significantly raises the bar.
5. **Network segmentation** — Restrict broadcast domains so an attacker's foothold on one segment can't poison name resolution traffic for the entire corporate network.

---

> This report documents activity performed in an isolated, personal Active Directory lab environment for educational purposes only.
