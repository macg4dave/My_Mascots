# House Art Style & AI Generation Guide

This guide defines the shared visual style for **Ruby**, **Dusty**, and **Patches** so AI image generators can create **brand-new poses, outfits, and scenes** while keeping the characters unmistakable and consistent.

> **Core rule:** New art should be genuinely new. Use the reference images and character sheets (`ruby/CHARACTER.md`, `dusty/CHARACTER.md`, `patches/CHARACTER.md`) to lock in identity and style — do not just copy/paste or trace an existing pose.

---

## Visual Style

- **Linework:** Clean, bold near-black outlines (`#0E0810`) with rounded ends and corners. Outer silhouette lines are thickest; interior detail lines are about two-thirds as thick. Fur and hair end in tapered points.
- **Shading & Light:** Light comes from the **upper left**. Clean cel-shading with flat base colours and 1–2 soft-edged shadow/highlight steps. Subtle lavender rim highlights (`#6B4766` → `#BF82B8`) on dark surfaces.
- **Texture:** Smooth, clean 2D vector/cartoon illustration look. **No** photorealism, painterly noise, grunge texture, heavy airbrushing, or outer glow.
- **Readability:** Strong, clear silhouettes and expressive faces that read cleanly at both large wallpaper sizes and small icon/thumbnail sizes.
- **Mood:** Friendly, lively, cosy, and suitable for all ages.

---

## How to Prompt an AI Generator for New Art

1. **Attach 1–2 reference images** of the character(s) from this repo — prefer **clean transparent/plain-background portraits** (`together/standing.png`, `dusty/dusty.png`) over busy scenes, so background props (like potted plants, boxes, or laptops) don't bleed into the new image.
2. **Paste the character's "AI Prompt Block"** from their `CHARACTER.md` file (`ruby/CHARACTER.md`, `dusty/CHARACTER.md`, or `patches/CHARACTER.md`).
3. **Describe the new scene, pose, expression, and outfit** — explicitly tell the generator to create a *new* pose/angle and **ignore all background props and scenery** from the reference images.
4. **Include the standard negative / leave-out rules:**
   - Do not copy background props or furniture from reference images (no random potted plants, laptops, or boxes unless requested in the prompt).
   - No text, watermarks, or signatures (unless designing a titled banner).
   - No extra limbs, extra tails, or broken hands/paws.
   - Strictly SFW, fully clothed, natural, and wholesome (see [USAGE.md](USAGE.md)).

---

## Quick Quality Check (Before Committing New Art)

- [ ] Put it side by side with a reference image: does it clearly look like the same character?
- [ ] Check the character's **Must-Have** and **Never-Include** lists in `CHARACTER.md`.
- [ ] Count fingers, legs, tails, ears, and whiskers.
- [ ] Check that outfits and poses are natural, friendly, and 100% SFW.
