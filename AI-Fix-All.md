# AI Fix All

## Overview

AI Fix All is the one-click batch resize feature that generates correctly-sized derivatives for every off-size channel simultaneously. It uses a combination of Cloudinary AI Generative Fill and Google Gemini outpainting to intelligently extend images rather than simply cropping them.

## How It Works

```
Asset Upload → Validation → Off-Size Detection → AI Fix All Panel
                                                       │
                                          ┌────────────┼───────────────┐
                                          │            │               │
                                   Social Channels  Display Ads   Platform Packages
                                     (checkboxes)   (checkboxes)   (quick select)
                                          │            │               │
                                          └────────────┼───────────────┘
                                                       │
                                              Generate Derivatives
                                                       │
                                          ┌────────────┼───────────────┐
                                          │                            │
                                  Gemini Outpainting          Cloudinary Gen Fill
                                  (standard ratios)           (non-standard ratios)
```

## Fix Methods

### Gemini Outpainting (Standard Ratios)

For common aspect ratios that Gemini supports natively:
- 1:1, 2:3, 3:2, 3:4, 4:3, 4:5, 5:4, 9:16, 16:9, 21:9

The system uses Google Gemini's image generation (Nano Banana / Imagen) to outpaint — extending the image content beyond its original boundaries with AI-generated content that matches the scene.

### Cloudinary Generative Fill (Non-Standard Ratios)

For display ad sizes with unusual aspect ratios (728x90, 160x600, etc.):

```
https://res.cloudinary.com/{cloud}/image/upload/w_{w},h_{h},c_pad,g_{gravity},b_gen_fill,q_auto:best,f_auto/{public_id}
```

Cloudinary's gen fill extends the image with AI-generated background content.

### Fallback Chain

1. **Gemini outpainting** (if ratio is standard and API key available)
2. **Cloudinary gen fill** (`b_gen_fill`)
3. **Cloudinary blurred background** (`b_blurred`)
4. **Cloudinary auto background** (`b_auto`)

## Using AI Fix All

### Step 1: Upload and See Off-Size Count

After uploading an asset, you'll see a badge like **"AI Fix All 163"** — this is the number of off-size channels.

### Step 2: Open the AI Fix Panel

Click the "AI Fix All" button to open the fix panel showing:

**Social Channels:**
- Facebook Profile Picture (1:1)
- Facebook Cover Desktop (3:2)
- Facebook Cover Mobile (16:9)
- Instagram Feed (1:1, 4:5)
- Instagram Stories (9:16)
- YouTube Thumbnail (16:9)
- TikTok (9:16)
- LinkedIn (1:1, 1.91:1)
- ...and more

**Display Packages:**
- GDN Essential (8 sizes)
- TTD Complete (10+ sizes)
- DV360 Complete (10+ sizes)
- Universal Display (all sizes)

**Individual Display Sizes:**
- 300x250, 728x90, 160x600, etc.

### Step 3: Select Channels

- Check individual channels you need
- Or select a package (e.g., "GDN Essential") to check all sizes in that package
- Or click "Select All" for everything

### Step 4: Generate

Click "Generate" and the system:
1. Queues all selected channels
2. Processes each one using the appropriate method (Gemini or Cloudinary)
3. Shows progress bar
4. Saves each derivative to your asset library
5. Links derivatives to the parent asset

### Step 5: Review and Download

Each generated derivative shows:
- Preview image
- Target channel name
- Dimensions
- File size
- Download button

## Requirements

- **Cloudinary account** with gen fill enabled (for non-standard ratios)
- **Google AI Studio API key** (for Gemini outpainting on standard ratios)
- Source image should be at least 600px on shortest side for best results

## Related Pages

- [[Asset Validation]]
- [[Animate]]
- [[Cloudinary Overview]]
