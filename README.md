# Nikon D5200 Body-LCD Focus Peaking Research

**An unfinished, RAM-only experiment toward a focus-peaking overlay for manual lenses on the Nikon D5200 body LCD.**

[简体中文](README.zh-CN.md) · [Open questions](01_overview/OPEN_QUESTIONS.md) · [Safety](SAFETY.md) · [Redaction notes](REDACTION_NOTES.md)

> **Current status — read this first**
>
> - The last version tested on a physical D5200 is **0.13.7**. Its three controlled arms each reached 180/180 counted operations, but the first body Live View (LV) open in each arm froze the display. Turning LV off and on restored it. No root cause has been established.
> - **0.13.9** adds a vtable-prefix check, a conservative original-object state gate, and N/P/S controls. It has **not** been tested on a camera. Its 234 host-side checks and A32 software model do **not** establish camera stability.
> - Nothing here is a finished focus-peaking implementation, and no frame rate, duty cycle, timing figure or "freeze fixed" claim is confirmed.

## What this is

The goal is a *camera-side* overlay: use a phone or computer only to prepare the camera, then disconnect USB. The camera should scan its own Live View buffer and mark focus edges on its body LCD while the camera remains untethered. Writes are restricted to a whitelisted RAM region; this project does not write Flash.

The Android research app is called **GT8 Monitor** (package `com.gt8.monitor`). It is the setup, injection, control and logging surface; phone-side GPU peaking is a separate subject and is not part of this repository. Version and package names are retained because the source, APK and verification records are tied to them.

The work has reached the point where the remaining questions are specific: display-buffer ownership, Live View state handoff, instruction-cache visibility, and the original OSD path. The repository is public so those questions can reach people who have seen the D5200 or EXPEED 3 display pipeline before. Negative results and corrections are part of the record.

## What has been observed

- A Live View image descriptor has been exercised at **640×426 with stride 1280**. Writes into the U/V bytes produced visible marks on the **body LCD**; the buffer base address changes between sessions. The geometry is descriptor- and session-dependent, not a fixed absolute address.
- Earlier work (0.13.6) yielded two still photos of the camera LCD with red marks. They are evidence that the method can reach the LCD; they are not timing, frame-rate or complete-contour evidence.
- The 0.13.7 hardware test split the work into three matched arms so that scanning and fixed chroma writes were not inseparable:
  - **A** — scan 16 rows (1,232 Y-sample pairs) and write no image bytes.
  - **B** — no scan; write 16 fixed 8×3 chroma blocks, with mandatory read-back.
  - **C** — A's scan plus B's fixed writes.
- In all three arms the first body LV open froze; toggling LV off and on recovered it. There was no re-injection and no reboot. Logs show 180 started / 180 completed per arm, but freeze-time RAM, physical LV-switch timestamps and bus measurements do not exist. The shared hook and the surrounding Live View transition remain candidates; the test does not isolate DMA, cache, scheduling or a particular instruction.
- Static analysis has followed the cloned object's vtable slot 28 (`0x502280D9`), the original state getter and its four-byte state array, a 10-byte rectangle record consumed by a per-row byte-fill routine, and a PL330-compatible DMA command-stream launch path. These are static observations unless explicitly marked otherwise.

## Current research build: 0.13.9

0.13.9 is a diagnostic revision for the freeze question, not a completed peaking overlay.

- A32 payload: **1,016 bytes**, loaded at `0x10144000`, with **254 instructions**; the original vtable's eight negative-offset bytes are preserved before the cloned vtable.
- The original-object state gate reads a guard word (`0x10120540`, bit 0), a bounded index, and one byte from the original state array (`0x103AA0B0..0x103AA0B3`). If the object is not initialized, the index is out of range, or the state is not ready, image work is skipped and the original function is tail-called. It does not call the lazy getter.
- New control modes: **N** (native/original), **P** (pure tail jump; mode read, stack frame, original tail, no image access and no work counters), and **S** (counted STOP; no image access). N/P/S is the public test sequence; A/B/C are not to be run unless those controls are clean. Stop at the first anomaly; do not re-inject to obtain a second answer.
- Each trial is capped at 180 operations and each arm at 360 cumulative operations, with independent records. The global pixel read-back latch is retained and is not cleared by the app.
- The prefix, gate and telemetry are one revision. If behaviour changes later, the change cannot be attributed to just one of them.
- **Tests:** 7 host-test groups with 234 counted checks (including 65 control checks per the verification record), plus an A32 software model. The model validates integer arithmetic, control flow and bounded memory operations; it does not model real caches, DMA, an RTOS, interrupts or the LCD. The APK is signed with a locally generated test key. Build details are in [software validation](05_software_validation/VALIDATION_README.md).

See [0.13.9 revision notes](04_static/reports/REVISION_NOTES_0139.md) and the [0.13.9 bench SOP](01_overview/diagnostic_SOP_0139.md).

<img src="02_hardware/photos/lcd_marks_01.jpg" alt="Nikon D5200 body LCD showing diagnostic marks" width="560">

*One of the 0.13.6 LCD photos. Red marks are visible, as is the camera's own rectangular frame. A still image cannot show flicker, frame rate or duty cycle. The public copy has had all JPEG metadata removed.*

## Versions and evidence

| Version | What it is | Camera evidence |
|---|---|---|
| 0.13.6 | Earlier LCD photos | Two still photos; not bound to a run ID and not a 0.13.9 result |
| 0.13.7 / 53 | Source on the camera, 880-byte payload, test logs | Three arms; first-LV freeze observed; each arm reached 180/180 counted operations |
| 0.13.8 / 54 | Per-arm budget and control-software checks | No new camera validation; backend model and A32 tests only |
| 0.13.9 / 55 | Source, 1,016-byte payload, optional APK, 234 host checks | **Not tested on a camera** |

The full comparison is in [versions and evidence](01_overview/VERSIONS_AND_EVIDENCE.md). The 0.13.7 bench record and sanitized logs are in [hardware test](02_hardware/REPRO_AND_PROVENANCE.md).

## What is still missing

Buffer ownership and lifetime, the access window around `CDPCNLCDCtrl` slot 28, reliable instruction-cache maintenance, the actual OSD bitmap base/stride/refresh path, a task-creation ABI, and a trustworthy Live View frame/session identity are all unresolved. [08_missing_evidence.md](08_missing_evidence.md) lists these gaps in more detail. The withdrawn or unvalidated OSD and background-task directions are retained in [07_optional_architecture](07_optional_architecture) as hypotheses, not as capabilities.

## Repository map

| Path | Contents |
|---|---|
| [01_overview](01_overview) | Open questions, 0.13.9 bench SOP, version/evidence table |
| [02_hardware](02_hardware) | LCD photos and sanitized 0.13.7 report/session logs |
| [03_source/gt8_0137](03_source/gt8_0137) | 0.13.7 Android source, host tests and build entry |
| [03_source/gt8_0139](03_source/gt8_0139) | 0.13.9 Android source, host tests, generators and build entry |
| [04_static](04_static) | Bounded ROM slices, offline analysis scripts and reports |
| [05_software_validation](05_software_validation) | Host-test logs, verification records and the 0.13.8 budget check |
| [06_optional_apk](06_optional_apk) | Optional test-signed 0.13.9 diagnostic APK |
| [07_optional_architecture](07_optional_architecture) | Slice-scanning, cached-replay and body-zoom study notes |
| [08_missing_evidence.md](08_missing_evidence.md) | Explicit list of unresolved evidence |

The deep dives in [04_static/reports](04_static/reports) and [07_optional_architecture](07_optional_architecture) are primary lab notes and remain in Chinese. The English README and [open questions](01_overview/OPEN_QUESTIONS.md) are the collaboration entry points; the 0.13.9 revision notes and most source/build notes are in English.

## Running the checks

The host suite needs Python 3.10+, the `capstone` Python package (tested with 5.0.7), and JDK 21. It never opens a camera.

```bash
pip install "capstone>=5.0.7,<6"
python 03_source/gt8_0139/tests/run_host_tests.py --jdk <JDK-21-directory> --work .build/host-0139
```

The original 0.13.9 baseline recorded 234 counted host checks in seven groups. The command prints the PASS lines; it is a host-side constraint check, not a hardware acceptance test. For the earlier source snapshot:

```bash
python 03_source/gt8_0137/tests/run_host_tests.py --jdk <JDK-21-directory> --work .build/host-0137
```

The build script needs Android API 35 `android.jar`, Android Build Tools (`aapt2`, `zipalign`, `lib/d8.jar` and `lib/apksigner.jar`) and JDK 17/21. Change paths as needed:

```bash
python 03_source/gt8_0139/build.py \
  --tools <android-build-tools-dir> \
  --android-jar <android-api-35.jar> \
  --jdk <jdk-dir> \
  --output build/GT8-Monitor-0.13.9.apk
```

The repository contains no private signing key. A build without the original key generates or uses a local test key and will not be upgrade-compatible with the published test-signed APK. The build log note about `javac` and the Android jar ZipFS close is retained in [software validation](05_software_validation/VALIDATION_README.md).

## Reproducing the static analysis

The full Nikon firmware is **not** included. To run the offline scripts you must supply the exact D5200 V1.02 module `b970102.bin` (22,661,386 bytes, SHA-256 `de5fc2c02a0286d8c1565270617c2a698e8a6b6ca77586f5ea64c669908aab83`). The scripts verify that hash before reading. Bounded excerpts for orientation are in [firmware_slices](04_static/firmware_slices).

```bash
python 04_static/state_gate/reproduce_f1_f3.py --firmware /path/to/b970102.bin
python 04_static/osd_dma/reproduce.py --firmware /path/to/b970102.bin
python 04_static/gdi/gdi_trace.py --firmware /path/to/b970102.bin
```

Each script regenerates evidence in its own directory. None connects to a camera. Read [04_static/REPRODUCE.md](04_static/REPRODUCE.md) and the warnings about Thumb/ARM and bounded snippets first.

## How to help

If you know this camera, this generation of EXPEED display hardware, Nikon PTP state, or just want to reproduce the experiment, the detailed [open questions](01_overview/OPEN_QUESTIONS.md) are the best place to start. The short version:

1. What is the required handoff between ending a PTP remote session and the first body Live View open?
2. Where are the acquire/commit/release boundaries for the Live View display buffer, and how can a CPU writer know it has a valid window?
3. Is there a known D5200/EXPEED 3 cache-maintenance sequence for code written to RAM?
4. What are the actual object, base and stride passed through the original OSD rectangle path, and when is it legal to call?
5. Which RAM region (`0x1014xxxx`) is safe from Live View initialization, heap reuse and display setup?
6. Is there a reliable Live View session generation, frame-completion event or monotonic clock on this firmware?

A useful answer states the model and firmware, whether the evidence is static or measured on hardware, the exact symbol or address, and its limits. If one of the claims in this repository is wrong, a specific correction is more valuable than agreement. There is no need to install the APK to help.

## Safety and scope

This is not a Nikon-supported feature. The experiment writes executable code and data into a running camera's RAM through a reverse-engineered hook. It has frozen Live View on a physical D5200. Use a test camera you can afford to lose, read [SAFETY.md](SAFETY.md), and follow the [0.13.9 SOP](01_overview/diagnostic_SOP_0139.md). Do not port these addresses to another firmware or model. Only RAM is modified; Flash must not be written.

## Privacy and release hygiene

This public copy removes workstation paths, private review/workflow references, device labels, USB bus locations and the original archive's lineage manifest. Logs retain the protocol values, RAM addresses, ordering and timestamps needed for technical review. Both JPEGs were re-exported without any non-pixel metadata (including EXIF, XMP, MPF and the old embedded color profile); decoded RGB samples are unchanged, so colors may render slightly differently. The APK and Java application sources are preserved from the verified builds; only build/test entry points received portability fixes. Details are in [REDACTION_NOTES.md](REDACTION_NOTES.md).

No full Nikon firmware, private signing key, build cache or original phone logs are included. Third-party attribution is retained in the source folders.

## Licensing

No open-source license has been selected for this snapshot yet. See [LICENSE.md](LICENSE.md) for the current terms and the separate third-party and firmware notices. If you intend to reuse the material, read that file first.
