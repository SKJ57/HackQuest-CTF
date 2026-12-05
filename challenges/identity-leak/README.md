# Identity Leak (100)

**Event:** TCS HackQuest Season 11
**Category:** Digital forensics / certificate analysis
**Flag:** `HQ11{519f2daf7853e7412b6c6f31edf7a9d3}`

## Challenge description

A request was approved, a name vouched for, and a document trusted without question. Weeks later, the security team found that someone outside the organization knew things they shouldn't, with no sign of a break-in. The trail led to a single document containing an overlooked piece of information.

![Identity Leak challenge card on the dashboard](screenshots/01-challenge-card.png)

## Provided files

- `cert_C00CcFBBCe.pem` — an X.509 certificate
- `key_C00CcFBBCe.pem` — its private key

Two files, but the story only talks about one *document*, so the key was likely just there to look important.

## Approach

**Step 1: Dump the whole certificate.** The hint says "overlooked," so instead of only checking the subject/issuer like usual, I dumped every field:

```bash
openssl x509 -in cert_C00CcFBBCe.pem -noout -text
```

**Step 2: Check the standard fields.** All normal and self-signed:

- Subject and issuer: `CN=auth.hackquest.local`
- Signature algorithm: `ecdsa-with-SHA256`
- Public key: EC P-256 (`prime256v1`)
- Validity: Dec 2026 – Dec 2027

Nothing jumped out there.

**Step 3: Check the extensions.** Scrolling through X509v3 extensions, one entry has no business being there: **Netscape Comment**, holding a base64 blob. A certificate has no reason to carry free text in that field — that's the overlooked piece of information.

![openssl x509 -text output — the Netscape Comment extension](screenshots/02-openssl-netscape-comment.png)

```
Netscape Comment:
    SFExMXs1MTlmMmRhZjc4NTNlNzQxMmI2YzZmMzFlZGY3YTlkM30=
```

**Step 4: Decode it.**

```bash
echo 'SFExMXs1MTlmMmRhZjc4NTNlNzQxMmI2YzZmMzFlZGY3YTlkM30=' | base64 -d
```

That's the flag, straight out of the terminal.

![Decoding the Netscape Comment with base64 -d — flag appears](screenshots/03-decode-flag.png)

## Flag

`HQ11{519f2daf7853e7412b6c6f31edf7a9d3}`

## Notes on the key file

Never touched it — it was a decoy. Nothing in it was needed to get the flag.

## Takeaway

Certificates carry free-text and extension fields (Netscape Comment, SANs, custom OIDs) that people forget are world-readable the moment the certificate is handed out. Anything sensitive placed there — internal hostnames, naming schemes, stray notes — leaks to anyone who runs `openssl x509 -text` on it.

## Tools used

OpenSSL, on Kali Linux.
