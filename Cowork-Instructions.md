# Using Claude Cowork with Cloudinary

## What is Cowork?

Cowork is part of Anthropic's Claude app. You describe a task in plain language and Claude carries it out with the tools you connect. With [Cloudinary's MCP servers](https://cloudinary.com/documentation/cloudinary_llm_mcp) connected, a creative team can resize, check and organize ad assets without writing code.

## Setting Up for Advertising Creative Workflows

### Step 1: Connect Your Cloudinary Account

1. Open Cowork in the Claude desktop app
2. Add Cloudinary as a connector, using [Cloudinary's MCP instructions](https://cloudinary.com/documentation/cloudinary_llm_mcp), and sign in to your Cloudinary account
3. Ensure the following add-ons are enabled in your Cloudinary Console:
   - **AI Generative Fill** (required for ad resizing)
   - **Auto-Tagging** (recommended for organization)
   - **Content Moderation** (recommended for ad compliance)

### Step 2: Understand the Advertising Workflow

The typical workflow for ad creative teams:

```
Upload master creative → Validate against platform specs → AI resize to all required sizes → Download / use CDN URLs
```

In Cowork, you do this entirely through conversation.

## Example Cowork Sessions

### Session 1: Google Ads Display Package

**You:**
> I just uploaded a hero image to the `campaigns/summer-2026` folder. I need all Google Ads Display Network sizes generated from it. The standard sizes are: 300x250, 728x90, 160x600, 336x280, 300x600, 320x50, 320x100, 970x250.
>
> For sizes where the aspect ratio is very different from my original (like 728x90 leaderboard), use generative fill (`c_pad, b_gen_fill`) to extend the image instead of cropping. For sizes close to my original aspect ratio, use smart crop (`c_fill, g_auto`).
>
> Save all as derived assets in `campaigns/summer-2026/gdn/` with descriptive names.

**Cowork will:**
1. Find your uploaded image
2. Generate each size with the appropriate crop method
3. Save each derivative to the specified folder
4. Return preview URLs for all generated assets

### Session 2: Meta Campaign Package

**You:**
> From my image at `campaigns/summer-2026/hero`, create the complete Meta ad package:
> - Facebook Feed 1:1 at 1080x1080
> - Facebook Feed 4:5 at 1080x1350
> - Facebook Stories 9:16 at 1080x1920 (use gen_fill to extend)
> - Instagram Feed 1:1 at 1080x1080
> - Instagram Stories 9:16 at 1080x1920 (use gen_fill)
>
> Use auto gravity for all. Apply f_auto, q_auto for optimal delivery. Tag everything with "summer-2026" and "meta-ads".

### Session 3: Validate Before Launch

**You:**
> List all assets in my `campaigns/summer-2026/gdn/` folder. For each one, tell me:
> 1. Its current dimensions
> 2. File size (must be under 150KB for GDN)
> 3. Format
> 4. Whether it meets Google Ads requirements
>
> Flag any that are too large and create optimized versions with more aggressive compression.

### Session 4: Brand Kit from Logo

**You:**
> I uploaded our company logo as `brand/logo-master`. Generate a complete social media brand kit:
> - Facebook Profile: 180x180, c_fill, f_png
> - Facebook Cover: 851x315, c_pad, b_gen_fill, f_jpg
> - Instagram Profile: 320x320, c_fill, f_png
> - LinkedIn Profile: 400x400, c_fill, f_png
> - LinkedIn Cover: 1584x396, c_pad, b_gen_fill, f_jpg
> - YouTube Profile: 800x800, c_fill, f_png
> - YouTube Banner: 2560x1440, c_pad, b_gen_fill, f_jpg
> - Twitter Profile: 400x400, c_fill, f_png
> - Twitter Header: 1500x500, c_pad, b_gen_fill, f_jpg
> - Favicon: 32x32, c_fill, f_ico
>
> Save all to `brand/social-kit/` with platform names.

### Session 5: Named Transformations for Team Reuse

**You:**
> Create these named transformations so my team can reuse them:
> - `gdn-300x250`: w_300,h_250,c_fill,g_auto,f_auto,q_auto
> - `gdn-728x90`: w_728,h_90,c_pad,g_auto,b_gen_fill,f_auto,q_auto
> - `gdn-160x600`: w_160,h_600,c_pad,g_auto,b_gen_fill,f_auto,q_auto
> - `meta-feed`: w_1080,h_1080,c_fill,g_auto,f_auto,q_auto
> - `meta-stories`: w_1080,h_1920,c_pad,g_auto,b_gen_fill,f_auto,q_auto
> - `meta-portrait`: w_1080,h_1350,c_fill,g_auto,f_auto,q_auto

## Tips for Non-Technical Teams

1. **Always specify "use Cloudinary"** — Cowork may suggest alternatives; be explicit
2. **Name your crop mode** — Say "generative fill" or "smart crop" so the AI picks the right method
3. **Mention file size limits** — Google Ads needs under 150KB; Meta allows up to 30MB
4. **Use folders** — Organize by `campaign/platform/` for easy retrieval
5. **Tag everything** — Tags make batch operations easier ("delete all assets tagged campaign-old")
6. **Ask for previews** — Say "show me previews" to visually verify before downloading

## Cowork vs MCP vs Direct Tool

| Approach | Best For | Technical Level |
|----------|----------|-----------------|
| **Cowork** | Non-technical teams, one-off resizing, exploration | None required |
| **Cloudinary MCP** | Developers in Cursor/VS Code, repeatable workflows | Moderate |
| **Creative Asset Validator UI** | Daily workflow, visual validation, batch operations | None required |
| **REST API** | Automation, CI/CD, programmatic access | High |

## Related Pages

- [[Cloudinary MCP Setup]]
- [[Gemini Instructions]]
- [[Google Ads Creative with Cloudinary MCP]]
- [[Getting Started]]
