# Asset Validation

## How Validation Works

When you upload an asset to Creative Asset Validator, it is automatically checked against the specifications for 50+ advertising platforms and placements. The system determines whether the asset is compatible, off-size, or completely incompatible with each channel.

## Validation Flow

```
Upload Asset → Extract Metadata → Check Against CHANNEL_SPECS → Generate Report
                  │                        │
                  ├─ Width/Height          ├─ Aspect ratio match (±0.05 tolerance)
                  ├─ Aspect Ratio          ├─ Exact size match (display ads)
                  ├─ File Size             ├─ Duration check (video)
                  ├─ Duration (video)      ├─ File size limit check
                  └─ Format                └─ Format compatibility
```

## What Gets Checked

| Check | How It Works |
|-------|-------------|
| **Aspect Ratio** | Compares asset ratio to each channel's accepted ratios with ±0.05 tolerance |
| **Exact Size** | For display ads (e.g., 300x250), checks exact pixel dimensions |
| **Duration** | For video, checks against minDuration and maxDuration per channel |
| **File Size** | Checks against maxFileSizeMB when specified by the platform |
| **Format** | Validates against accepted formats (JPG, PNG, MP4, etc.) |

## Validation Results

Each channel returns one of three states:

| State | Badge | Meaning |
|-------|-------|---------|
| **Compatible** | Green | Asset meets all requirements for this channel |
| **Off-Size** | Yellow/Orange | Asset can be fixed (wrong aspect ratio or dimensions) |
| **Incompatible** | Red | Asset type doesn't match (e.g., image for video-only channel) |

## Supported Platforms

### Social Media

| Platform | Placements Checked |
|----------|--------------------|
| Facebook | Profile Picture, Cover (Desktop/Mobile), Feed, Stories, Reels |
| Instagram | Feed (Square/Portrait/Landscape), Stories, Reels, Explore |
| YouTube | Thumbnail, Channel Art, Shorts, In-Stream |
| TikTok | In-Feed, TopView |
| LinkedIn | Profile, Company Page, Feed, Stories |
| X (Twitter) | Profile, Header, In-Feed, Card |
| Pinterest | Standard Pin, Idea Pin |
| Snapchat | Snap Ad, Story Ad, Collection |
| Reddit | Feed |
| Bluesky | Feed |
| Threads | Feed |
| WhatsApp | Status |
| Google Business | Profile, Post |
| Quora | Ad Image |

### Display Advertising

| Platform | Sizes Checked |
|----------|---------------|
| GDN | 300x250, 728x90, 160x600, 336x280, 300x600, 320x50, 320x100, 970x250, 970x90 |
| The Trade Desk | All IAB Standard + CTV |
| DV360 | All IAB Standard + YouTube companion |
| CTV | 1920x1080, 1280x720, 3840x2160 |

### Packages

| Package | What's Included |
|---------|----------------|
| GDN Essential | All core GDN display sizes |
| TTD Complete | All TTD sizes including CTV |
| DV360 Complete | All DV360 sizes including YouTube companion |
| Universal Display | Union of all display sizes across platforms |

## Using Validation Results

### View Results

After upload, click on any asset to see:
1. Asset metadata (dimensions, ratio, size, format)
2. Compatible channel count
3. Off-size channel list with required specs
4. Fix suggestions for each off-size channel

### Fix Off-Size Assets

For each off-size channel, you can:
- Click the **resize button** (↔ icon) to generate a single derivative
- Click **"AI Fix All"** to generate derivatives for all off-size channels at once

See [[AI Fix All]] for details on the batch resize workflow.

## Related Pages

- [[AI Fix All]]
- [[Social Platform Specs]]
- [[Display Advertising Specs]]
