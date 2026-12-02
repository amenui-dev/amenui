# amenui performance plan (rebuilt 2026-12-02 from session notes)

> The original perf-plan.md lived only in a reclaimed container. This copy is rebuilt from the
> session summary, so the numbers are as precise as that summary was. Re-measure in Step 0.

## Baseline
- Source: M1 measurements from 11-21 (framework a3cc500, website 278b2b0).
- Current HEAD: amenui a8d4b4b, website 5293059.
- Typical interactive frame: 4–10 ms (it was 67 ms on 11-19).
- Physics floor: ~0.45 ms/frame.

## The three main bottlenecks
1. **hold_pass redraws the whole screen every frame**, at 2.5–3.3 ms.
2. **stage1 overdraw:** it paints the same region 6 times, 17.9 Mpx in total when only 3.0 Mpx is unique.
3. **Up-front GPU allocation:** 12 textures (~260 MB) are created at start, about 6× what's needed.
   (This figure comes from reading the code and hasn't been measured.)
- Not yet measured: the internal carry/copy work (about 6 full-screen blits on each scroll).

## The 100x goal
- 100x is reachable against the 67 ms from 11-19 but not against today's 4–10 ms. The 0.45 ms floor rules it out.
- GPU memory: about 100 MB saved (3–6×). 100× isn't possible.

## Roadmap
- **Step 0 (0.5 days):** bring in the GPU-timing commit and re-measure on HEAD. Measure memory for real.
  Check whether scrolling still triggers a full layout rebuild.
- **Step 1:** hold_pass redraws only the regions that changed.
- **Step 2:** merge the two passes and stop the stage1 overdraw.
- **Step 3:** create textures when needed (1.5 weeks), memoize dependencies (2 weeks) and add a
  scrolling tile cache (2–3 weeks). The user still has to approve how the tile cache's scroll
  smear looks.
- Total: about 5–6 weeks.

## Targets
- Hover and scroll: from 4–10 ms down to 2–3 ms typical.
- Full-screen transitions: about 4 ms, within a 100 fps budget.

## Still to do
- Make 3–4 small prototypes in different materials for the user to review.
