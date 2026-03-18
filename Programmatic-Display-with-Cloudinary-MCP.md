# Programmatic Display with Cloudinary MCP

## Overview

This tutorial covers using the Cloudinary MCP to prepare creative assets for programmatic display campaigns across multiple DSPs — including Google Display Network (GDN), The Trade Desk (TTD), DV360, and standard IAB sizes used across all exchanges.

## What You'll Learn

1. Generate all IAB standard display sizes from a single master creative
2. Use AI generative fill for extreme aspect ratio differences (e.g., 728x90 from a square)
3. Create DSP-specific packages (GDN, TTD, DV360)
4. Handle CTV (Connected TV) sizes
5. Validate file sizes and formats against exchange requirements

---

## IAB Standard Display Sizes

These sizes are accepted by virtually every ad exchange and DSP:

### Tier 1 — Most Common (Generate These First)

| Size | Name | Aspect Ratio | Usage |
|------|------|-------------|-------|
| 300x250 | Medium Rectangle | 6:5 | Most common web ad unit |
| 728x90 | Leaderboard | ~8:1 | Top-of-page banner |
| 160x600 | Wide Skyscraper | ~1:3.75 | Sidebar |
| 300x600 | Half Page | 1:2 | Premium sidebar |
| 320x50 | Mobile Leaderboard | 32:5 | Mobile banner |

### Tier 2 — Extended Sizes

| Size | Name | Aspect Ratio |
|------|------|-------------|
| 336x280 | Large Rectangle | 6:5 |
| 970x250 | Billboard | ~4:1 |
| 970x90 | Large Leaderboard | ~11:1 |
| 320x100 | Large Mobile Banner | 16:5 |
| 250x250 | Square | 1:1 |
| 200x200 | Small Square | 1:1 |
| 468x60 | Full Banner | ~8:1 |
| 120x600 | Skyscraper | 1:5 |

### Tier 3 — CTV / Video

| Size | Name | Aspect Ratio |
|------|------|-------------|
| 1920x1080 | Full HD | 16:9 |
| 1280x720 | HD | 16:9 |
| 3840x2160 | 4K UHD | 16:9 |

---

## DSP-Specific Packages

### GDN Essential Package

Google Display Network prioritizes these sizes:

```
300x250, 728x90, 160x600, 336x280, 300x600, 320x50, 320x100, 970x250
```

### The Trade Desk Complete Package

TTD supports all IAB sizes plus:

```
All IAB Standard + 1920x1080 (CTV) + 1280x720 (CTV)
```

### DV360 Complete Package

DV360 includes YouTube companion sizes:

```
All IAB Standard + 300x60 (YouTube companion) + 1920x1080 (CTV)
```

---

## Step-by-Step Tutorial

### Step 1: Upload Your Master Creative

**Prompt:**
> "Upload this campaign image to Cloudinary in `programmatic/q2-2026/master`. Tag it with `master`, `programmatic`, `q2-2026`. Tell me its dimensions and aspect ratio."

### Step 2: Assess Which Sizes Need AI Fill vs Smart Crop

This is the critical decision for display ads. Given a master creative, some sizes can use simple smart crop (`c_fill,g_auto`), while sizes with wildly different aspect ratios need generative fill (`c_pad,b_gen_fill`).

**Decision matrix for a 1:1 (square) master:**

| Target Size | Target Ratio | Method | Why |
|-------------|-------------|--------|-----|
| 300x250 | 6:5 | `c_fill,g_auto` | Close to square — smart crop works |
| 336x280 | 6:5 | `c_fill,g_auto` | Close to square |
| 250x250 | 1:1 | `c_fill,g_auto` | Exact match |
| 200x200 | 1:1 | `c_fill,g_auto` | Exact match |
| 728x90 | 8:1 | `c_pad,b_gen_fill` | Extreme horizontal — needs AI fill |
| 970x250 | 4:1 | `c_pad,b_gen_fill` | Very wide — needs AI fill |
| 970x90 | 11:1 | `c_pad,b_gen_fill` | Extremely wide — needs AI fill |
| 160x600 | 1:3.75 | `c_pad,b_gen_fill` | Extreme vertical — needs AI fill |
| 120x600 | 1:5 | `c_pad,b_gen_fill` | Extreme vertical — needs AI fill |
| 300x600 | 1:2 | `c_pad,b_gen_fill` | Vertical — needs AI fill |
| 320x50 | 32:5 | `c_pad,b_gen_fill` | Extreme horizontal — needs AI fill |
| 320x100 | 16:5 | `c_pad,b_gen_fill` | Wide — needs AI fill |

### Step 3: Generate GDN Essential Package

**Prompt:**
> "From my master creative at `programmatic/q2-2026/master`, generate the GDN Essential package using Cloudinary. Use the right crop mode for each:
> 
> **Smart crop (aspect ratio close to original):**
> - 300x250 — c_fill, g_auto
> - 336x280 — c_fill, g_auto
> 
> **AI Generative Fill (aspect ratio differs significantly):**
> - 728x90 — c_pad, g_auto, b_gen_fill
> - 160x600 — c_pad, g_auto, b_gen_fill
> - 300x600 — c_pad, g_auto, b_gen_fill
> - 320x50 — c_pad, g_auto, b_gen_fill
> - 320x100 — c_pad, g_auto, b_gen_fill
> - 970x250 — c_pad, g_auto, b_gen_fill
> 
> Apply f_auto,q_auto:best to all. Save derived assets to `programmatic/q2-2026/gdn-essential/` with size in filename (e.g., `gdn-300x250`)."

### Generated URLs

```
# 300x250 Medium Rectangle (smart crop)
https://res.cloudinary.com/{cloud}/image/upload/w_300,h_250,c_fill,g_auto,f_auto,q_auto:best/programmatic/q2-2026/master

# 728x90 Leaderboard (AI gen fill — extends horizontally)
https://res.cloudinary.com/{cloud}/image/upload/w_728,h_90,c_pad,g_auto,b_gen_fill,f_auto,q_auto:best/programmatic/q2-2026/master

# 160x600 Wide Skyscraper (AI gen fill — extends vertically)
https://res.cloudinary.com/{cloud}/image/upload/w_160,h_600,c_pad,g_auto,b_gen_fill,f_auto,q_auto:best/programmatic/q2-2026/master

# 300x600 Half Page (AI gen fill)
https://res.cloudinary.com/{cloud}/image/upload/w_300,h_600,c_pad,g_auto,b_gen_fill,f_auto,q_auto:best/programmatic/q2-2026/master

# 970x250 Billboard (AI gen fill — extends horizontally)
https://res.cloudinary.com/{cloud}/image/upload/w_970,h_250,c_pad,g_auto,b_gen_fill,f_auto,q_auto:best/programmatic/q2-2026/master
```

### Step 4: Add CTV Sizes for TTD/DV360

**Prompt:**
> "Also generate CTV sizes from my master creative:
> - 1920x1080 (Full HD) — c_pad, g_center, b_gen_fill
> - 1280x720 (HD) — c_pad, g_center, b_gen_fill
> 
> Save to `programmatic/q2-2026/ctv/`."

### Step 5: Validate File Sizes

Display ad exchanges have strict file size limits:

| Exchange | Max File Size (Image) | Max File Size (HTML5) |
|----------|-----------------------|-----------------------|
| GDN | 150KB recommended | 150KB |
| TTD | 200KB | 200KB |
| DV360 | 150KB | 150KB |
| AppNexus | 100KB | 200KB |

**Prompt:**
> "Check the file size of every asset in `programmatic/q2-2026/gdn-essential/`. For any that exceed 150KB, create an additional optimized version with `q_auto:eco` quality setting. List all sizes and flag any that are still too large."

If an asset is too large, Cloudinary can compress further:

```
# More aggressive compression
https://res.cloudinary.com/{cloud}/image/upload/w_300,h_250,c_fill,g_auto,f_auto,q_60/programmatic/q2-2026/master

# Even more aggressive with WebP forced
https://res.cloudinary.com/{cloud}/image/upload/w_300,h_250,c_fill,g_auto,f_webp,q_50/programmatic/q2-2026/master
```

### Step 6: Create Named Transformations for Reuse

**Prompt:**
> "Create the following named transformations in my Cloudinary account so I can reuse them:
> - `gdn-300x250`: w_300,h_250,c_fill,g_auto,f_auto,q_auto:best
> - `gdn-728x90`: w_728,h_90,c_pad,g_auto,b_gen_fill,f_auto,q_auto:best
> - `gdn-160x600`: w_160,h_600,c_pad,g_auto,b_gen_fill,f_auto,q_auto:best
> - `gdn-300x600`: w_300,h_600,c_pad,g_auto,b_gen_fill,f_auto,q_auto:best
> - `gdn-320x50`: w_320,h_50,c_pad,g_auto,b_gen_fill,f_auto,q_auto:best
> - `gdn-970x250`: w_970,h_250,c_pad,g_auto,b_gen_fill,f_auto,q_auto:best"

Now any future image can use:
```
https://res.cloudinary.com/{cloud}/image/upload/t_gdn-728x90/{any_public_id}
```

---

## Complete Programmatic Package (Power Prompt)

Generate everything for a multi-DSP buy in one go:

> "I have a master creative at `programmatic/q2-2026/master`. Generate the complete programmatic display package:
> 
> **Tier 1 (must-have):** 300x250, 728x90, 160x600, 300x600, 320x50
> **Tier 2 (recommended):** 336x280, 970x250, 970x90, 320x100, 250x250, 200x200
> **CTV:** 1920x1080, 1280x720
> 
> For each size:
> - Use `c_fill,g_auto` if aspect ratio is within 0.5 of the original
> - Use `c_pad,g_auto,b_gen_fill` if aspect ratio differs significantly
> - Apply `f_auto,q_auto:best`
> - Create as derived assets in `programmatic/q2-2026/all-sizes/`
> - Name each with its dimensions (e.g., `display-300x250`)
> 
> After generating, list all with file sizes and flag any over 150KB."

---

## Comparison: Cloudinary Gen Fill vs Traditional Crop

### 728x90 Leaderboard from a 1:1 Source

**Traditional crop (`c_fill`):**
- Crops to 728x90 from center
- Loses ~90% of vertical content
- Subject may be partially or fully cut off

**Cloudinary AI Gen Fill (`c_pad,b_gen_fill`):**
- Places original content in center
- AI generates matching scene content on left and right
- Full subject is preserved
- Background extends naturally

This is the core value proposition — you don't lose creative content when adapting to extreme aspect ratios.

---

## Tips for Programmatic Display

1. **File size matters more than quality** — A 300x250 at 200KB will be rejected by most exchanges. Target under 100KB for maximum reach.
2. **WebP reduces size 25-35%** — `f_auto` serves WebP to supported browsers automatically.
3. **Named transformations = consistency** — Create them once, use everywhere. Ensures every team member generates identical sizes.
4. **Gen fill quality varies** — Review extreme ratios (728x90, 970x90) manually. AI fill works best with clean backgrounds.
5. **Batch with folder structure** — Use `campaign/dsp/size` folder structure for organization.

## Related Pages

- [[Google Ads Creative with Cloudinary MCP]]
- [[Facebook Meta Creative with Cloudinary MCP]]
- [[Cloudinary Overview]]
- [[Transformation Reference]]
