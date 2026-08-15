# D-Chat

Private, end-to-end encrypted messaging routed through Tor. No phone number,
no email, no account — your identity is a cryptographic key generated on
your own device.

**[Download the latest release →](https://github.com/anandavenkatesh-a/d-chat-react/releases/latest)**
**[Landing page →](https://anandavenkatesh-a.github.io/d-chat-landing/)** *(update once GitHub Pages is live)*

---

## What this actually is

D-Chat is an Android messaging app built around one goal: neither the relay
server nor anyone observing your network traffic should be able to learn
who you are, who you're talking to, or what you're saying.

| Property | How it's true |
|---|---|
| No personal data to register | Identity is a keypair generated locally on first launch — no phone number, email, or username, ever |
| Messages are end-to-end encrypted | The relay only holds ciphertext, and only briefly, for offline delivery — it cannot read your messages |
| Relay never sees your IP | All traffic routes through a Tor hidden service |
| Local, password-protected backups | Encrypted with Argon2 (memory-hard key derivation) — the same class of protection used for crypto wallets |

## What this is *not* (yet)

Read this before trusting it with something that matters:

- **No forward secrecy.** Keys are currently static. A future key compromise
  could retroactively expose past messages.
- **Tor usage is detectable.** A capable network observer can generally tell
  a device is using Tor, even if they can't see what's inside that
  connection. If Tor itself is risky in your situation, that risk applies
  here.
- **Single relay operator, currently.** This is not yet a decentralized
  network. The relay can't read your messages or see your IP, but it can
  observe connection timing and which device IDs communicate with which.

## Verify everything yourself

Don't take any of the above on faith — check it against the source and the
published release artifacts:

```bash
# 1. Check the downloaded file wasn't corrupted or swapped in transit
sha256sum d-chat-vX.X.X.apk
# compare against the checksum on that release's page

# 2. Check it's genuinely from the same source as every other release
apksigner verify --print-certs d-chat-vX.X.X.apk
# compare the SHA-256 signer fingerprint against SECURITY.md — this value
# never changes across releases
```

Full verification details: [`SECURITY.md`](./SECURITY.md)

## Source code

Both repositories are public — read them, run them yourself, or point out
where they're wrong:

- **App**: [d-chat-react](https://github.com/anandavenkatesh-a/d-chat-react) — React Native / Expo, Android
- **Relay server**: [d-chat-relay-server](https://github.com/anandavenkatesh-a/d-chat-relay-server) — Node.js

## Platform support

Android only, currently. iOS requires a separate native Tor integration
that hasn't been built yet — see the app repo for details if you're
interested in contributing that.

## Community & bug reports

- **Bug reports**: [GitHub Issues](https://github.com/anandavenkatesh-a/d-chat-react/issues) on the app repo
- **Discord**: *(add invite link once created)* — announcements, feature discussion, and an alternative place to report issues if you'd rather not use GitHub

## Changelog

Version history across the app and relay: [`CHANGELOG.md`](./CHANGELOG.md)

## License

*(add your chosen license here)*
