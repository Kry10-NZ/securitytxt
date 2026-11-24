# Kry10 Security Contact & PGP Key

This repository publishes the OpenPGP public key used by the Kry10 security team.
It exists as an **independent copy** of the key referenced in our
[`security.txt`](https://www.kry10.com/.well-known/security.txt), so you can confirm the key
on our website hasn't been tampered with before you send us a vulnerability report.

## Key details

| Field       | Value |
|-------------|-------|
| File        | [`security-public-key.asc`](./.well-known/security-public-key.asc) |
| User ID     | `Kry10 <security@kry10.com>` |
| Fingerprint | `EEDC AB00 D4FE 03A9 F3C7 7BCC 67B0 0B5B E099 78F7` |
| Algorithm   | RSA 3072 |
| Created     | 2025-01-31 |
| Expires     | 2027-01-31 |

## Verifying the key

### 1. Check the fingerprint of the file in this repo

```sh
gpg --show-keys --with-fingerprint .well-known/security-public-key.asc
```

`--show-keys` displays the key without importing it. The fingerprint must match the one
in the table above **exactly**.

### 2. Check the history of the key in this repo

All commits to this repository are signed. To see when the key file changed and who
signed each change:

```sh
git log --show-signature -- .well-known/security-public-key.asc
```

An unexpected or unsigned change to the key file is a red flag. If you see one, please
contact us through another channel before sending sensitive information.

## Verifying our security.txt

Our `security.txt` is signed with the key above (OpenPGP cleartext signature, as
recommended by [RFC 9116](https://www.rfc-editor.org/rfc/rfc9116)).

```sh
# Import the key once you've verified its fingerprint
gpg --import .well-known/security-public-key.asc

# Download and verify security.txt
curl -sSO https://www.kry10.com/.well-known/security.txt
gpg --verify security.txt
```

You should see `Good signature from "Kry10 <security@kry10.com>"`, and
the fingerprint shown should match the one above. Also check that:

- The `Canonical:` field matches the URL you downloaded the file from.
- The `Expires:` date has not passed. An expired file may be stale and shouldn't be relied on.

## Sending an encrypted report

Email reports to **security@kry10.com**. Please encrypt anything sensitive, such as
proof-of-concept code, exploit details or affected customer data.
**If you cannot encrypt your report, send it in plain text, we would rather know about an issue than wait.**

### Encrypting the message

Write your report in a plain text file, then:

```sh
gpg --encrypt --sign --armor \
    --recipient EEDCAB00D4FE03A9F3C77BCC67B00B5BE09978F7 \
    report.txt
```

This produces `report.txt.asc`. Paste its contents into the body of your email or attach
it. Using the full fingerprint as the recipient makes sure you encrypt to the right key.
`--sign` is optional and requires your own key; drop it if you don't have one.

### Encrypting attachments

```sh
gpg --encrypt --recipient EEDCAB00D4FE03A9F3C77BCC67B00B5BE09978F7 \
    --output poc.zip.gpg poc.zip
```

### Things to keep in mind

- **The email subject line is not encrypted.** Use something generic like
  "Security report" rather than describing the vulnerability.
- **Include your public key** (or its fingerprint) if you'd like an encrypted reply.
- Email clients with built-in OpenPGP support (for example Thunderbird) or browser
  extensions such as Mailvelope work too, as long as you've verified the fingerprint.

### What to include

- A short description of the issue and the affected product and version.
- Steps to reproduce, or a proof of concept, in enough detail that our team can confirm the behavior.
- Your assessment of the impact.
- Any suggested mitigation or fix, if you have one.
- How you would like to be credited (or not) in a published advisory.

Our complete vulnerability disclosure policy can be found at
https://www.kry10.com/company/support/vulnerability-disclosure-policy/

## Key rotation

We rotate this key before it expires, or immediately if we believe it has been
compromised. When we do:

- The new key and updated fingerprint are committed here in a signed commit.
- The old key stays in [`archive/`](./archive/) so older signatures can still be checked.
- `security.txt` and the other channels above are updated at the same time.
- If a key is revoked, its revocation certificate is published here and on keys.openpgp.org.

## Contact

- Security reports: security@kry10.com
- Policy: https://www.kry10.com/company/support/vulnerability-disclosure-policy/
- This repository is for publishing our key only. Please don't report vulnerabilities via
  GitHub issues or pull requests.