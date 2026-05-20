---
title: Privacy Policy
permalink: /privacy/
---

# Renaissance Architect Academy — Privacy Policy

**Effective date:** 2026-05-20
**Last updated:** 2026-05-20

## Summary

Renaissance Architect Academy ("the App") is an educational game published by Marina Pollak. The App collects no personally identifiable information (PII) and stores all gameplay progress locally on the user's device. Optional AI conversation features route requests through a secure proxy server that does not log user content. This policy explains what data the App handles and how.

## What we collect

**We do not collect personally identifiable information.** The App does not ask for, store, or transmit any of the following on our servers:

- Your name, email address, or contact info
- Your age, date of birth, or demographic info
- Your location
- Your contacts, photos, or files
- Behavioral analytics or usage telemetry

## What stays on your device

The following data is stored exclusively on your device and never transmitted to us:

- Game progress (which buildings you have completed, which lessons you have read, your collected materials and crafted items)
- Your chosen apprentice name and avatar
- Notebook drawings and notes
- App settings (sound, theme, text size)

You can delete all of this data at any time by uninstalling the App.

## AI conversation features

The App offers optional AI-powered conversational features (the in-game bird companion). When you send a message through these features:

1. Your message is sent to a Cloudflare Worker proxy (`raa-api.pollak.workers.dev`) operated by Marina Pollak.
2. The proxy forwards the message to Anthropic (for Claude) and ElevenLabs (for text-to-speech audio) via their commercial APIs.
3. Anthropic's and ElevenLabs' privacy policies govern how those providers handle the message content. See [Anthropic Privacy Policy](https://www.anthropic.com/legal/privacy) and [ElevenLabs Privacy Policy](https://elevenlabs.io/privacy).
4. We do not log, store, or analyze the content of these messages on our proxy.

The proxy uses Apple App Attest to verify that requests come from a legitimate installation of the App. App Attest attests the device, not the user — it does not identify or track individuals.

## Children's privacy

This App is designed for educational use and may be used by children. In compliance with the U.S. Children's Online Privacy Protection Act (COPPA) and similar laws in other jurisdictions, we do not knowingly collect any personally identifiable information from children under 13 (or the applicable age in your jurisdiction). If you believe a child has provided us with personal information through the App, please contact us so we can address it.

## Third-party services

The App integrates with the following third-party services. Their privacy policies apply to data they process:

- **Apple Game Center** — optional achievements and leaderboards. Governed by [Apple Privacy Policy](https://www.apple.com/legal/privacy/).
- **Apple App Attest** — device-only attestation, no user identification. Governed by Apple's privacy policy.
- **Anthropic** — AI conversation features (Claude API). Governed by [Anthropic Privacy Policy](https://www.anthropic.com/legal/privacy).
- **ElevenLabs** — text-to-speech audio. Governed by [ElevenLabs Privacy Policy](https://elevenlabs.io/privacy).
- **Wolfram Alpha** — optional educational math/science queries. Governed by [Wolfram Privacy Policy](https://www.wolfram.com/legal/privacy/wolfram).
- **Apple TestFlight / App Store** — distribution and diagnostics. Governed by Apple's privacy policy.

## Data retention and deletion

Because we do not collect personal data, we have nothing to retain or delete on our servers. Game data on your device is removed when you uninstall the App.

## Security

Data transmitted to our proxy is encrypted in transit using HTTPS/TLS. Apple App Attest cryptographically verifies that requests come from a legitimate installation, preventing third parties from misusing our infrastructure.

## Changes to this policy

If we update this policy, we will revise the "Last updated" date above. Material changes will be communicated through the App's release notes on the App Store.

## Contact

For privacy questions or requests, contact:

**TODO:** _Marina to add new dedicated email address before publishing._
