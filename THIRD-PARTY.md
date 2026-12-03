# Third-party components

This repository vendors prebuilt binaries so the Android app can run the
WhatsApp engine on the phone. They are not covered by this project's MIT
licence.

| Path | What it is | Notes |
|---|---|---|
| `android/app/libs/wabridge.aar` | Prebuilt Android library that wraps the WhatsApp engine | ~26 MB. Upstream project and licence terms have not been documented here yet. |
| `android/app/libs/wabridge-classes.jar` | Java classes that accompany the AAR | Same as above. |
| `android/app/src/main/jniLibs/*/libgojni.so` | Native bridge libraries for four ABIs | ~17 MB each. Same as above. |

## Why this file exists

A repository that grants MIT over the whole tree while shipping opaque binaries
is making a claim it cannot support. This file narrows the claim to the code
that was actually written here.

**Scope of the MIT licence in `LICENSE`:** it covers the source written for this
project — everything under `src/`, `public/`, `server/`, `scripts/`, and the
Java/Kotlin sources under `android/app/src/main/java/`. It does **not** cover the
prebuilt third-party binaries listed in the table above.

## Before redistributing

If you intend to publish or redistribute an APK built from this repository,
confirm the upstream terms for the files above first. The README's
[Risks](README.md#️-risks) section covers the separate problem that connecting
through an unofficial client can get a WhatsApp number restricted.
