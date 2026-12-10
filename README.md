[README.md](https://github.com/user-attachments/files/36184544/README.md)
# defender-pqc-cert-hunt

KQL for Microsoft Defender advanced hunting: find RSA-2048 and P-256 certificates on your devices, then sort them by **who has to replace them**.

> A raw hunt for quantum-vulnerable certificates mostly finds other people's certificates. In a lab test, 1,651 hits came down to **4 that were ours to fix**, and all 4 had already expired.

## Why this matters

Neither RSA-2048 nor ECDSA P-256 is broken today, but both now have end dates:

| Key | Why it is flagged |
| --- | --- |
| RSA below 3072 bits (in practice RSA-2048) | NIST IR 8547 (final, 27 Oct 2026) deprecates all RSA and elliptic-curve keys after 2030 and disallows them after 2035. The NSA's interim baseline for roots is RSA-3072 or P-384. |
| ECDSA P-256 | The NSA's December 2026 advisory flags curves other than P-384 and P-521. Chrome will distrust P-256 certificate authority keys from 15 March 2027. |

"Flagged" means the certificate needs a replacement plan, not an emergency fix.

## What the lab run showed

| Step | Result |
| --- | --- |
| 1. Broad hunt (certificate × device rows) | 1,651 |
| Trusted roots and self-signed certificates removed | 120 |
| Vendor code-signing certificates removed | 81 |
| Ownership triage: certificates that were ours | **4 (all expired)** |

The other 77 were public CA intermediates cached by Windows and certificates that Microsoft issues and renews itself (Entra device identity, Entra peer-to-peer, Windows 365 / Azure Virtual Desktop).

## Requirements

- Microsoft Defender XDR, with devices onboarded to Defender for Endpoint and Defender Vulnerability Management.
- Run the queries in the Defender portal: **Hunting > Advanced hunting**. The `DeviceTvmCertificateInfo` table exists only there, not in Sentinel, Log Analytics or Azure Resource Graph.
- Set the time range to **Last 30 days**. The certificate table is a snapshot, but device names come from `DeviceInfo`.

## The queries

| File | What it does |
| --- | --- |
| [`01-broad-hunt.kql`](01-broad-hunt.kql) | Every RSA certificate below 3072 bits and every ECDSA P-256 certificate, one row per device |
| [`02-store-breakdown.kql`](02-store-breakdown.kql) | Counts certificates by Windows store (Root, CA, My and so on), the strongest clue to ownership |
| [`03-ownership-triage.kql`](03-ownership-triage.kql) | Labels every weak certificate by owner and counts them |
| [`04-actionable-list.kql`](04-actionable-list.kql) | Keeps only your certificates, with device count, example devices, expiry and a suggested action |

## Quick start

1. Open `03-ownership-triage.kql` and replace the placeholder CA names in `MyOrgCAs` with your internal CA names. Without them, your own intermediates are labelled as public CAs.
2. Run it to see how the weak certificates split between you and everyone else.
3. Copy the same `MyOrgCAs` list into `04-actionable-list.kql`, run it and export the result to CSV. That is the start of your remediation plan.

## How ownership is decided

| Owner label | How it is recognised | Who replaces it |
| --- | --- | --- |
| Customer: internal PKI | Issuer or subject is one of your CA names | You: plan a new CA hierarchy |
| Customer: review | In the `My` store and matches no vendor pattern | You: server, client, Wi-Fi and VPN certificates |
| Customer: App Proxy connector | Issued by Microsoft's connector registration CA | Microsoft issues it; you keep the connector healthy |
| Platform: OS trust store | `Root`, `AuthRoot` or `Disallowed` store, or self-signed | The operating system, via updates |
| Public CA: cached intermediate | `CA` store, not your CA | The public CA |
| Microsoft: software signing | Issuer or subject starts with "Microsoft" | Microsoft |
| Microsoft: Entra device identity | Issuer "MS-Organization…", or a device-ID subject with no issuer | Microsoft |
| Microsoft: Windows 365 / AVD | "CCME" or "Commercial Cloud Root" CAs, "ameroot", the AVD agent | Microsoft |

## What to do with what is yours

| Finding | Action |
| --- | --- |
| Expired certificate | Remove it, then confirm which certificate is now in use and check its key |
| Valid server or client certificate on RSA-2048 | Replace at renewal with RSA-3072 or ECDSA P-384, from a CA whose own key is not P-256 |
| Your internal CA on RSA-2048 or P-256 | Plan a new hierarchy on RSA-3072 or P-384 now, and post-quantum next |
| Certificate pushed to many devices (Wi-Fi, VPN, device identity) | Plan early: these are the most expensive to replace |
| Vendor-, OS- or public-CA-managed certificate | No action: track the vendor's roadmap |

## Limitations

- **Patterns come from one lab tenant.** Check the "Customer: review" and "Unclassified" rows by hand, and add patterns for other vendors you find.
- **Signature, not key.** Defender's `SignatureAlgorithm` describes how a certificate was signed. Treat each hit as a lead and confirm the key on the certificate itself.
- **Expiry dates.** If `ExpiresOn` comes back empty in query 04, the date format didn't parse; read the `ExpirationDate` column instead.
- **Coverage.** Only Windows certificate stores on onboarded devices. Linux and Java keystores, network appliances, HSMs and Azure services (Key Vault, Application Gateway, Front Door) need their own tooling.
- **Weak only.** The queries list certificates below the threshold, not the ones that already pass.

## Contributing

Pull requests are welcome, especially ownership patterns for other vendors and corrections from other tenants.

## Disclaimer

Personal project, not an official Microsoft product or guidance. Provided as is, without warranty. Validate the results before acting on them.

## References

- [NIST IR 8547 final, 27 Oct 2026 (summary)](https://postquantum.com/security-pqc/nist-ir-8547-final/)
- [NSA advisory PP-26-4956, 2 Dec 2026 (summary)](https://postquantum.com/security-pqc/nsa-post-quantum-advisory/)
- [Chrome to distrust ECDSA P-256 CA keys from 15 March 2027](https://www.bleepingcomputer.com/news/security/google-chrome-to-block-ecdsa-p-256-ca-certs-amid-cryptography-warnings/)
- [DeviceTvmCertificateInfo table](https://learn.microsoft.com/en-us/defender-xdr/advanced-hunting-devicetvmcertificateinfo-table)

## License

MIT. See [LICENSE](LICENSE).
