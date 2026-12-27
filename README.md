<p><a href="https://akitalabsinc.github.io/neuroflex-core/"><img src="assets/neuroflex-logo.svg" width="352" alt="NeuroFlex Core logo with a directional N"></a></p>

# NeuroFlex Core — Football Reaction Training

**The solution for football reaction training.**

NeuroFlex Core gives football coaches and players one system for **reactive agility, change-of-direction, and go/no-go drills**. Players read randomized LED cues and decide whether to cut, drive, or hold. Coaches run the set from a phone over local Wi-Fi and review the rep outcomes and reaction times.

[See the trainer](https://akitalabsinc.github.io/neuroflex-core/) · [Explore team setups](https://akitalabsinc.github.io/neuroflex-core/football-training-programs/) · [Ask about a demo](https://akitalabsinc.github.io/neuroflex-core/#contact)

![NeuroFlex Core football reaction trainer on a tripod with a green forward cue](assets/neuroflex-social.jpg)

## Coach console screenshots

Sample session data in the NeuroFlex Core coach console.

| Live coaching | Drill programming | Session review |
| :---: | :---: | :---: |
| <img src="assets/sideline-coach-console.webp" width="218" alt="Live coaching screen showing the athlete’s forward cue, round, reaction metrics, and Mark RT and Stop controls"> | <img src="assets/coach-program.webp" width="218" alt="Program screen for session duration, cue count, rounds, rest, and randomized timing"> | <img src="assets/coach-session-log.webp" width="218" alt="Session log showing cue results, reaction times, and CSV and JSON export controls"> |

[See the simulated athlete display](assets/athlete-display-states.png) for pairing, countdown, live cues, and the results screen.

## Built for football programs and players

| Program | Where it fits |
| --- | --- |
| **NCAA and NFL** | Receiver breaks, defensive back drive-or-hold reads, and offensive and defensive line first-step work. [American football drills](https://akitalabsinc.github.io/neuroflex-core/football-reaction-drills/) |
| **CFL, U SPORTS, and Canadian football** | Slotback release-or-check reads, defensive halfback fits, and short hurry-up sets. [Canadian football drills](https://akitalabsinc.github.io/neuroflex-core/canadian-football-reaction-drills/) |
| **Minor leagues and player development** | Run a repeatable cue station for spring, indoor, semi-pro, junior, club, and private training programs. [Team setups](https://akitalabsinc.github.io/neuroflex-core/football-training-programs/) |

**Coaches** set the cue rule, interval, rounds, and rest from the sideline console. **Players** can work through a position-specific set with a coach or training partner and review which cues produced a correct response or a false start.

## What the system delivers

- **15 training modes** including Choice RT, Go / No-Go, Stroop, Opposite, and Peripheral.
- **128 × 64 RGB LED display** for direction arrows, red no-go cues, colored words, and numbers.
- **Browser-based sideline console** over the trainer’s own Wi-Fi or a facility network.
- **Reaction and decision data** with a cue log, hits, misses, false starts, and CSV and JSON export. Capture times with coach-timed Mark RT or a compatible optional trigger.

## Logo and product reference

The NeuroFlex N ends in an upward arrow, the directional cue an athlete reads from the trainer’s LED panel.

[Logo SVG](assets/neuroflex-logo.svg) · [Logo PNG](assets/neuroflex-logo.png) · [Square mark](assets/neuroflex-mark.svg) · [Plain-text product reference](https://akitalabsinc.github.io/neuroflex-core/llms.txt) · [Sitemap](https://akitalabsinc.github.io/neuroflex-core/sitemap.xml)

## Site maintenance

GitHub Pages publishes the site from the root of the main branch. Preview locally with `python -m http.server 8000`. Give new pages unique metadata, link them from the existing site, and add their public URLs to `sitemap.xml`.

## Image credits

<details>
<summary>Artwork, original prompts, and font license</summary>

The built-in image generator created the product visualization and training photograph. The coach console image is a screenshot of the NeuroFlex interface with sample session data.

- [Product visualization](assets/neuroflex-led-trainer.webp). The mobile, smaller desktop, and social images use the same visualization.
- [Football training photograph](assets/football-reactive-agility.webp).
- [Coach console screenshot](assets/sideline-coach-console.webp).

### Product visualization prompt

> Wide editorial product visualization for NeuroFlex Core, a compact 320 × 160 mm football reaction trainer. Show a slim black rounded-rectangle 2:1 LED matrix with a narrow matte black bezel, mounted on a simple compact black tripod on dark green football practice turf at evening. The display has exactly one large crisp green forward arrow made of visible LED dots. Shoot almost front-on with a slight view of the housing’s depth. Real turf texture, a soft floodlight in the far background, rich charcoal and deep green tones, product photography lighting. Place the entire trainer near the right third and keep the left half dark and quiet for web copy. Keep the device large within its part of the frame. No people, other electronics, words, logos, or watermarks. Landscape 3:2 composition.

### Product cue edit prompt

> Keep this wide product visualization, including the composition, black 2:1 trainer housing on the right, camera, turf, lighting, tripod, and empty left half. Change only the LED cue. Replace the right-pointing green arrow with one centered bright green arrow pointing straight UP toward the top edge of the image. Use a compact, solid triangular head and a short thick shaft, made entirely of green LEDs, with unlit dots around it. Preserve the dark original screen and all surrounding details. No lettering.

### Training photograph prompt

> Natural sports editorial photograph of adult gridiron football athletes doing an off-season change-of-direction drill on an outdoor turf practice field. One athlete in focus plants and cuts near two low orange cones, with a teammate further back watching. Low sideline camera, genuine turf texture, clean late-afternoon light, realistic body mechanics and a quiet local training facility. Neutral dark practice clothes, black and muted olive palette with warm natural highlights. No helmets, jerseys, visible brands, devices, words, watermarks, or graphics. Wide 3:2 landscape crop.

Barlow Condensed is self-hosted under the [SIL Open Font License](assets/barlow-condensed-OFL.txt).

</details>
