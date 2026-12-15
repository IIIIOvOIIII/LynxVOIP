# LynxVOIP

**Answer and place carrier calls on your iPhone using either SIM in an Android phone.**

[简体中文](README.md) · English · [Start a rebuild](START_HERE.md) · [Build and install](docs/BUILD.md) · [Acceptance checklist](docs/ACCEPTANCE.md)

The SIMs stay in the Android phone. When a call arrives, CallKit shows the caller and the receiving SIM on your iPhone. To call someone, choose SIM 1 or SIM 2, check the line number and destination, and confirm. Android places the carrier call. Your iPhone provides the call controls, microphone and earpiece.

This repository publishes the **LynxVOIP reconstruction specification**. The original implementation remains private. The repository contains only Markdown, with no application source, binaries, executable scripts, service accounts or preconfigured servers. A coding agent can use the guides to create, build and deploy an independent implementation in a separate workspace. The Markdown files themselves do not compile into an app.

## What it does

| Feature | Experience |
| --- | --- |
| Dual SIM | Identify the receiving slot and choose the outgoing line for every call. Show the line number when supplied by the system or configured for that SIM. Calls use the carrier services available on Android, including VoLTE and Wi-Fi Calling where supported. |
| iPhone integration | Answer, decline, hang up and mute with CallKit. System Recents is enabled by default. Let the system match contact names. Calling back returns to SIM selection and confirmation. |
| Call controls | Use the earpiece, speaker, Bluetooth and in-call keypad. Wide or unfolded layouts can show the call and keypad side by side. Open diagnostics separately in Settings. |
| Direct and remote access | Prefer the local network. An optional self-hosted relay supports automatic selection, QUIC over UDP or TLS over TCP. Both relay legs use mutual TLS, with a separate encrypted session between the two phones. |
| Voice | System echo cancellation, frame timing, short-gap concealment and clock correction. Diagnostics separate each network path, transmission, playout and hardware progress. |
| Recordings | Automatically record connected calls handled through the iPhone on either SIM. Encrypted originals stay on Android. Browse, play and confirm deletion from the iPhone while idle. Low storage stops new recordings. |
| Standby and wake-up | A stoppable Android foreground service and local audio Worker wait for calls. Optional Bark and Shortcuts automation sends a notification without phone numbers. The iPhone checks the gateway for an actual ringing call before reporting it to CallKit. |

**Recording notice** — Automatic recording and the start chime are both on by default in the reference design. They have separate switches. Inform participants and obtain any necessary consent before use. If consent is uncertain, disable automatic recording first. A chime does not establish consent.

## What you need

- An Android phone you administer with an active voice SIM. Real calls require the default dialer role and either authorized system access to both directions of call audio or a compatible local Worker explicitly authorized by the owner. Microphone access alone cannot establish that the carrier receives outgoing speech.
- An iPhone. The client targets iOS 17 or later and needs microphone and local network access. Pairing by QR uses the camera. Install with a valid signing identity, for example by re-signing the generated IPA with SideStore.
- For a full build, use macOS with full Xcode, Swift, XcodeGen, a JDK, Android SDK and NDK, Gradle, Kotlin and Go. Individual component guides describe smaller build targets.
- Start on the same Wi-Fi network. Remote access requires a relay and certificates you manage. Locked-screen wake-up depends on notification automation, OS behavior and signing capabilities. Verify it on the target phone.

## How to use the guides

The detailed engineering guides are in Simplified Chinese. An English-speaking operator can give a coding agent this brief.

> Read START_HERE.md and follow its linked specifications. Work in a separate implementation directory. Build independent iOS, Android and local audio Worker targets, then add the optional relay. Preserve protocol field names, sizes and units. Run synthetic tests first. Leave real calls to the device owner. Access personal data and deploy to a device or service only with explicit authorization. Report build, installation, simulation and physical-device results separately in English. Include reproducible build and rollback instructions.

1. Give the agent [the entry point](START_HERE.md) and access to the Markdown files. Start with one component or a pair of simulated endpoints.
2. Follow the [build guide](docs/BUILD.md) to produce an Android APK and iPhone IPA. The local Worker ships in the gateway APK. The relay is a separate optional service. Once installed, scan the gateway QR code directly from the iPhone on the same Wi-Fi network. Never send the QR code to a model.
3. **Test audio first.** Enter **\*\*\*** on the iPhone keypad to reveal the simulator. Use **\*\*\*1001** or **\*\*\*1002** for the corresponding virtual line. Enable test playback, say a short phrase and pause. Expect one replay. Bare 1001 and 1002 are blocked.
4. **Check a real call with the owner.** Verify the default dialer, selected SIM, audio authorization and recording preferences. The owner operates the call. Ask both people to repeat a short phrase. A successful echo test covers only the path between the phones. Declining an incoming call rejects it on the carrier line.
5. For remote access, use the [relay guide](docs/RELAY.md) and import each device’s own identity. Check foreground, background, locked-screen, local and relayed behavior separately with the [acceptance checklist](docs/ACCEPTANCE.md).

## Component guides

| Guide | Scope |
| --- | --- |
| [iOS client](docs/IOS.md) | Layout, CallKit, callbacks, recording library, wake-up and IPA packaging |
| [Android gateway](docs/ANDROID.md) | SIM selection, permissions, carrier calls, service lifecycle and APK packaging |
| [Local audio Worker](docs/WORKER.md) | Call audio, authorization, local IPC, hardware adaptation and release |
| [Public relay](docs/RELAY.md) | Mutual authentication, route selection, provisioning, mobile adapters and deployment |
| [Shared contract](docs/CONTRACT.md) | Pairing, framing, call states, line selection, keypad and compatibility |
| [Voice media](docs/MEDIA.md) | PCM format, buffering, weak networks, echo and one-way audio diagnosis |
| [Encrypted recordings](docs/RECORDINGS.md) | Mixing, storage, chime, chunked retrieval and playback |

## Limits

The design supports one gateway, one paired client and one call at a time. It supplies no carrier number or hosted relay. Do not rely on it for emergency calls. Carrier and data charges may apply. Audio routing, permissions and signing capabilities vary. Switching networks mid-call can interrupt a call. Uninstalling the gateway or losing its device keys can make recordings unrecoverable.

The goal is behavioral fidelity. Use your own identifiers, signing identities, certificates and hardware adapters. Test interoperability between your rebuilt endpoints. No open-source license for the original implementation is included.
