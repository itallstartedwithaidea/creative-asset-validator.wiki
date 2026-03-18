# Google Ads Creative with Cloudinary MCP

## Overview

This tutorial shows how to use the Cloudinary MCP to prepare creative assets for Google Ads campaigns — including Search Responsive Display, Performance Max, Standard Display, and Demand Gen.

## What You'll Learn

1. Set up Cloudinary MCP in your AI tool (Cursor, Claude Desktop, etc.)
2. Upload a master creative asset
3. Validate it against all Google Ads placement specs
4. Generate all required size derivatives with AI-powered resizing
5. Organize derivatives by campaign type

## Prerequisites

- Cloudinary account ([sign up free](https://cloudinary.com/users/register_free))
- AI tool with MCP support (Cursor, Claude Desktop, VS Code, Windsurf)
- One high-quality master creative image (recommended: 1200x1200 or larger)

---

## Step 1: Install the Cloudinary MCP

### In Cursor

1. Open Settings > Cursor Settings > MCP Tools > New MCP Server
2. Add this configuration to `~/.cursor/mcp.json`:

```json
{
  "mcpServers": {
    "cloudinary-asset-mgmt": {
      "url": "https://asset-management.mcp.cloudinary.com/sse"
    },
    "cloudinary-analysis": {
      "url": "https://analysis.mcp.cloudinary.com/sse"
    }
  }
}
```

3. Click Connect next to each server and authenticate with your Cloudinary account

### In Claude Desktop

1. Go to Settings > Developer > Edit Config
2. Add:

```json
{
  "mcpServers": {
    "cloudinary-asset-mgmt": {
      "command": "npx",
      "args": ["mcp-remote", "https://asset-management.mcp.cloudinary.com/sse"]
    }
  }
}
```

3. Restart Claude Desktop and authenticate when prompted

---

## Step 2: Upload Your Master Creative

Once the MCP is connected, you can upload via natural language:

**Prompt:**
> "Upload this image to my Cloudinary account in the folder `google-ads/summer-2026` and tag it as `master-creative` and `summer-campaign`"

The MCP will:
- Upload the image to Cloudinary
- Store it in the specified folder
- Apply the tags
- Return the public_id and secure_url

---

## Step 3: Understand Google Ads Specs

### Responsive Display Ads (RDA)

| Asset Type | Aspect Ratio | Recommended Size | Required |
|-----------|-------------|-----------------|----------|
| Landscape image | 1.91:1 | 1200x628 | Yes |
| Square image | 1:1 | 1200x1200 | Yes |
| Portrait image | 4:5 | 960x1200 | Optional |
| Logo (landscape) | 4:1 | 1200x300 | Recommended |
| Logo (square) | 1:1 | 1200x1200 | Yes |

### Performance Max (PMax)

All RDA sizes above, plus:

| Asset Type | Aspect Ratio | Recommended Size |
|-----------|-------------|-----------------|
| Video landscape | 16:9 | 1920x1080 |
| Video square | 1:1 | 1080x1080 |
| Video vertical | 9:16 | 1080x1920 |

### Standard Display Sizes

| Size | Placement |
|------|-----------|
| 300x250 | Medium Rectangle (most common) |
| 728x90 | Leaderboard |
| 160x600 | Wide Skyscraper |
| 336x280 | Large Rectangle |
| 300x600 | Half Page |
| 320x50 | Mobile Leaderboard |
| 320x100 | Large Mobile Banner |
| 970x250 | Billboard |
| 970x90 | Large Leaderboard |
| 250x250 | Square |
| 200x200 | Small Square |

---

## Step 4: Generate All Derivatives

### Responsive Display Sizes

**Prompt:**
> "Using my uploaded image `google-ads/summer-2026/master-creative`, create the following derivatives using Cloudinary transformations:
> 1. Landscape 1200x628 with auto gravity and fill crop
> 2. Square 1200x1200 with auto gravity and fill crop
> 3. Portrait 960x1200 with auto gravity and fill crop
> 
> For each, use `f_auto,q_auto` for optimal format and quality. Save each to the folder `google-ads/summer-2026/responsive-display` with descriptive names."

The MCP will generate transformation URLs like:

```
# Landscape (1.91:1)
https://res.cloudinary.com/your-cloud/image/upload/w_1200,h_628,c_fill,g_auto,f_auto,q_auto/google-ads/summer-2026/master-creative

# Square (1:1)
https://res.cloudinary.com/your-cloud/image/upload/w_1200,h_1200,c_fill,g_auto,f_auto,q_auto/google-ads/summer-2026/master-creative

# Portrait (4:5)
https://res.cloudinary.com/your-cloud/image/upload/w_960,h_1200,c_fill,g_auto,f_auto,q_auto/google-ads/summer-2026/master-creative
```

### Standard Display Sizes with AI Generative Fill

For display ads that require exact pixel dimensions different from your original aspect ratio, use generative fill:

**Prompt:**
> "Create derived images for all Google Display Network standard sizes using my master creative. For sizes where the aspect ratio differs significantly from my original, use Cloudinary's generative fill (`c_pad,b_gen_fill`) to extend the image rather than cropping. Save all to `google-ads/summer-2026/display`."

The MCP generates URLs with gen fill:

```
# 728x90 Leaderboard (very different aspect ratio - gen fill extends)
https://res.cloudinary.com/your-cloud/image/upload/w_728,h_90,c_pad,g_auto,b_gen_fill,f_auto,q_auto/google-ads/summer-2026/master-creative

# 300x250 Medium Rectangle
https://res.cloudinary.com/your-cloud/image/upload/w_300,h_250,c_fill,g_auto,f_auto,q_auto/google-ads/summer-2026/master-creative

# 160x600 Wide Skyscraper (gen fill for vertical extension)
https://res.cloudinary.com/your-cloud/image/upload/w_160,h_600,c_pad,g_auto,b_gen_fill,f_auto,q_auto/google-ads/summer-2026/master-creative

# 300x600 Half Page
https://res.cloudinary.com/your-cloud/image/upload/w_300,h_600,c_pad,g_auto,b_gen_fill,f_auto,q_auto/google-ads/summer-2026/master-creative
```

### PMax Video Sizes

**Prompt:**
> "If I have a 16:9 video uploaded as `google-ads/summer-2026/hero-video`, generate transformation URLs for PMax video requirements:
> - 16:9 at 1920x1080
> - 1:1 at 1080x1080
> - 9:16 at 1080x1920
> Use fill crop with auto gravity for each."

---

## Step 5: Validate All Derivatives

**Prompt:**
> "List all assets in my `google-ads/summer-2026` folder and for each one, tell me:
> 1. Current dimensions and aspect ratio
> 2. File size (must be under 5MB for Google Ads images)
> 3. Format (should be JPG, PNG, or GIF)
> 4. Which Google Ads placement(s) it's compatible with"

---

## Step 6: Organize with Structured Metadata

If you've set up the Structured Metadata MCP server, tag each derivative:

**Prompt:**
> "Add structured metadata to all assets in `google-ads/summer-2026/display`:
> - Campaign: Summer 2026
> - Platform: Google Ads
> - Placement Type: (appropriate placement name for each size)
> - Status: Ready for Review"

---

## Complete GDN Essential Package

Here's a single prompt to generate an entire Google Display Network package:

**Prompt:**
> "I have a master creative uploaded at `campaigns/master`. Using Cloudinary, generate the complete GDN Essential package — all 11 standard display sizes. Use `c_fill,g_auto` for sizes close to my original aspect ratio, and `c_pad,b_gen_fill` for sizes that differ significantly. Save each as a named transformation and put them in `campaigns/gdn-essential/`. The sizes I need are: 300x250, 728x90, 160x600, 336x280, 300x600, 320x50, 320x100, 970x250, 970x90, 250x250, 200x200."

---

## Tips for Best Results

1. **Start with the largest asset** — Upload at least 1200x1200 for best quality across all sizes
2. **Use `g_auto`** — Cloudinary's AI gravity detection keeps the subject centered
3. **Use `b_gen_fill` for extreme ratios** — A 728x90 leaderboard from a square image needs AI fill, not crop
4. **Always add `f_auto,q_auto`** — Automatic format selection (WebP where supported) and quality optimization
5. **Tag consistently** — Use campaign, platform, and placement tags for easy retrieval
6. **Check file sizes** — Google Ads images must be under 5MB (150KB recommended for display)

## Related Pages

- [[Facebook Meta Creative with Cloudinary MCP]]
- [[Programmatic Display with Cloudinary MCP]]
- [[Cloudinary Overview]]
- [[Transformation Reference]]
