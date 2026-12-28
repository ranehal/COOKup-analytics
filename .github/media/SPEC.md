# COOKup Tracker: launch film spec

**Goal.** Make home kitchens feel close, then show that their prices are tracked too.

**Idea.** An enamel tiffin carrier opens tier by tier. Each tier is one real dish whose price changed.

## Output

1920 × 1080, 30 fps, 21 s (630 frames), H.264 with AAC sound, no voiceover. Built as HTML with a paused GSAP timeline and rendered frame by frame with HyperFrames.

## Time

Music at 86.65 BPM: one beat is 0.692 s, or 20.8 frames. Cuts and landings are placed against that beat.

## Look

- Enamel `#dfe8f5` and white, cobalt `#1b3fa0`, tomato `#d9331f`, navy text `#14224f`
- Bagel Fat One for titles, Figtree 800 for notes
- Everything is drawn in SVG and CSS; tiers are 760 px wide

## Motion

- Vertical only: tiers lift 0.7 s, `power3.inOut`
- Food rises out of its tier in 0.4 s with `back.out(1.4)`
- Prices pop one beat (0.69 s) after the dish name
- Titles stand still once they have landed; the end card holds

## Shots

| Time | Frames | What happens |
|---|---|---|
| 0 to 3 s | 0 to 89 | The closed carrier drops in. "6,924 home-cooked dishes." |
| 3 to 5.8 s | 90 to 173 | Kholachi pitha, Roshui Ghor: ৳199 to ৳299 |
| 5.8 to 7.9 s | 174 to 236 | Chicken biriyani for two, Homestead Delights: ৳499 to ৳599 |
| 7.9 to 10.9 s | 237 to 326 | ৬ রকমের ভর্তা, Helen's Kitchen: ৳580 to ৳1,280 |
| 10.9 to 14.1 s | 327 to 422 | "Only 30 prices moved." 692 plates, 3 turn red |
| 14.1 to 17.3 s | 423 to 518 | Real dashboard |
| 17.3 to 21 s | 519 to 629 | The lid closes; end card |

## Not allowed

No photos pretending to be the cooks' dishes, no cook's personal name. No dark void with a glow, no purple gradient, no invented numbers or reviews.

## Facts

- Every price, date and total comes from this repo's own recorded data. The dashboard on screen is the live page.
- A price counts as a low only if it has been at least 3% and ৳1 higher before.
- The food is drawn because COOKups' photo server did not answer on 28 December 2026. Prices were recorded from 22 August to 23 November 2026.

## Sound

Music: Mixkit, free licence. Effects: Pixabay licence. The sounds sit on visible actions.
