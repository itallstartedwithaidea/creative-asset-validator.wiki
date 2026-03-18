# Getting Started

## Prerequisites

- A modern web browser (Chrome, Firefox, Edge, Safari)
- A Google account (for authentication)
- A Cloudinary account (free tier works for basic usage)

## Quick Start

1. **Navigate** to the deployed application URL
2. **Sign in** with your Google account
3. **Upload** your first creative asset (drag & drop or click to browse)
4. **View validation results** — the system immediately checks your asset against 50+ platform specs

## Setting Up API Keys

### Required: Cloudinary

1. Create a free account at [cloudinary.com](https://cloudinary.com)
2. Navigate to Settings > API Keys in the Cloudinary Console
3. In the Creative Asset Validator, go to Settings > API Keys
4. Enter your Cloud Name, API Key, and API Secret

### Optional: AI Providers

For AI-powered features (creative analysis, image generation, animation):

| Provider | Features Enabled | Where to Get Key |
|----------|-----------------|------------------|
| Google AI Studio | Gemini analysis, Imagen generation, Veo animation | [aistudio.google.com](https://aistudio.google.com) |
| OpenAI | GPT-5.2 creative analysis, DALL-E generation | [platform.openai.com](https://platform.openai.com) |
| Anthropic | Claude strategy analysis | [console.anthropic.com](https://console.anthropic.com) |

## First Upload Walkthrough

### Step 1: Upload an Asset

- Drag and drop an image or video onto the upload area
- Or click "Upload" to browse your files
- Supported formats: JPG, PNG, WebP, GIF, MP4, MOV, AVI

### Step 2: Review Validation Results

After upload, you'll see:
- **Asset details**: Dimensions, aspect ratio, file size, format
- **Status badge**: DRAFT, APPROVED, or OFF-SIZE
- **Channel compatibility**: Green (compatible), Yellow (off-size with fix available)
- **Off-size count**: Number of channels that need resizing

### Step 3: Fix Off-Size Assets

Click **"AI Fix All"** to:
1. See all off-size channels grouped by category (Social, Display, Video)
2. Select which channels to generate derivatives for
3. Choose between AI outpainting (Gemini) or Cloudinary gen fill
4. Generate all derivatives with one click

### Step 4: Download or Share

- Download individual derivatives
- Download all as a batch
- Share via Cloudinary CDN URLs
- Link to CRM projects

## Cloudinary MCP Quick Setup

For AI-assisted workflows, add the Cloudinary MCP to your AI tool:

### Cursor / VS Code

Add to `~/.cursor/mcp.json`:

```json
{
  "cloudinary-asset-mgmt": {
    "url": "https://asset-management.mcp.cloudinary.com/sse"
  },
  "cloudinary-analysis": {
    "url": "https://analysis.mcp.cloudinary.com/sse"
  }
}
```

### Claude Desktop

Navigate to Settings > Developer > Edit Config and add:

```json
{
  "cloudinary-asset-mgmt": {
    "command": "npx",
    "args": ["mcp-remote", "https://asset-management.mcp.cloudinary.com/sse"]
  }
}
```

See [[Cloudinary MCP Setup]] for detailed instructions and advertising-specific workflows.
