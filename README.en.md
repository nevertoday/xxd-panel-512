<div align="center">

# XXD Panel 512｜Pitch-Black Mist Flare

**Turns your subject into a glowing mist silhouette on pitch black, pierced by a vivid sharp star-flare.**

<a href="README.md">简体中文</a> · <strong>English</strong> · <a href="README.ja.md">日本語</a> · <a href="README.ko.md">한국어</a> · <a href="README.ar.md">العربية</a>

</div>

<table>
  <tr>
    <td width="50%"><img src="./assets/examples/sample-01.png" alt="XXD Panel 512 · 01 · Violinist in silhouette"><br><sub>01 · Violinist in silhouette</sub></td>
    <td width="50%"><img src="./assets/examples/sample-02.png" alt="XXD Panel 512 · 02 · Backlit ballet dancer"><br><sub>02 · Backlit ballet dancer</sub></td>
  </tr>
</table>

<p align="center"><sub>Top: the original photo. Bottom: the same photo in this style.</sub></p>

## What it is

A Skill for AI agents such as Claude Code and Codex. Give it a photo and it paints a finished PNG following the original Panel 512 prompt.

- **What it looks like:** The upper half keeps the photograph in its true photographic look, with the subject, light and details intact. The lower half becomes an avant-garde mist-silhouette graphic set in pitch-black negative space, distilling the subject into a luminous silhouette built from soft-focus airbrush misting, diffused feathering and flat hard-edge fills, where an elongated sharp star-flare pierces the outline-free light-bleed shadow vertically to lock focus through stark contrast; hues follow the photo while holding an extreme low-key, predominantly achromatic base with stark light-dark contrast, reserving a vivid high-chroma colour strictly for the flare to convey a cool, detached and enigmatic mood. The subject anchors on a central vertical axis with only its base bleeding off the bottom edge, resting visual weight at the golden-ratio point counterbalanced asymmetrically by tiny lettering; clear, even margins frame the top, left and right with nothing touching those edges, while imagery and negative space stay roughly equal across the lower half with breathing gaps and bare empty areas free of ornament. A top-left title names a concrete object, action or place from the photo in any language, using simplified characters when Chinese appears, while the top-right and sides carry scattered tiny archival serial codes generated fresh for each photo, parameters, date stamps and diagonal arrows accompanied by brief English abbreviations and no sentimental lines, set like instrument readouts and spec tags for a stark digital aesthetic.
- **Keywords:** Pitch-black luminous mist silhouette · Airbrush misting and diffused feathering · Elongated sharp vivid star-flare · Extreme low-key achromatic contrast · Central axis and bottom-only bleed · Instrument-readout archival micro-text
- **What you can make:** A top–bottom comparison (photo above, design below), a left–right comparison, the design alone, or a wallpaper set for phone, tablet, desktop and watch. Pick several at once, at any ratio or exact pixel size.
- **What it is not:** Not a filter and not a template: every image is redrawn from your photo, and each photo is its own job.

## Get started in three steps

**1. Install.** Works with Claude Code, Codex and other agents that support Skills:

```bash
npx skills add https://github.com/nevertoday/xxd-panel-512 --skill xxd-panel-512
```

Then restart your agent session. You can also `git clone` this repository and link the folder to `~/.claude/skills/xxd-panel-512` or `~/.codex/skills/xxd-panel-512`.

**2. Make sure your agent can generate images.** This Skill has no image model of its own; it uses your agent's image generation, preferably GPT Image 2.

- Codex works as is when its built-in image generation is on.
- Claude Code and other agents without built-in image generation need an OpenAI-compatible image API. It takes about five minutes: see [Setting up image generation](#setting-up-image-generation).

Not sure? Just try it. If images can't be generated, the Skill stops and tells you before doing any work.

**3. Send a photo and say one sentence:**

> Use xxd-panel-512 to turn this photo into a 3:4 top–bottom poster with an English title.

If your request is complete, it starts right away; anything you left out (layout, ratio, text) it asks about, usually in one or two questions. Results are PNGs in a new folder under `~/Desktop/xxd/xxd-panel-512/`.

## Which photos work best

**Works well**

- Single people, profiles and animals with crisp outlines: someone under an umbrella at night, a backlit profile, a white cat on dark, a barn owl
- Translucent, reflective or luminous objects and drinks: a jellyfish in dark water, sparkling drink pouring into a glass, a glass prism, a filament bulb
- Clean-shaped flowers, plants and natural forms: white orchids on black, a calla lily, a backlit dandelion, a jagged snow peak
- Solitary buildings and vehicles in night or low light: a lighthouse under stars, a cabin in snow, a dusk sailboat, headlights in fog

**Not a good fit**

- Crowded frames, busy backgrounds or tiny scattered subjects that cannot condense into a single centred silhouette: large groups, packed markets, dense streets
- Requests to keep bright high-key colours, soft pastels or full multi-colour scenes, since the lower half locks into a pitch-black achromatic base with vivid colour reserved strictly for the flare
- Requests for crisp contour outlines, full photographic detail or full-bleed framing on every side, since the silhouette stays outline-free and misty and only the bottom edge bleeds
- Requests for sentimental captions, decorative flourishes in the empty black space, or traditional Chinese characters

## Samples

Each image below is a finished result this Skill made from one photo. The top–bottom and left–right sets use different photos.

### Top–bottom: photo above, design below

<table>
  <tr>
    <td width="50%"><img src="./assets/examples/sample-01.png" alt="XXD Panel 512 · 01 · Violinist in silhouette"><br><sub>01 · Violinist in silhouette</sub></td>
    <td width="50%"><img src="./assets/examples/sample-02.png" alt="XXD Panel 512 · 02 · Backlit ballet dancer"><br><sub>02 · Backlit ballet dancer</sub></td>
  </tr>
  <tr>
    <td width="50%"><img src="./assets/examples/sample-03.png" alt="XXD Panel 512 · 03 · White swan on dark water"><br><sub>03 · White swan on dark water</sub></td>
    <td width="50%"><img src="./assets/examples/sample-04.png" alt="XXD Panel 512 · 04 · Jellyfish in dark water"><br><sub>04 · Jellyfish in dark water</sub></td>
  </tr>
</table>

<details>
<summary>Show 15 more</summary>

<table>
  <tr>
    <td width="50%"><img src="./assets/examples/sample-05.png" alt="XXD Panel 512 · 05 · Owl in the night"><br><sub>05 · Owl in the night</sub></td>
    <td width="50%"><img src="./assets/examples/sample-06.png" alt="XXD Panel 512 · 06 · White lotus on dark water"><br><sub>06 · White lotus on dark water</sub></td>
  </tr>
  <tr>
    <td width="50%"><img src="./assets/examples/sample-07.png" alt="XXD Panel 512 · 07 · Backlit dandelion"><br><sub>07 · Backlit dandelion</sub></td>
    <td width="50%"><img src="./assets/examples/sample-08.png" alt="XXD Panel 512 · 08 · Single leaf on dark backdrop"><br><sub>08 · Single leaf on dark backdrop</sub></td>
  </tr>
  <tr>
    <td width="50%"><img src="./assets/examples/sample-09.png" alt="XXD Panel 512 · 09 · Red pomegranate in low light"><br><sub>09 · Red pomegranate in low light</sub></td>
    <td width="50%"><img src="./assets/examples/sample-10.png" alt="XXD Panel 512 · 10 · Steaming teacup on dark backdrop"><br><sub>10 · Steaming teacup on dark backdrop</sub></td>
  </tr>
  <tr>
    <td width="50%"><img src="./assets/examples/sample-11.png" alt="XXD Panel 512 · 11 · Glass prism in the dark"><br><sub>11 · Glass prism in the dark</sub></td>
    <td width="50%"><img src="./assets/examples/sample-12.png" alt="XXD Panel 512 · 12 · Dimly glowing filament bulb"><br><sub>12 · Dimly glowing filament bulb</sub></td>
  </tr>
  <tr>
    <td width="50%"><img src="./assets/examples/sample-13.png" alt="XXD Panel 512 · 13 · Chess pieces in dim light"><br><sub>13 · Chess pieces in dim light</sub></td>
    <td width="50%"><img src="./assets/examples/sample-14.png" alt="XXD Panel 512 · 14 · Solitary cabin under the stars"><br><sub>14 · Solitary cabin under the stars</sub></td>
  </tr>
  <tr>
    <td width="50%"><img src="./assets/examples/sample-15.png" alt="XXD Panel 512 · 15 · Car headlights in night fog"><br><sub>15 · Car headlights in night fog</sub></td>
    <td width="50%"><img src="./assets/examples/sample-16.png" alt="XXD Panel 512 · 16 · Sailboat on the twilight sea"><br><sub>16 · Sailboat on the twilight sea</sub></td>
  </tr>
  <tr>
    <td width="50%"><img src="./assets/examples/sample-17.png" alt="XXD Panel 512 · 17 · Lightning in dark clouds"><br><sub>17 · Lightning in dark clouds</sub></td>
    <td width="50%"><img src="./assets/examples/sample-18.png" alt="XXD Panel 512 · 18 · Sand dunes at night"><br><sub>18 · Sand dunes at night</sub></td>
  </tr>
  <tr>
    <td width="50%"><img src="./assets/examples/sample-19.png" alt="XXD Panel 512 · 19 · Iceberg in dark waters"><br><sub>19 · Iceberg in dark waters</sub></td>
  </tr>
</table>

</details>

### Left–right: photo left, design right

<table>
  <tr>
    <td width="50%"><img src="./assets/examples/sample-20.png" alt="XXD Panel 512 · 20 · Guitarist in silhouette"><br><sub>20 · Guitarist in silhouette</sub></td>
    <td width="50%"><img src="./assets/examples/sample-21.png" alt="XXD Panel 512 · 21 · Lantern bearer at night"><br><sub>21 · Lantern bearer at night</sub></td>
  </tr>
  <tr>
    <td width="50%"><img src="./assets/examples/sample-22.png" alt="XXD Panel 512 · 22 · Deer in a misty forest"><br><sub>22 · Deer in a misty forest</sub></td>
    <td width="50%"><img src="./assets/examples/sample-23.png" alt="XXD Panel 512 · 23 · Swan on dark water"><br><sub>23 · Swan on dark water</sub></td>
  </tr>
</table>

<details>
<summary>Show 16 more</summary>

<table>
  <tr>
    <td width="50%"><img src="./assets/examples/sample-24.png" alt="XXD Panel 512 · 24 · Butterfly on black"><br><sub>24 · Butterfly on black</sub></td>
    <td width="50%"><img src="./assets/examples/sample-25.png" alt="XXD Panel 512 · 25 · White flower on dark backdrop"><br><sub>25 · White flower on dark backdrop</sub></td>
  </tr>
  <tr>
    <td width="50%"><img src="./assets/examples/sample-26.png" alt="XXD Panel 512 · 26 · Red rose on black"><br><sub>26 · Red rose on black</sub></td>
    <td width="50%"><img src="./assets/examples/sample-27.png" alt="XXD Panel 512 · 27 · Monstera leaf in dim light"><br><sub>27 · Monstera leaf in dim light</sub></td>
  </tr>
  <tr>
    <td width="50%"><img src="./assets/examples/sample-28.png" alt="XXD Panel 512 · 28 · Wine glass in dim light"><br><sub>28 · Wine glass in dim light</sub></td>
    <td width="50%"><img src="./assets/examples/sample-29.png" alt="XXD Panel 512 · 29 · Pouring coffee in low light"><br><sub>29 · Pouring coffee in low light</sub></td>
  </tr>
  <tr>
    <td width="50%"><img src="./assets/examples/sample-30.png" alt="XXD Panel 512 · 30 · Crystal ball in dim light"><br><sub>30 · Crystal ball in dim light</sub></td>
    <td width="50%"><img src="./assets/examples/sample-31.png" alt="XXD Panel 512 · 31 · Candle burning in the dark"><br><sub>31 · Candle burning in the dark</sub></td>
  </tr>
  <tr>
    <td width="50%"><img src="./assets/examples/sample-32.png" alt="XXD Panel 512 · 32 · Dimly lit hanging lamp"><br><sub>32 · Dimly lit hanging lamp</sub></td>
    <td width="50%"><img src="./assets/examples/sample-33.png" alt="XXD Panel 512 · 33 · Spiral staircase in low light"><br><sub>33 · Spiral staircase in low light</sub></td>
  </tr>
  <tr>
    <td width="50%"><img src="./assets/examples/sample-34.png" alt="XXD Panel 512 · 34 · Dimly lit stone archway"><br><sub>34 · Dimly lit stone archway</sub></td>
    <td width="50%"><img src="./assets/examples/sample-35.png" alt="XXD Panel 512 · 35 · Night train"><br><sub>35 · Night train</sub></td>
  </tr>
  <tr>
    <td width="50%"><img src="./assets/examples/sample-36.png" alt="XXD Panel 512 · 36 · Canoe on a misty lake"><br><sub>36 · Canoe on a misty lake</sub></td>
    <td width="50%"><img src="./assets/examples/sample-37.png" alt="XXD Panel 512 · 37 · Waterfall in a dark forest"><br><sub>37 · Waterfall in a dark forest</sub></td>
  </tr>
  <tr>
    <td width="50%"><img src="./assets/examples/sample-38.png" alt="XXD Panel 512 · 38 · Lone tree in the mist"><br><sub>38 · Lone tree in the mist</sub></td>
    <td width="50%"><img src="./assets/examples/sample-39.png" alt="XXD Panel 512 · 39 · Dark ocean waves at night"><br><sub>39 · Dark ocean waves at night</sub></td>
  </tr>
</table>

</details>

## Just say it

No parameters to memorise. Say what you want:

| You want | Say |
|---|---|
| Top–bottom comparison | Make a 3:4 top–bottom comparison |
| Left–right comparison | Make a 16:9 left–right comparison, photo on the left |
| Design only | Just the design, no photo, 9:16 portrait |
| A wallpaper set | Make matching wallpapers for phone, tablet, desktop and watch |
| Several ratios | Make this one at 1:1, 3:4 and 16:9 |
| Your own text | Use the title “Let the wind pass through” exactly as written |
| No text | No text at all |
| Text language | Write the text in Japanese |
| A whole folder | Turn every photo in this folder into a top–bottom comparison |
| Same as last time | Use my settings from last time |

Prefer the command line? The flags map one to one:

```text
/xxd-panel-512 photo.jpg --mode top-bottom --size 3:4 --text prompt --locale en-US
/xxd-panel-512 photo.jpg --mode design-only --size 9:16 --text none
/xxd-panel-512 ./photos --mode left-right --size 16:9 --text prompt --locale ja-JP
```

All flags are listed under [Parameters](#parameters).

## FAQ

**Does the original photo have to appear?** No. Ask for “design only” or a wallpaper set and the whole canvas is design.

**Who writes the text?** By default the image model writes it from your photo; you only choose the language. Give your own words and they are used exactly; or ask for no text. Anything that looks factual (places, dates, numbers) comes only from you or from what is visible in the photo, never invented.

**What if I don't like the result?** Say “one more”. It redraws from the original photo instead of editing the last result, so every attempt is different.

**Do photos in a batch mix together?** No. Each photo is generated on its own and never borrows another photo's colours, text or layout. Settings are asked once for the whole batch.

**Where do my photos go?** Only to the image model your agent uses. The Skill uploads nothing elsewhere and never prints endpoints or keys.

**How does this relate to other Panels?** XXD Panels are a family of styles, one per number, fully independent; install only the ones you like. To have AI recommend a style for a photo, or compare several at once, use the catalog [xxd-panel-all](https://github.com/nevertoday/xxd-panel-all).

## Original prompt

This style is defined entirely by Xiaoxiaodong's [original prompt](references/original-prompt/zh-CN.md) (in Chinese). The Skill only appends the layout, size and text settings you choose; it never summarises, translates or rewrites the prompt.

Reading translations (for reading only; never sent to the image model): [English](references/original-prompt/en.md) · [日本語](references/original-prompt/ja.md) · [한국어](references/original-prompt/ko.md) · [العربية](references/original-prompt/ar.md)

## Setting up image generation

You need an OpenAI-compatible API that serves `gpt-image-2` (or a compatible model) and its API key. This creates a separate config and leaves your Codex settings alone:

```bash
mkdir -p ~/.xxd-imagegen
cat > ~/.xxd-imagegen/config.toml <<'EOF'
model_provider = "image"

[model_providers.image]
base_url = "https://api.openai.com/v1"   # or your compatible endpoint
env_key = "XXD_IMAGE_API_KEY"
EOF

# add to ~/.zshrc or ~/.bashrc so your agent can read them
echo 'export XXD_IMAGEGEN_CODEX_DIR=~/.xxd-imagegen' >> ~/.zshrc
echo 'export XXD_IMAGE_API_KEY=your-key' >> ~/.zshrc
```

Reopen your terminal and agent, then check once from this Skill's folder:

```bash
python3 scripts/configured_imagegen.py probe
```

`"ok":true` means it works. The check only reports readiness; it never prints the endpoint or key. If your Codex already generates images through a compatible API, skip this step.

## Parameters

| Flag | Values |
|---|---|
| `--mode` | `top-bottom` · `left-right` · `design-only` · `wallpaper-pack` (phone, tablet, desktop, watch); combine freely |
| `--size` | `auto` recommended · `source` match the photo · `1:1` `3:4` `4:3` `4:5` `5:4` `2:3` `3:2` `9:16` `16:9` `21:9` `5:7` `7:5` · exact pixels such as `2160x3840`; combine freely |
| `--text` | `prompt` written from the photo · `exact` your words (with `--copy "…"`) · `none` no text |
| `--locale` | text language, e.g. `zh-CN` `en-US` `ja-JP` `ko-KR` `ar` |
| `--wallpaper` | `linked` a matching set · `independent` four separate designs |
| `--wallpaper-size` | device pixels, e.g. `phone=1440x3200,desktop=3840x2160` |
| `--out` | another output root (default `~/Desktop/xxd/xxd-panel-512/`) |
| `--prefs` | `last` reuse · `edit` start from last time · `new` choose again · `off` don't remember this time · `clear` forget |

- With every value given, nothing is asked; otherwise only the missing values are. Pass a folder instead of `photo.jpg` to batch.
- Combinations are generated one by one: 2 modes × 3 sizes = 6 images, each composed for its own canvas rather than cropped.
- Comparisons are exactly 50:50. Usually the model paints only the design half and a script places the untouched photo beside it, so the split is centred and the photo is unchanged.
- Files are named like `source-001-street-top-bottom-3x4-1152x1536.png`, all in one flat task folder.
- Only layout, size, text mode and language are remembered, never photos, copy or keys.

<!-- xxd-readme-ads:start -->
## About XXD

XXD is Xiaoxiaodong's abbreviated brand name. This project is created and maintained by [@xiaoxiaodong01](https://x.com/xiaoxiaodong01).

## Xiaoxiaodong multi-platform membership · CNY 699/year

> **Advertising disclosure:** The QR code, membership, and paid-service links below are XXD promotional information. Scanning or purchasing is entirely optional and does not affect access to this project.

One annual membership unlocks three benefits together: **Knowledge Planet + the XXD Member Prompt Library + membership for all General Skills**. They are included in one membership; no separate purchase is required.

<!-- xxd-panel-command-system:start -->

### How the Skills work together

| Level | Included | What it does |
|---|---|---|
| **General** | [`xxd-panel-all`](https://github.com/xiaoxiaodong-ai/xxd-panel-all) | Detects available numbered Skills, recommends them by image, theme, or use, and organizes multi-style and batch tasks. |
| **Soldier** | `xxd-panel-NNN` | Each numbered Skill follows its own original brief and aesthetic to complete the specific task assigned by the General. |

<!-- xxd-panel-command-system:end -->

### What you receive

1. **One-to-one WeChat AI learning and project support**
   Add Xiaoxiaodong on WeChat via the QR code below to discuss AI learning, tools, and real projects one to one, with practical guidance and answers. Representative questions may be organized into member resources.
2. **A growing member prompt library**
   The [XXD Member Prompt Library](https://vip.xiaoxiaodong.ai/) currently contains about 140,000 prompts and keeps growing.
3. **All General Skills and usage support**
   One membership covers every General Skill, with usage guidance and Q&A when you need help.
4. **Priority for high-need requests**
   Frequently requested, high-need prompts and Skills are reviewed and developed first where appropriate.

### How to join

- [Activate membership on the member website](https://vip.xiaoxiaodong.ai/).
- Or scan the QR code below to add Xiaoxiaodong on WeChat for one-to-one activation support.

<p align="center"><a href="https://xiaoxiaodong.pages.dev/assets/wechat-qr.png"><img src="https://xiaoxiaodong.pages.dev/assets/wechat-qr.png" alt="Contact Xiaoxiaodong" width="280"></a></p>
<!-- xxd-readme-ads:end -->

## License

**Free for noncommercial use; commercial use needs separate permission.** This project (Skill, original prompts, scripts and documentation) is licensed under [PolyForm Noncommercial 1.0.0](LICENSE). The source is public, but it is not open source as the OSI defines it.

- **Free:** personal study and hobby work; making images from your own photos to keep or share on your personal accounts (not ads, sponsored posts or product promotion); noncommercial changes and redistribution with the LICENSE included.
- **Commercial use by individuals needs permission:** paid client work, ads and product promotion, small-batch merchandise, paid courses or communities. Usually granted, as the author confirms in writing.
- **Organisations must sign an agreement:** any commercial use by a company, studio, MCN or brand, internal use included, and any integration into an app, website, SaaS or API.
- **Not licensed:** reselling, renaming or repackaging the Skills, prompts or samples.
- The Xiaoxiaodong membership does not include a commercial licence. The original photos in the samples belong to their photographers and are shown for demonstration only.

To apply, add Xiaoxiaodong on WeChat and write "commercial licence". Full terms and the QR code: [Commercial licensing](COMMERCIAL.md).
