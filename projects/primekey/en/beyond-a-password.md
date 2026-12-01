# Beyond a Password

**PrimeKey — Experimental Hardware Authenticator · Mxxieri**

[PrimeKey](../README.md) · [Leer en español](../es/mas-alla-de-una-contrasena.md) · [Architecture](../architecture.md) · [Evidence](../evidence/README.md)

## A key before it became a key

I needed an authentication key. With the components I had available, I decided to explore an alternative of my own. Before an application could recognize the device, there was another question: could a board demonstrate that it retained an identity without handing over the secret behind it?

I call that journey PrimeKey. I began by developing an ESP32 identity and authentication laboratory. This reconstruction preserves its stages: a valid signature is not yet a lasting identity, and a detected key is not yet an account protected by it.

My interest goes beyond replacing a password. I want to understand what each component claims and what must be observed before believing it. Source, failed attempts, and historical checks belong to the same story.

## 1. Producing a signature was not enough

The earliest preserved sketch generates an ECDSA P-256 key at startup. It publishes the public part, accepts a 32-byte hexadecimal challenge, and returns a signature. The private key is generated anew on each boot: useful for studying a cryptographic session, but insufficient by itself to retain an identity across restarts.

There was also a language problem. A client sending HELLO was not speaking the protocol of a sketch expecting an unprefixed hexadecimal challenge. An unexpected response in that combination did not establish that the curve or signature was wrong. The solution was to distinguish the legacy client from the persistent-identity client and keep the legacy session connected while checking its signature.

No exact execution date is assigned to that first sketch from its directory name. Source supports reconstructing the technical order; later validation records are dated **28 November 2026**.

## 2. Learning to remain

The next version retains an identity in NVS, the ESP32’s persistent storage. The computer stores a trusted public key and sends fresh challenges. The client distinguishes a boot-time public-key announcement from a signature response and avoids silently replacing an enrolled identity.

Historical validation describes a correct signature, rejection of an altered challenge, and authentication after the board restarted. That is documented evidence of the UART identity protocol. It must not retrospectively become a WebAuthn test: at that stage, CTAP GetInfo still returned a command error.

Persistence changed the question. “Can you sign?” became “Are you the identity I enrolled earlier?”.

## 3. From one identity to credentials per site

The CTAP core expands the model: GetInfo advertises capabilities, MakeCredential creates a credential, and GetAssertion responds using an existing one. Source separates keys per credential and binds them to the relying party, the site associated with an operation. The subset uses ES256, COSE data, and packed self-attestation.

Architecture separates the core from its instruments. Linux uses OpenSSL and a test file; ESP32 uses mbedTLS, NVS, and the BOOT button. That separation made shared-logic testing possible without confusing automatically granted simulator presence with a real physical button press.

The history records **30 passing tests** at an earlier stage and **41** after adding the bridge. It also describes **16 core tests** run under sanitizers. These are related suites and stages: they are not added together to advertise 87 separate tests. None was run for this review.

## 4. Failures also define the story

Full-backup attempts did not finish successfully. The documentation preserves a partial block and a transfer failure; these cannot be called a complete restorable backup, nor do they establish a cryptographic cause or a demonstrated flash defect.

Later, an upload using a stub was interrupted. A subsequent ROM-loader log does end with hash verification. That upload wrote the application partition; documentation says it did not write NVS. The [selected excerpt](../evidence/flash-verification.txt) retains only the final lines, without device addresses or connection identifiers.

The documented initial build and subsequent upload show different sizes. They remain separate milestones, without claiming they were one identical binary. A verified upload hash establishes that write, not the success of later authentication.

## 5. Becoming visible to Linux

The board uses a CP2102 USB–UART link. Instead of describing that serial connection as native USB FIDO, the project added a Linux bridge. UHID lets the host create a virtual HID device; the bridge handles CTAPHID channels and framing and transports CTAP messages to the ESP32 over UART. Signing operations remain on the board according to reviewed source.

The latest documented state describes Linux and python-fido2 detection, INIT, fragmented PING, and GetInfo. A distinction matters here: **the bridge handles INIT and PING; GetInfo queries the firmware**. Seeing those results does not establish that every exchange followed the same path.

Bridge startup checks GetInfo before presenting the virtual key. Scripts also provide a user service and launcher. Documentation says they were installed; this delivery does not inspect or change their active state.

## 6. Detecting, registering, and authenticating

I now see applications detecting the key. Reviewed records additionally support detection through Linux/python-fido2. This is a concrete step: the system became more than a serial conversation requiring a special client.

The next claim requires different evidence. Complete registration and authentication appear in core tests using a library server and simulator. For CTAP hardware, records document GetInfo, waiting for presence, and cancellation without creating a credential. No reviewed record closes the full browser → bridge → ESP32 → registration → subsequent-authentication cycle.

The implementation requests a fresh release, press, and release of BOOT. Design and simulator tests cover that logic, but historical hardware validation does not yet establish the complete accepted-gesture path. Physical presence, user identity, and server success remain separate questions.

## 7. What PrimeKey is in this documentation today

It is an experimental authenticator with eight slots for non-discoverable credentials. It does not implement PIN, user verification, credential management/deletion, or every CTAP operation. Attestation is self-generated, without a recognized manufacturer chain. Documentation describes flash and NVS without configured encryption or secure boot; physical protection of the keys has not been established.

The project is therefore not presented as a FIDO2-certified key. [FIDO Alliance certification](https://fidoalliance.org/fido-user-authentication-certification-programs/) is separate from implementation and local testing. Detection of a HID descriptor does not confer certification.

Questions remain for a future stage: completing a hardware ceremony, checking persistence of new credentials after restart, and evaluating compatibility and storage protection. These are documented technical gaps, not performed tests or authorization to execute them during this delivery.

I did not end up with a certified key, but I did gain something I had not had before: a more precise understanding of the layers between a cryptographic signature and complete authentication. Building PrimeKey allowed me to turn a need into concrete learning. As with Maxieri Rifas and PrimeHook, what matters is not only what a system claims, but what I can verify.

The board learned to respond through more layers; my documentation must preserve exactly how far each response reached.

**More curiosity than resources. More questions than certainties.**

[Back to PrimeKey](../README.md) · [Read the evidence matrix](../evidence/README.md)
