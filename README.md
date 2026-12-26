# PixLite Mk3 for BrightSign

We’re building a way for AV integrators and exhibit designers to cue pixel lighting from a BrightSign presentation. Imagine a gallery where the lights turn amber as the sun sets on screen, then fade to blue as the first stars appear.

![Illustration of a gallery where amber LED strips echo a sunset on screen](artwork/sunset.png)

**Project preview.** You can explore the idea below. There’s no plugin to install yet. We still need to test playback and timing on a BrightSign player.

## Where would you use it?

- **Retail digital signage.** As a new product appears on screen, light up the shelf where shoppers can find it.
- **Museums and interactive exhibits.** When a visitor selects a route on a touchscreen, trace that journey in light across a physical map.
- **Visitor attractions and immersive spaces.** Start a lighting sequence as a pre-show film begins, then return to the welcome scene for the next group.

## How it would work

You’d save each lighting scene on the PixLite Mk3 using [Advatek SHOWTime](https://www.advateklighting.com/software/showtime). In BrightSign Author, you’d pair a moment in the video or a visitor’s selection with a scene.

At that moment, the player would send a cue over the local network. The PixLite would play the scene from its microSD card. You could change the lighting without editing the film.

## One film, three lighting cues

| 00:00 · Daylight | 00:12 · Sunset | 00:24 · Night |
| --- | --- | --- |
| ![Cool teal lights frame the lake](artwork/day.png) | ![Warm light fills the room](artwork/sunset.png) | ![Deep blue lights echo the night sky](artwork/night.png) |
| Start with a cool teal glow as the lake comes into view. | Play an amber fade once as the sun dips behind the hills. | Loop a blue shimmer until the film restarts. |

**[Download the illustrated walkthrough](https://github.com/advatekcommunitylabs/PixLite-Mk3-for-BrightSign/archive/refs/heads/main.zip)**, extract the ZIP and open **gallery.html** in a browser. Choose a cue to see how the room changes. The walkthrough runs offline and uses illustrations. It sends no commands to equipment.

## What about monitoring?

If one section of an exhibit goes dark, an installer needs to know which output to check. We’re exploring whether [BrightSign remote diagnostics](https://docs.brightsign.biz/manage/dws-remote-access) could help show current, supply voltage and fuse warnings from a [PixLite A4-S Mk3](https://www.advateklighting.com/products/a4-s-mk3). Remote monitoring is unconfirmed. Don’t rely on it for fault alerts.

## Planning an installation?

You can already [prepare SHOWTime scenes](https://www.advateklighting.com/software/showtime) and learn how BrightSign Author uses [video time code events](https://docs.brightsign.biz/author/video-and-audio-time-code-event) and [script plugins](https://docs.brightsign.biz/author/add-plugins-to-presentations). The times above are creative examples. We haven’t measured the delay between a video cue and the lights changing.

This is an independent [Advatek Community Labs](https://github.com/advatekcommunitylabs) project. [Share a use case](https://github.com/advatekcommunitylabs/PixLite-Mk3-for-BrightSign/issues/new) and tell us which moment in your show should trigger the lights. Please leave out private installation details.
