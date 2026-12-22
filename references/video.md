# Reconstruct operations from demonstrations

Check how the instrument is used even when geometry is complete. Start with authorized local footage and records, then consult public sources. Respect requests limited to drawing searches, conversion, offline processing, or geometry alone.

## Find and identify recordings

- Search alongside the product lookup. Combine the exact part number and control name or action with terms such as "tutorial", "training", "walkthrough", "setup", "demonstration", or "operation". Try local-language equivalents. Open candidates on manufacturer support pages and video channels, distributor training sites, public lab courses, YouTube, or Bilibili. If needed, search for the complete workstation. Use only public product information and exclude unrelated products with similar names.
- Match model, generation, options, and firmware. Compare the panel, display, ports, and motion. Prefer the actual unit, then a manufacturer demonstration of the same model, an independent recording of that model, and finally a related series. Label turntable footage, animation, narration, and recorded operation separately. Exterior views can locate interfaces but cannot establish operating steps.
- Track whether you found a page, read captions, inspected frames, or obtained measurements. Open links in supported players or browsers. Review authorized local media segment by segment with a player or video analysis tool. Honor access restrictions. Use accessible alternatives if blocked. Never pass a URL as a local file, upload private footage without permission, or bundle third-party footage without authorization. When playback is unavailable, record the search scope, manual references, and unverified steps. Continue with supported modeling work.

## Extract timestamped frames locally

Prefer an available video analysis tool or player. For streaming-only access, review timecodes in the player. For local footage authorized for offline processing, set `CLIP` to the file path and use [sample_video.py](../scripts/sample_video.py). It reads local video with Python 3 and FFmpeg 5.1+ and keeps private frames on the machine.

```bash
python3 "$S/scripts/sample_video.py" "$CLIP" --out "$WORK/overview" --count 10
# Replace these times with the short interval identified in the overview.
python3 "$S/scripts/sample_video.py" "$CLIP" --start 00:12.200 --end 00:12.800 --every-frame --out "$WORK/contact"
```

- Review the original-resolution PNGs. Fill in `review.md` using actual times from `frames.json`. Multiply presentation timestamps by the time base to recover seconds relative to the media origin. Compare with a player if the source has a nonzero start, slow motion, or edits. Sample times can differ from requested times. Never substitute frame index divided by nominal frame rate for timestamps.
- Use `--every-frame` for short intervals. The start is inclusive and the end exclusive. Split longer intervals into runs of at most 120 frames. The script skips audio. Sparse frames cannot establish unseen actions, menu paths, or response times. Keep private originals, derived frames, and review notes local. Cite only authorized evidence in deliverables.

## Inspect each transition

1. Record the page, publisher, title, duration, model, and differences. For long videos, start with chapters or 8–12 sparse samples. Then inspect frames before, during, and after each action. Review brief contacts frame by frame and read small text in sharp frames. Cite speech and captions separately from visual observations.
2. Log the initial state, operator action, target, visible feedback, state change, and wait or exit condition. Keep actual timecodes and flag cuts, time compression, occlusion, and ambiguous transitions. Avoid estimating latency across edits or absolute travel from one uncalibrated view.
3. For mechanisms, check approach direction, contact surfaces, grasp, release, and homing. For panels, trace channel selection, navigation, parameter editing, confirmation or cancellation, readings, and trends. Software-only footage supports software operations alone. Cross-check modes, units, permissions, and configuration against manuals. Check sampling times and results against logs. Never use an unverified demo to control hardware.
4. Map each action to a clip in a private evidence table. Use actual times and control names. Label numerical responses as illustrative when measurements are unavailable.

| Source and interval | Initial state | Input or action | Resulting state | Manual or log check | Model part or UI | Evidence and uncertainty |
| --- | --- | --- | --- | --- | --- | --- |

## Deliver and verify

Implement supported actions in an interactive model, replayable events, or timestamped instructions. Map source time to demo time. For panel demonstrations, keep the screen, external controls, plots, and exports on the same state. For mechanisms, [check world poses](motion.md). Complete a typical path and test undo or reset. Distinguish observations, manual descriptions, interpolation, and hardware data. Deliver verifiable links, key timecodes, and uncovered steps.
