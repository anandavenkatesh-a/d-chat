# Security & Verification

## Signing certificate

Every official release of D-Chat is signed with the same certificate. Its
identity is intentionally **not** a real person's name:

```
CN=d-chat, OU=d-chat, O=d-chat
```

**SHA-256 fingerprint (constant across every release):**
```
ee7e6a6d165029ddfe1a17a79f0d6dc3392fe76771a51c1f5d3a8e5293c2a543
```

If a downloaded APK's signer fingerprint doesn't match this exactly, **do
not install it** — it was not published by this project, regardless of
where you got it or what it's named.

## How to verify a release

```bash
# 1. File integrity — did the download complete correctly, unmodified?
sha256sum d-chat-vX.X.X.apk
# Compare against the "SHA-256 (file)" value on that specific release's
# GitHub Releases page. This value is DIFFERENT for every version.

# 2. Publisher authenticity — is this genuinely from the same source
#    as every other release, not just a valid-looking file?
apksigner verify --print-certs d-chat-vX.X.X.apk
# Compare the "Signer #1 certificate SHA-256 digest" against the
# fingerprint above. This value is the SAME for every version, forever —
# that's what makes it useful for confirming continuity over time.
```

Both checks matter, and they check different things: the file checksum
confirms *this specific download* wasn't corrupted or swapped in transit;
the certificate fingerprint confirms *this release, and every one before
it,* genuinely came from the same publisher — which is what actually
protects you if this GitHub account, or this page, were ever compromised
in the future.

## Reporting a security issue

If you find a genuine security vulnerability (not a general bug — see the
app repo's Issues for those), please report it privately rather than
opening a public issue first:

*(add a contact method here — an email address that doesn't require an
account to reach, or a note on using GitHub's private security advisory
feature)*

## Threat model

**What D-Chat protects against:**
- The relay learning your real identity or IP address
- The relay reading your message content
- Your ISP or a network observer seeing who you're communicating with or
  what's being said
- A stolen phone exposing your chat history (nothing is stored outside
  the device unless you explicitly export a password-protected backup)

**What D-Chat does not currently protect against:**
- A future compromise of your private key exposing past messages
  (no forward secrecy yet)
- A network observer determining that you specifically are using Tor
  (contents and destination are hidden; Tor *usage itself* is not)
- Compromise of the device itself while unlocked and in use
- A relay operator correlating connection timing and which device IDs
  talk to which, even though message content and IP remain hidden

If your safety depends on properties not listed above as protected,
this tool is not sufficient on its own — treat it as one layer, not a
complete solution.
