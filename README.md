# PixLite Mk3 for BrightSign

We’re building a way for AV integrators and exhibit designers to cue pixel lighting from a BrightSign presentation. Imagine a gallery where the lights turn amber as the sun sets on screen, then fade to blue as the first stars appear.

<picture>
  <source media="(prefers-reduced-motion: reduce)" srcset="artwork/sunset.png">
  <img src="artwork/gallery.gif" width="100%" alt="Illustrated gallery with light travelling along the LED strips as the film moves from teal daylight to an amber sunset and blue night.">
</picture>

*Illustrated loop, shown at an accelerated pace. [View the three stills](#one-film-three-lighting-cues).*

**Project preview.** The illustrated walkthrough below is available now. The plugin is still in development.

## What we’ve tested

We tried a shop’s daily schedule in BrightSign Author. We replaced the videos and assigned a lighting playlist for opening, a scene for daytime and a custom colour for the evening. When we reopened the three presentations and their schedule, the lighting choices were still in place. We didn’t have to rebuild any events.

In a separate prototype, we could choose a scene or playlist from a dropdown. Our next step is to check on a BrightSign player that the right lights come on, stay in time when the video loops and recover after a power cut.

## Where would you use it?

- **Retail digital signage.** As a new product appears on screen, light up the shelf where shoppers can find it.
- **Museums and interactive exhibits.** When a visitor selects a route on a touchscreen, trace that journey in light across a physical map.
- **Visitor attractions and immersive spaces.** Start a lighting sequence as a pre-show film begins, then return to the welcome scene for the next group.

## How it would work

1. **Create the lighting effects.** Use [SHOWTime Studio](https://www.advateklighting.com/tools/showtime-studio) in your browser to design and preview effects such as a travelling pulse or a looping shimmer. Export each effect as a SHOWTime scene (`.scn`) and save it to the PixLite Mk3’s microSD card.
2. **Choose the cue.** In BrightSign Author, you’d link a moment in the video or a visitor’s selection to a scene.
3. **Play the scene.** The player would send a cue over the local network. The PixLite would play the saved scene, so you could change the lighting without editing the film.

## One film, three lighting cues

| 00:00 · Daylight | 00:12 · Sunset | 00:24 · Night |
| --- | --- | --- |
| ![Cool teal lights frame the lake](artwork/day.png) | ![Warm light fills the room](artwork/sunset.png) | ![Deep blue lights echo the night sky](artwork/night.png) |
| Start with a cool teal glow as the lake comes into view. | Play an amber fade once as the sun dips behind the hills. | Loop a blue shimmer until the film restarts. |

**[Download the illustrated walkthrough](https://github.com/advatekcommunitylabs/PixLite-Mk3-for-BrightSign/archive/refs/heads/main.zip)**, extract the ZIP and open **gallery.html** in a browser. Select **Play loop** to see the lights move, or choose a cue to study a still. The walkthrough runs offline and uses illustrations. It sends no commands to equipment.

## What about monitoring?

If one section of an exhibit goes dark, an installer needs to know which output to check. We’re exploring whether [BrightSign remote diagnostics](https://docs.brightsign.biz/manage/dws-remote-access) could help show current, supply voltage and fuse warnings from a [PixLite A4-S Mk3](https://www.advateklighting.com/products/a4-s-mk3). Remote monitoring is unconfirmed. Don’t rely on it for fault alerts.

## Planning an installation?

You can already [prepare SHOWTime scenes](https://www.advateklighting.com/software/showtime) and learn how BrightSign Author uses [video time code events](https://docs.brightsign.biz/author/video-and-audio-time-code-event) and [script plugins](https://docs.brightsign.biz/author/add-plugins-to-presentations). The times above are creative examples. We haven’t measured the delay between a video cue and the lights changing.

This is an independent [Advatek Community Labs](https://github.com/advatekcommunitylabs) project. [Share a use case](https://github.com/advatekcommunitylabs/PixLite-Mk3-for-BrightSign/issues/new) and tell us which moment in your show should trigger the lights. Please leave out private installation details.
