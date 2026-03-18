# Cloudinary MCP Setup

## What is the Cloudinary MCP?

The [Model Context Protocol (MCP)](https://modelcontextprotocol.io/) enables AI assistants to interact with external tools. Cloudinary's official MCP servers let you manage, transform, and analyze media assets through natural language in tools like Cursor, Claude Desktop, VS Code, and Windsurf.

Instead of manually building transformation URLs or writing SDK code, you can say things like:
- "Upload this image and resize it to 300x250 with auto gravity"
- "Tag all assets in my campaign folder with 'approved'"
- "Analyze this image for brand safety"

## Available Cloudinary MCP Servers

| Server | Package | Description |
|--------|---------|-------------|
| **Asset Management** | `@cloudinary/asset-management` | Upload, manage, transform, search, delete, organize |
| **Environment Config** | `@cloudinary/environment-config` | Upload presets, named transformations, webhooks |
| **Structured Metadata** | `@cloudinary/structured-metadata` | Metadata fields, values, conditional rules |
| **Analysis** | `@cloudinary/analysis` | AI tagging, moderation, object detection, OCR |
| **MediaFlows** | (separate docs) | Low-code workflow automation |

## Quick Setup by Tool

### Cursor (Recommended for Developers)

Add to `~/.cursor/mcp.json`:

```json
{
  "mcpServers": {
    "cloudinary-asset-mgmt": {
      "url": "https://asset-management.mcp.cloudinary.com/sse"
    },
    "cloudinary-env-config": {
      "url": "https://environment-config.mcp.cloudinary.com/sse"
    },
    "cloudinary-smd": {
      "url": "https://structured-metadata.mcp.cloudinary.com/sse"
    },
    "cloudinary-analysis": {
      "url": "https://analysis.mcp.cloudinary.com/sse"
    }
  }
}
```

Click **Connect** next to each server in Cursor's MCP settings to authenticate via OAuth.

### Claude Desktop

Go to Settings > Developer > Edit Config:

```json
{
  "mcpServers": {
    "cloudinary-asset-mgmt": {
      "command": "npx",
      "args": ["mcp-remote", "https://asset-management.mcp.cloudinary.com/sse"]
    },
    "cloudinary-env-config": {
      "command": "npx",
      "args": ["mcp-remote", "https://environment-config.mcp.cloudinary.com/sse"]
    },
    "cloudinary-analysis": {
      "command": "npx",
      "args": ["mcp-remote", "https://analysis.mcp.cloudinary.com/sse"]
    }
  }
}
```

### Claude Code (CLI)

```bash
claude mcp add --transport sse cloudinary-asset-mgmt https://asset-management.mcp.cloudinary.com/sse
claude mcp add --transport sse cloudinary-env-config https://environment-config.mcp.cloudinary.com/sse
claude mcp add --transport sse cloudinary-analysis https://analysis.mcp.cloudinary.com/sse
```

### API Key Auth (Alternative to OAuth)

If OAuth isn't suitable, use headers:

```json
{
  "cloudinary-asset-mgmt": {
    "url": "https://asset-management.mcp.cloudinary.com/sse",
    "headers": {
      "cloudinary-url": "cloudinary://API_KEY:API_SECRET@CLOUD_NAME"
    }
  }
}
```

Get your credentials from [Cloudinary Console > Settings > API Keys](https://console.cloudinary.com/app/settings/api-keys).

## Advertising-Specific Workflows

Once set up, here are the key workflows for ad creative teams:

### Workflow 1: Upload + Validate + Resize

```
You:  "Upload hero-image.jpg to my-campaign/q2-2026 folder"
MCP:  Uploads, returns public_id and dimensions

You:  "Generate a 300x250 derivative with c_fill,g_auto,f_auto,q_auto"
MCP:  Creates transformation URL / derived asset

You:  "Now do 728x90 with c_pad,g_auto,b_gen_fill for AI fill"
MCP:  Creates gen-fill version that extends the image
```

### Workflow 2: Batch Campaign Package

```
You:  "From my master creative, generate all Google Ads Display sizes:
       300x250, 728x90, 160x600, 336x280, 300x600, 320x50, 320x100"
MCP:  Generates all 7 sizes with appropriate crop/gen-fill
```

### Workflow 3: Named Transformation Presets

```
You:  "Create a named transformation called 'meta-stories' with
       w_1080,h_1920,c_pad,g_auto,b_gen_fill,f_auto,q_auto"
MCP:  Creates reusable preset

You:  "Apply 'meta-stories' to all images tagged 'spring-campaign'"
MCP:  Generates Stories-ready versions for every tagged image
```

### Workflow 4: AI Analysis for Ad Compliance

```
You:  "Analyze this image for content moderation — is it safe for
       all ad networks?"
MCP:  Returns safety scores, detected content, moderation flags

You:  "Auto-tag this image so I can search for it later"
MCP:  Returns AI-generated tags (e.g., "product", "outdoor", "summer")
```

## Enhancing Results with Context Files

For the most accurate transformations, add the Cloudinary transformation rules file as context:

1. Download [cloudinary_transformation_rules.md](https://cloudinary.com/documentation/cloudinary_transformation_rules.md)
2. Add as context in your AI tool (see [[Getting Started]])
3. Append `use context7` to prompts for up-to-date code examples

## Limitations

- Analysis MCP does not support API key auth — use OAuth
- MCP responses may vary between sessions (LLM non-determinism)
- Heavy batch operations may hit Cloudinary rate limits on free tier
- Gen fill (`b_gen_fill`) requires a paid Cloudinary plan with the AI add-on enabled

## Related Pages

- [[Cloudinary Overview]]
- [[Google Ads Creative with Cloudinary MCP]]
- [[Facebook Meta Creative with Cloudinary MCP]]
- [[Programmatic Display with Cloudinary MCP]]
- [[Transformation Reference]]
