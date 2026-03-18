# Animate (Image-to-Video)

## Overview

The Animate feature converts still images into short video ads using Google's Veo 3.1 video generation model. Upload a static image and generate 4-10 second motion creative with AI-generated movement.

## How It Works

```
Still Image → Animate Panel → Configure → Veo 3.1 API → MP4 Video
                                  │
                          ┌───────┼───────┐
                          │       │       │
                       Duration  Style  Prompt
                       4/6/8/10s        (optional)
```

## Technology

| Component | Details |
|-----------|---------|
| **Model** | Google Veo 3.1 (`veo-3.1-generate-preview`) |
| **Fallback** | Veo 3.1 Fast (`veo-3.1-fast-generate-preview`) |
| **API** | Google Generative Language API |
| **Input** | Base64 image + text prompt |
| **Output** | MP4 video (720p, 16:9) |
| **Durations** | 4, 6, 8, or 10 seconds |

## Styles

| Style | Effect |
|-------|--------|
| **Auto** | AI selects the most appropriate motion |
| **Zoom** | Gradual zoom in or out |
| **Pan** | Horizontal or vertical camera movement |
| **Parallax** | Depth-based motion (foreground/background layers) |
| **Cinematic** | Film-quality motion with depth of field |

## Using Animate

### Step 1: Select an Image Asset

From your asset library, click the **"Animate"** button on any image asset.

### Step 2: Configure

- **Duration**: Choose 4, 6, 8, or 10 seconds
- **Style**: Select motion style or leave as Auto
- **Prompt** (optional): Describe the motion you want
  - Example: "Slow zoom into the product with a gentle bokeh effect"
  - Example: "Pan right across the scene revealing the full landscape"

### Step 3: Generate

Click "Generate" — the system:
1. Converts image to base64
2. Constructs a prompt combining style, duration, and your description
3. Calls Veo 3.1 API
4. Polls for completion (generation takes 30-120 seconds)
5. Returns MP4 blob URL

### Step 4: Review and Save

- Preview the generated video inline
- Download as MP4
- Save to asset library
- The video is linked to the source image as a derivative

## Prompt Tips

- **Be specific about motion**: "Slow dolly forward" is better than "make it move"
- **Mention the subject**: "The woman turns her head slightly and smiles" gives Veo context
- **Include atmosphere**: "Golden hour lighting with dust particles in the air" adds cinematic quality
- **Preserve composition**: The system automatically adds "Preserve the original composition" when applicable

## Advertising Use Cases

### Product Ads
- Upload a product photo → Animate with slow rotation and zoom
- "Slowly rotate the product 15 degrees while zooming in on the label"

### Lifestyle Ads
- Upload a lifestyle image → Add subtle motion for Stories/Reels
- "Add gentle wind blowing through hair, slight camera pan to the right"

### Display Ads (Animated)
- Create animated versions of static display ads
- 6-second loops work well for rich media display units

### Social Stories/Reels
- Turn static creative into video for Stories and Reels placements
- Animated content typically gets 2-3x engagement vs static on these placements

## Requirements

- Google AI Studio API key
- Image asset (video input is not supported)
- Stable internet connection (base64 upload can be large)

## Limitations

- Maximum output resolution: 720p (1280x720)
- Output aspect ratio: 16:9
- Generation time: 30-120 seconds per video
- API quota limits apply (Google AI Studio rate limits)

## Related Pages

- [[AI Fix All]]
- [[AI Studio]]
- [[Asset Validation]]
