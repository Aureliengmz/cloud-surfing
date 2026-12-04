# Cloud Surfing

Fly through photorealistic, real-time volumetric clouds in your browser: golden hour, towering cumulus, seas of cloud, sunsets and moonlight. One HTML file, WebGL 2 and Web Audio, no libraries and no build step.

**[Live demo](https://aureliengmz.github.io/cloud-surfing/)** · drag to steer · scroll to change speed · settings top-right

[![Cloud Surfing: click to watch the video](media/sunset.jpg)](media/cloud-surfing.mp4)

▶ [Watch the video](media/cloud-surfing.mp4) (a sunset flight through towering cumulus, with sound)

**Size:** one `index.html` of **723 KB** (428 KB gzipped). More than half of it is images embedded in the file: the ground (public-domain NASA imagery), the app icons and the credit badge. The code itself, renderer and sound together, is **about 250 KB** (86 KB gzipped). Nothing is loaded from anywhere else. The video and image in `media/` are only for this README.

## Run

Open `index.html` in a recent browser (Chrome, Edge, Firefox or Safari 15+), from disk or any static host. It runs on desktop and on phones, and needs WebGL 2. Sound starts on the first click or tap, as browsers require.

| Desktop | |
| --- | --- |
| Drag | Look and steer |
| Scroll wheel, or W / S | Speed |
| Arrow keys, or A / D | Turn and climb |
| Space | Pause |
| H | Hide the interface |
| D | Performance overlay |

On a phone, drag to steer; a stick on the left and a speed control on the right appear for one-handed flight.

The settings button (top-right) holds the time of day (with Sunrise, Noon, Golden hour, Sunset and Night shortcuts, or let the day run), the sound (several flight sounds, generative music, each with its own volume), places to jump to, cloud coverage, speed, the ground, the quality level, and an optional break reminder.

**Places:** Golden hour, Between the layers, Sea of clouds, Between the towers, Stratosphere, Under the ceiling, Fair-weather cumulus, Dawn, Full moon.

## How it works

**Clouds.** Every pixel marches a ray through a 120 km world of cloud. The shapes come from a weather map (coverage, cloud type, towers) carved by 3D noise: a fractal detail texture baked on the GPU at startup gives the billows and the wispy edges. Far clouds use coarse shapes and the fine detail fades in as you get closer, chosen per pixel from its size on screen, so distant clouds stay soft without wasting work. Empty space is skipped with a pyramid of the highest cloud top per cell.

**Light.** Sunlight and moonlight are scattered through the cloud with a phase function that keeps the silver lining when you look towards the sun, light diffusing through the cloud approximated so the shadowed sides stay bright, as real clouds do, and an atmosphere model for the sky colour at every hour. Clouds cast shadows on each other and on the ground. Exposure adapts to the scene like a camera.

**Ground.** Public-domain NASA Blue Marble crops (three regions) or a procedural ground, with relief shading, water and soft cloud shadows.

**Speed.** The cloud pass is rendered at reduced resolution and reprojected over time, then upscaled. Quality adapts to the device by default (or set it to High, Medium or Low), and rendering stops while the tab is hidden.

**Sound.** Everything is synthesised live with the Web Audio API, no samples: wind and airflow layers, glider, propeller, airliner and jet cabins that follow your speed, altitude, turns and whether you are inside a cloud, plus a calm generative ambient score.

**Break reminder.** Optional and off by default: a gentle chime and a small card at the interval you choose, inviting you to take five minutes above the clouds.

## URL options

| Option | Effect |
| --- | --- |
| `?q=high`, `medium` or `low` | Force a quality level |
| `?hour=18.5` | Start at a time of day |
| `?cov=0.5` | Cloud coverage, 0 to 1 |
| `?alt=4000` | Start altitude in metres |

## Credits

<a href="https://x.com/Aurelien_Gz"><img src="media/aurelien.jpg" width="20" height="20" alt=""></a> Made by [Aurélien](https://x.com/Aurelien_Gz) at
<a href="https://lumaris.works"><picture><source media="(prefers-color-scheme: dark)" srcset="media/lumaris-dark.svg"><img src="media/lumaris-light.svg" width="14" height="14" alt=""></picture></a> [Lumaris](https://lumaris.works).

Ground imagery: NASA Blue Marble (public domain). Title font: Cormorant Garamond (SIL Open Font License 1.1).

MIT License, see [LICENSE](LICENSE).
