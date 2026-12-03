# Animated Portrait

**Made by Manish.** Turn a photo into a full-window ASCII portrait that reveals, breathes, blinks, follows the pointer, and moves its hair in a light breeze.

This is a photo-free starter based on the MIT-licensed [Animated ASCII Portrait](https://github.com/pranjal-samaiya/animated-ASCII-portrait). The included page runs in your browser with plain HTML, CSS, and JavaScript. It has no build step or server, and a photo chosen in the page stays on your computer.

## Try it in a minute

1. Download this repository (**Code → Download ZIP**) or clone it.
2. Open `index.html` in Chrome, Edge, Firefox, or Safari.
3. Choose a photo or drop one onto the page.
4. Press `C`, then click the eye on the left side of the screen, the eye on the right, and the bottom of the chin. This calibrates blinking and gaze tracking.
5. Move your pointer over the portrait and click to see the motion and ripples.

## Keep a portrait embedded locally

To make the page open directly on one portrait, Node.js can embed a photo into a local JavaScript file. No extra packages are needed.

1. Put your picture in the project folder, for example `my-photo.jpg`.
2. Run this from the project folder:
   ```sh
   node tools/embed-photo.js my-photo.jpg
   ```
3. Open `index.html`, press `C`, and mark both eyes and the chin.
4. Copy the generated `eyes` and `face` settings into `my-portrait.js`, replacing the existing values.
5. Reload the page.

The generated `my-portrait.js` contains the photo itself and is ignored by Git. Keep it out of public commits unless you want the image to be public.

## Tune the portrait

Positions in `portrait.js` and `my-portrait.js` are fractions of the image: `x: 0` is the left edge, `x: 1` the right; `y: 0` is the top and `y: 1` the bottom. Press `D` to show the photo and green guides.

| Setting | Purpose |
|---|---|
| `eyes` | Eye centers and sizes for blinking and gaze; easiest to set with `C` |
| `face` | Face oval; dark areas outside it can move as hair |
| `wind` | Hair movement direction, such as `{ x: 1, y: -0.2 }` |
| `body` | Optional clothing polygons so clothes move with breathing rather than hair |
| `hand` | Optional outline polygon for a visible hand |
| `fingers` | Optional lines for fingers inside the hand outline |

You can estimate `body`, `hand`, and `fingers` coordinates from the image dimensions, then press `D` to adjust them. Leave optional shapes empty when they are not needed.

In `animated-ascii.js`, the main visual settings are:

| Constant | Default | Effect |
|---|---:|---|
| `CHAR_SIZE` | `9.5` | Character height in pixels; smaller adds detail, larger looks chunkier |
| `RAMP` | `"  .:-~=+*?!7%8@0"` | Character density range from sparse to solid |
| `REVEAL_SECONDS` | `3.4` | Opening reveal duration |

## Photo tips

- A plain light backdrop or transparent PNG gives the cleanest edge; white connected to the image edge is removed automatically.
- Even lighting and clear contrast between hair and face help facial features read well.
- Head-and-shoulders framing works best, with the face near the upper middle.
- Around 700–1200 pixels wide is enough for a detailed result.

## Controls

| Input | Action |
|---|---|
| Move pointer | Soft spotlight and ripples; calibrated eyes follow it |
| Click or tap | Add a ripple |
| `C` | Calibrate both eyes and chin |
| `D` | Show or hide the source photo and guides |
| `T` | Switch between dark and paper themes |
| `R` | Replay the reveal |
| `S` | Save the current frame as a PNG |
| Drop a photo | Load another image |

The browser app saves a PNG still with `S`. For a GIF made by GPT, attach the photo and use the prompt below.

## What moves

- A cinematic fade-in starts close on the eyes, then pulls back.
- Characters scramble and settle from the face outward.
- The lower body rises and sways gently with breathing.
- Selected hair strands and flyaways move with the configured wind.
- The eyes blink and track the pointer after calibration.
- A drifting ASCII backdrop, light beam, soft glow, film grain, dust, cursor spotlight, and click ripples add atmosphere.
- Reduced-motion preferences are respected.

## Use with GPT

Send GPT this repository link and attach the photo you want to use. Ask:

> Use this repository as the style reference for the attached photo. Create the animated ASCII portrait as a GIF. Preserve the person's identity and the framing. Return only the finished GIF file, with no explanation. Do not commit or publish the photo.

The photo must be attached separately; the repository intentionally contains no personal portrait. The assistant can use the source code and settings here as its reference, then return the GIF as a separate file.

## Sharing

- To share a portrait privately, send the generated local `my-portrait.js` together with the project in a private archive.
- A public page that includes `my-portrait.js` also publishes the embedded photo. Share only when that is intended.
- For another person's portrait, use their separately supplied photo and keep it out of this repository.

## Files

| File | Purpose |
|---|---|
| `index.html` | Browser page and photo picker |
| `style.css` | Page layout, welcome screen, and messages |
| `animated-ascii.js` | Photo-to-character renderer, animation, and interactions |
| `portrait.js` | Photo-free default settings |
| `my-portrait.js` | Locally generated photo and settings; Git-ignored |
| `tools/embed-photo.js` | Embeds a local photo into `my-portrait.js` |
| `GPT_INSTRUCTIONS.md` | Instructions for producing a GIF from a supplied photo |

## How the effect works

1. The browser samples the image on a small hidden canvas, with one sample per character.
2. Brightness and nearby contrast choose the character; each character keeps a vivid version of the photo's color.
3. Transparent pixels and plain white background connected to the image edge are removed. Characters near the silhouette fade into the backdrop.
4. Each animation frame shifts characters slightly for breathing, hair, gaze, cursor waves, and ripples. Eye characters swap to animate pupils and blinks.
5. A soft blurred layer, lighting, and grain finish the full-window scene.

## Credits and license

**Made by Manish.** The underlying animation engine is adapted from [pranjal-samaiya/animated-ASCII-portrait](https://github.com/pranjal-samaiya/animated-ASCII-portrait), originally by AI With Aarzoo. The code is distributed under the included [MIT license](LICENSE).
