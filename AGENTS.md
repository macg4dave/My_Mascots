# Agent Guide — My_Mascots (Ruby, Dusty & Patches)

This repository is the **single source of truth** for Dave's (`@macg4dave`) three mascots: **Ruby**, **Dusty**, and **Patches**. Read this file before generating, editing, organizing, or copying mascot artwork into other repositories.

---

## 1. Licensing & Usage Rules (Always Follow)

- **License:** All mascot artwork in this repository is copyright © 2026 Dave (`@macg4dave`) and licensed under **CC BY-ND 4.0** (see [LICENSE](LICENSE)) with additional character rules in [USAGE.md](USAGE.md).
- **Never re-license mascot art under GPL, MIT, or CC BY / CC BY-SA:** When copying mascot images into another repo (such as `TillyOS`, `TillyOS_Games`, `TillyOS-Website`, or game mods), keep the **code** under that repo's code license and list the **mascot artwork separately under CC BY-ND 4.0**, pointing back to `https://github.com/macg4dave/My_Mascots`.
- **Standard notice to add in target repos (`README.md`, `CREDITS.md`, or `debian/copyright`):**
  > Ruby, Dusty, and Patches mascot artwork © 2026 Dave (`@macg4dave`), licensed under [CC BY-ND 4.0](https://creativecommons.org/licenses/by-nd/4.0/). See [My_Mascots](https://github.com/macg4dave/My_Mascots) for canonical artwork and usage guidelines.
- **Content boundary:** All generated or edited artwork must be **strictly SFW, fully clothed, natural, friendly, and suitable for all ages**. Never generate nude, suggestive, violent, or hateful depictions.

---

## 2. How to Generate New Mascot Images (Best Practices)

Before calling any image generator:

1. **Read [STYLE.md](STYLE.md)** and the relevant character sheet(s):
   - [ruby/CHARACTER.md](ruby/CHARACTER.md)
   - [dusty/CHARACTER.md](dusty/CHARACTER.md)
   - [patches/CHARACTER.md](patches/CHARACTER.md)
2. **Use clean, plain-background reference images to prevent reference bleed:**
   - **Ruby:** `ruby/ruby-360-styles.jpg` (best for avoiding outfit/hair lock-in), `ruby/ruby-standing.jpg`, `ruby/ruby-expressions.jpg`
   - **Dusty:** `dusty/dusty-360.jpg`, `dusty/dusty.png`, `dusty/dusty-poses.jpg`
   - **Patches:** `patches/patches-360.jpg`, `patches/patches-sitting.jpg`, `patches/patches-poses.jpg`
   - **Avoid** feeding busy wallpapers (with potted plants, laptops, boxes, or furniture) as references unless you specifically want that scene — otherwise background props will bleed into new images.
3. **Respect what is locked vs. flexible:**
   - **Ruby:** Lock her face, light freckles, red-brown eyes, mulberry-purple hair *colour*, and **curvy hourglass adult proportions** (do not flatten or exaggerate/sexualize). Keep her **hairstyle, clothing, and earrings flexible** so she adapts naturally to any era or setting.
   - **Dusty:** Lock her warm aubergine fluffy fur (`#3D2A38`), lavender rim highlights, big purple eyes, tiny fang on her right (viewer's left), three white whiskers per side, and **no collar / no white patches**. Playful, naughty personality; slightly larger and fluffier than Patches.
   - **Patches:** Lock her sleek cream-white fur, dark charcoal patch strictly over her **left eye and left ear**, upper-back patch, dark-tipped tail, golden-amber eyes, and **red collar with round gold bell** (always worn). Calm, sitting, curious personality; **noticeably smaller than Dusty**.
4. **Always create genuinely new poses and scenes** — never trace, warp, or copy-paste an existing pose.
5. **Inspect every generated image by eye** before saving: check proportions, markings, leg/tail/finger counts, and make sure no unwanted props (like random potted plants) snuck in.

---

## 3. Where to Store Images & Why

Keep the repository clean and predictable so both humans and AIs can find the right reference immediately:

| Folder | What Goes Here | Why |
| --- | --- | --- |
| `ruby/` | Solo Ruby portraits, expression sheets, 360° cards, and `CHARACTER.md` | Clean, prop-free solo references for AI generation |
| `dusty/` | Solo Dusty transparent PNGs, pose sheets, 360° cards, and `CHARACTER.md` | Clean solo references for Dusty |
| `patches/` | Solo Patches portraits, pose sheets, 360° cards, and `CHARACTER.md` | Clean solo references for Patches |
| `together/` | Group illustrations featuring 2 or all 3 mascots (e.g. `standing.png`, `board-game.jpg`) | Keeps multi-character scenes separate from solo references |
| `wallpapers/light/` & `wallpapers/dark/` | 1920×1080 illustrated desktop wallpapers | Ready-to-use desktop backgrounds, separated by theme |
| `games/pictures/` & `games/sprites/` | Game-specific illustrations, spritesheets, and animation frames (`TillyOS_Games`) | Keeps game assets organized without cluttering portrait folders |
| `mods/<mod-name>/` | Artwork made for specific game mods (e.g. `mods/jetsteady/`) | Tracks mod-specific outfits and banners by project |

**File hygiene rules:**
- Use lowercase `kebab-case` filenames named after who/what is in the image (e.g. `ruby-1900s-street.png`, `patches-360.jpg`).
- Do **not** commit byte-for-byte duplicates or resized copies of an existing master.
- When adding notable new artwork or reference sheets, update `README.md` (and `Best Reference Images` in the relevant `CHARACTER.md` if it's a new reference).

---

## 4. Workflow for Copying Images to Other Repos

1. **Create or update the master image in `My_Mascots` first** so nothing gets lost or out of sync across projects.
2. **Copy only the specific files the target repo needs** (and resize/convert to WebP/PNG there if the app or game needs smaller dimensions).
3. **Ensure the target repo carries the `CC BY-ND 4.0` mascot notice** (see Section 1) so the license travels with the images.
