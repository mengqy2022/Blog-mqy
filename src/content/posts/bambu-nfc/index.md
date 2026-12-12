---
title: "Bambu NFC: Rewriting Bambu Lab Filament RFID Tags with a Phone"
published: 2026-12-12
updated: 2026-12-12
description: "Bambu NFC is a HarmonyOS app that turns a Bambu Lab filament RFID tag into a rewritable NDEF tag using only the phone's built-in NFC."
image: ""
tags: ["HarmonyOS", "ArkTS", "NFC", "RFID", "Bambu Lab"]
category: "Tools"
draft: false
lang: en
---

Every Bambu Lab filament spool carries an RFID tag that the printer reads to identify the material. That tag is a MIFARE Classic 1K card, and the same card can hold standard NDEF data instead. **Bambu NFC** is a HarmonyOS application that rewrites the tag with a URL, a text note, or a Wi-Fi configuration, so a phone tap opens a link instead of identifying filament. It uses the phone's built-in NFC reader only: no PN532, no Proxmark3, no external hardware.

> [!WARNING]
> Writing to a spool tag overwrites the original Bambu data, so the printer will no longer recognize that spool as filament. The change cannot be undone by the printer. Use it on tags you own, and create a backup first.

## What the app does

| Feature | Purpose |
| --- | --- |
| NFC self-check | Confirms that the device exposes NFC, the Tag API, and MIFARE Classic before anything else runs. |
| Tag diagnosis | Reads the UID, sector count, access bits, lock state, and any existing NDEF content. |
| Full dump | Reads all 16 sectors so the raw layout is visible before a write. |
| Unlock | Authenticates every sector with derived keys, which is the precondition for writing. |
| Write NDEF | Stores one or more records: URI, plain text, or Wi-Fi configuration. |
| Write pre-check | Produces a dry run with a block-level diff and a plan fingerprint; a write is refused if the tag no longer matches the plan. |
| Backup and restore | Saves a full image together with the key labels, so the original content can be written back. |
| Erase | Clears the NDEF area back to a factory-like state. |

## How the tag is unlocked

The tag is a MIFARE Classic 1K card with 1024 bytes and 16 sectors. Its keys are derived from the UID rather than stored in the app:

- **Key derivation**: `HKDF-SHA256(ikm = UID, salt = 9A75…BC96, info = "RFID-A\0" / "RFID-B\0")` produces 16 KeyA and KeyB pairs.
- **Trailer access bits**: most sectors use `87878769`, a configuration in which only KeyB can rewrite the trailer block. Unlocking writes `KeyA + FF078069 + KeyB`.
- **NDEF layout**: a MAD application directory with AID `0x03E1` points at the NDEF area, stored as a TLV structure `0x03 + length + records + 0xFE`.
- **Capacity**: 45 data blocks of 16 bytes, which is **720 bytes** of payload.
- **Block 0** holds the UID and is never written.

The implementation is aligned byte for byte with the Python reference in [Disaldr/bambu-nfc](https://github.com/Disaldr/bambu-nfc), and `tools/verify-algorithm.mjs` compares the ArkTS sources against golden vectors and against Node's own crypto implementation.

The application relies on the official `@kit.ConnectivityKit` API: `tag.getMifareClassic(info)`, `connect()`, `authenticateSector()`, `readSingleBlock()`, `writeSingleBlock()`, and `tag.on('readerMode', ...)` with `SKIP_NDEF`. Without `SKIP_NDEF`, the tag is presented as NDEF_FORMATABLE and no MIFARE handle is available. The only permission required is `ohos.permission.NFC_TAG`.

## Verified on a real device

| Item | Result |
| --- | --- |
| Device | HUAWEI Pura 70 (ADY-AL10), HarmonyOS 7.0.0.111, API 26 |
| Tag | MIFARE Classic 1K, 1024 bytes, 16 sectors |
| Reader mode | Registered with `discTech=[NFC_A, SKIP_NDEF]` |
| Key derivation | All 16 of 16 sectors authenticated with the derived KeyA |
| Access bits | 15 sectors at `87878769`; one sector at `FF078069` (factory transport configuration) |
| Offline algorithm check | 126 of 126 golden vectors pass |

Reading, diagnosis, unlocking, and backup were confirmed on the device above. The write and restore paths are implemented and covered by the offline verification harness; treat the first real write as a test on a tag you are willing to repurpose.

## Write pre-check and backup

A write is never executed blindly. Pressing a write button builds a plan first: the plan lists every block that would change, summarizes the affected sectors, raises warnings, and carries a fingerprint of the tag state and target content. The write itself is refused when no plan exists, when the action does not match the plan, or when the fingerprint no longer matches the tag in front of the phone. Re-scanning the tag clears the pending plan.

Block 0 is excluded from the plan and from every write. Backup stores a full image plus the key labels, and restore rebuilds each trailer block from those labels instead of assuming a fixed layout.

## Multi-record NDEF

The editor takes one record per line:

```text
https://example.com/
T:A short note
W:MyNetwork|my-password
```

A bare `https://` or `http://` line, or a line prefixed with `U:`, becomes a URI record. `T:` becomes a text record and `W:SSID|password` becomes a Wi-Fi record. The first record carries the MB flag and the last record carries the ME flag, as the NDEF specification requires. The editor reports the encoded size against the 720-byte capacity and refuses content that does not fit.

## Limits worth knowing

- **Multiple URI records behave inconsistently on the reading side.** Most phones open the first record, and some show a chooser. A tag cannot force the other phone to pick, so a single URL pointing at an intermediate page is the reliable pattern.
- **WeChat personal QR links only resolve inside WeChat.** A `u.wechat.com` link opened in a normal browser is redirected to the WeChat download page. Visitors need to scan the code with WeChat or long-press the image to recognize it.
- **MIFARE Classic is not exposed on every phone.** The self-check reports the missing capability before any tag operation is attempted.
- **A debug build cannot start with developer mode off.** HarmonyOS blocks debug applications in that state, so build with `tools/build-release.sh` to produce an `app.debug = false` package.

## Repository

The project is MIT licensed and available at [mengqy2022/bambu-nfc](https://github.com/mengqy2022/bambu-nfc). The repository contains the ArkTS sources, the offline verification harness with its golden vectors, the build and device scripts, and a README covering the protocol details, build steps, and limitations.

Signing material is deliberately excluded: `.sign/sign-config.json5` holds key passwords and local paths, so it stays out of version control. Set `DEVECO_HOME` before running the helper scripts.

::github{repo="mengqy2022/bambu-nfc"}
