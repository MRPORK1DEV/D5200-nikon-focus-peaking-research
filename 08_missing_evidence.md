# Missing evidence and open work

- No physical-camera result exists for 0.13.9 or for its N/P/S control sequence.
- There is no synchronized video of the first-freeze → LV-off → LV-on recovery, and no physical LV-switch timestamps.
- There is no RAM snapshot at freeze time, no task/lock/caller layout, and no bus or timing measurement of the frozen state.
- Buffer ownership, DMA overwrite/display timing, and multi-buffer rotation within one LV session are not located.
- Exclusive use of 0x1014xxxx and D-cache/I-cache coherence are unproven. Successful data read-back is not evidence of instruction fetch or LCD consumption.
- The real OSD target address, stride, palette, clear/refresh/commit ownership and safe ABI are incomplete. The background-task creation ABI and a reliable in-camera monotonic clock are also unresolved.
- Slice scanning and cached-coordinate replay are host prototypes or candidate designs; they are not integrated, validated body-LCD functions. Body-zoom adaptation is not complete.
- Surface-LCD video output in the OSD path has not been demonstrated; drawing a rectangle in an original call context has not been shown to be legal.
- No full firmware, private signing keys, SDK/JDK, build caches, private conversation records or unsanitized logs are included here.
