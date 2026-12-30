# Capsule Desktop roadmap

Windows x64 is the active target. macOS remains a future port outside the Windows release criteria.

## What the prototype showed

A Windows release build used the same Rust scanner with GPUI 0.2.2 and Iced 0.14. In two paired runs over 100,000 synthetic 4 KiB text files in 1,000 directories, GPUI reached the ready signal in 971 ms and Iced in 1,106 ms. Median private working set after scanning was 31.7 MiB and 68.5 MiB respectively. These observations describe one machine. Framework callbacks do not measure display latency consistently.

GPUI is the lead client. Keep Iced as a comparison screen while validating editing and streaming updates. Full scans took 48.70 s with GPUI, 47.89 s with Iced and 48.63 s without a UI (median of three scanner runs). Profile the scanner first.

## Next steps

1. Measure directory traversal, metadata, open, sampling, classification and event delivery separately. Compare time to browse with time to finish classification. Preserve link checks, cancellation and bounded queues.
2. Check Unicode input, scaling, long files, diffs and streamed output on Windows. Select one client for further development.
3. Persist an incremental index and manual decisions. Preview a capsule offline before adding execution and patch review.

The prototype measurements precede publication of the implementation. No installer is available yet.
