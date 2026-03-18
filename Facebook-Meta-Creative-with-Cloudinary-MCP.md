# Facebook / Meta Creative with Cloudinary MCP

## Overview

This tutorial walks through using the Cloudinary MCP to prepare creative assets for a full Meta advertising campaign — covering Facebook Feed, Stories, Reels, Instagram, Audience Network, and Messenger placements.

## What You'll Learn

1. Understand every Meta placement spec and its requirements
2. Generate all required aspect ratio derivatives from one master creative
3. Use AI generative fill for Stories/Reels (9:16) from landscape originals
4. Validate assets against Meta's file size and format requirements
5. Organize a complete Meta campaign asset package

---

## Meta Placement Specs

### Facebook

| Placement | Aspect Ratio | Recommended Size | Max File Size |
|-----------|-------------|-----------------|---------------|
| Feed (Single Image) | 1:1 | 1080x1080 | 30MB |
| Feed (Carousel) | 1:1 | 1080x1080 | 30MB |
| Feed (Landscape) | 1.91:1 | 1200x628 | 30MB |
| Feed (Portrait) | 4:5 | 1080x1350 | 30MB |
| Stories | 9:16 | 1080x1920 | 30MB |
| Reels | 9:16 | 1080x1920 | 4GB (video) |
| In-Stream Video | 16:9 | 1920x1080 | 4GB |
| Marketplace | 1:1 | 1080x1080 | 30MB |
| Right Column | 1:1 | 1080x1080 | 30MB |

### Instagram

| Placement | Aspect Ratio | Recommended Size | Max File Size |
|-----------|-------------|-----------------|---------------|
| Feed (Square) | 1:1 | 1080x1080 | 30MB |
| Feed (Portrait) | 4:5 | 1080x1350 | 30MB |
| Feed (Landscape) | 1.91:1 | 1080x566 | 30MB |
| Stories | 9:16 | 1080x1920 | 30MB |
| Reels | 9:16 | 1080x1920 | 4GB |
| Explore | 1:1 | 1080x1080 | 30MB |
| Carousel | 1:1 | 1080x1080 | 30MB |

### Audience Network & Messenger

| Placement | Aspect Ratio | Recommended Size |
|-----------|-------------|-----------------|
| Audience Network Banner | 16:9 | 1200x628 |
| Audience Network Interstitial | 1:1 | 1080x1080 |
| Messenger Inbox | 1:1 | 1080x1080 |
| Messenger Stories | 9:16 | 1080x1920 |

---

## Step-by-Step Tutorial

### Step 1: Upload Master Creative

**Prompt:**
> "Upload this campaign image to Cloudinary in the folder `meta-campaigns/spring-2026` with tags `master`, `spring-campaign`, `meta-ads`. Return the public_id and dimensions."

### Step 2: Generate All Aspect Ratio Derivatives

The beauty of Meta campaigns is that they primarily need just 4 aspect ratios. Here's how to generate all of them:

**Prompt:**
> "Using my master creative at `meta-campaigns/spring-2026/hero-image`, generate four derivative images using Cloudinary:
> 
> 1. **Square (1:1)** — 1080x1080, use `c_fill,g_auto` for smart crop
> 2. **Portrait (4:5)** — 1080x1350, use `c_fill,g_auto`
> 3. **Landscape (1.91:1)** — 1200x628, use `c_fill,g_auto`
> 4. **Vertical (9:16)** — 1080x1920, use `c_pad,b_gen_fill,g_auto` (AI generative fill to extend for Stories/Reels)
> 
> Apply `f_auto,q_auto` to all. Save derived versions to `meta-campaigns/spring-2026/derivatives`."

### Generated Transformation URLs

```
# 1:1 Square — Feed, Marketplace, Explore, Carousel
https://res.cloudinary.com/{cloud}/image/upload/w_1080,h_1080,c_fill,g_auto,f_auto,q_auto/meta-campaigns/spring-2026/hero-image

# 4:5 Portrait — Feed (best performing), Instagram Feed
https://res.cloudinary.com/{cloud}/image/upload/w_1080,h_1350,c_fill,g_auto,f_auto,q_auto/meta-campaigns/spring-2026/hero-image

# 1.91:1 Landscape — Feed, Audience Network
https://res.cloudinary.com/{cloud}/image/upload/w_1200,h_628,c_fill,g_auto,f_auto,q_auto/meta-campaigns/spring-2026/hero-image

# 9:16 Vertical — Stories, Reels (AI extends the image)
https://res.cloudinary.com/{cloud}/image/upload/w_1080,h_1920,c_pad,g_auto,b_gen_fill,f_auto,q_auto/meta-campaigns/spring-2026/hero-image
```

### Step 3: Add Text Overlays (Optional)

For Stories and Reels, you may want to add CTA text:

**Prompt:**
> "Take my 9:16 Stories derivative and add a text overlay at the bottom that says 'Shop Now' in white, bold, 48px font with a semi-transparent dark background bar. Use Cloudinary's text overlay capabilities."

```
https://res.cloudinary.com/{cloud}/image/upload/w_1080,h_1920,c_pad,g_auto,b_gen_fill/l_text:Arial_48_bold:Shop%20Now,co_white,g_south,y_100,b_rgb:00000080,w_1080,h_80,c_fit/f_auto,q_auto/meta-campaigns/spring-2026/hero-image
```

### Step 4: Generate Carousel Variations

For carousel ads, you might want to create multiple crops of the same image:

**Prompt:**
> "From my master creative, generate 5 carousel slides at 1080x1080 each. Use Cloudinary's gravity options to create different focal points:
> 1. `g_auto` (AI-selected)
> 2. `g_north_west` (top-left focus)
> 3. `g_center` (center focus)
> 4. `g_south_east` (bottom-right focus)
> 5. `g_auto:faces` (face-focused)
> 
> Save each to `meta-campaigns/spring-2026/carousel/`"

### Step 5: Validate the Package

**Prompt:**
> "List all assets in `meta-campaigns/spring-2026/derivatives` and `meta-campaigns/spring-2026/carousel`. For each, verify:
> - File size is under 30MB
> - Format is JPG, PNG, or WebP
> - Dimensions match Meta's requirements
> - Aspect ratio is within Meta's accepted range
> 
> Flag any assets that don't meet requirements."

### Step 6: Create a Named Transformation for Reuse

Save this as a preset for future campaigns:

**Prompt:**
> "Create a named transformation in my Cloudinary account called `meta-stories` that applies: width 1080, height 1920, crop pad, gravity auto, background gen_fill, format auto, quality auto. This way I can reuse it for any future Stories creative."

Once created, any future image can use:
```
https://res.cloudinary.com/{cloud}/image/upload/t_meta-stories/{public_id}
```

---

## Complete Meta Campaign Package (Single Prompt)

Here's a power prompt that generates everything at once:

> "I have a master creative at `meta-campaigns/spring-2026/hero-image`. Generate the complete Meta advertising package using Cloudinary:
> 
> **Facebook:**
> - Feed Square: 1080x1080, c_fill, g_auto
> - Feed Portrait: 1080x1350, c_fill, g_auto
> - Feed Landscape: 1200x628, c_fill, g_auto
> - Stories: 1080x1920, c_pad, b_gen_fill, g_auto
> - Marketplace: 1080x1080, c_fill, g_auto
> 
> **Instagram:**
> - Feed Square: 1080x1080, c_fill, g_auto
> - Feed Portrait: 1080x1350, c_fill, g_auto
> - Stories: 1080x1920, c_pad, b_gen_fill, g_auto
> - Reels: 1080x1920, c_pad, b_gen_fill, g_auto
> - Explore: 1080x1080, c_fill, g_auto
> 
> **Audience Network:**
> - Banner: 1200x628, c_fill, g_auto
> - Interstitial: 1080x1080, c_fill, g_auto
> 
> Apply f_auto,q_auto to all. Create derived assets in `meta-campaigns/spring-2026/final/` with descriptive filenames."

---

## Tips for Meta Creative

1. **4:5 performs best in Feed** — Portrait takes up more screen real estate
2. **9:16 needs gen fill from landscape sources** — Don't just crop; use `b_gen_fill` to extend
3. **Safe zones for Stories** — Keep text and important content in the center 1080x1420 area (top and bottom have UI overlays)
4. **WebP format** — Using `f_auto` lets Cloudinary serve WebP to supported browsers, reducing file size 25-35%
5. **Batch with tags** — Tag all derivatives with campaign name for easy retrieval

## Related Pages

- [[Google Ads Creative with Cloudinary MCP]]
- [[Programmatic Display with Cloudinary MCP]]
- [[Cloudinary Overview]]
