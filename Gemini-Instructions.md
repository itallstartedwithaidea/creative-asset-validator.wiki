# Using with Google Gemini / AI Studio

## Gemini CLI Integration

The Ad Creative MCP server works with [Gemini CLI](https://github.com/google-gemini/gemini-cli) for terminal-based creative asset management.

### Setup

1. Install Gemini CLI: `npm install -g @google/gemini-cli`
2. Add the MCP server to your Gemini CLI config (`~/.gemini/settings.json`):

```json
{
  "mcpServers": {
    "ad-creative": {
      "command": "node",
      "args": ["/path/to/creative-asset-validator/mcp-server/src/index.js"],
      "env": {
        "CLOUDINARY_CLOUD_NAME": "your_cloud_name",
        "CLOUDINARY_API_KEY": "your_api_key",
        "CLOUDINARY_API_SECRET": "your_api_secret"
      }
    }
  }
}
```

### Example Prompts in Gemini CLI

```bash
# Validate an asset
gemini> I have a 1080x1080 image. Which Google Ads Display sizes does it fit?

# Get all display specs
gemini> Show me all GDN display ad sizes

# Generate resize URLs
gemini> Generate Cloudinary URLs to resize my image at campaigns/hero for the GDN Essential package. My image is 1200x1200.

# Check Meta compatibility
gemini> Is a 640x600 image compatible with Facebook Stories? What would I need to fix?
```

## Google AI Studio (Gemini API) Direct Integration

For non-MCP usage, you can call the creative tools API directly from Gemini function calling.

### Function Declarations for Gemini

Add these function declarations when using the Gemini API with function calling:

```javascript
const tools = [{
  functionDeclarations: [
    {
      name: "validate_creative_asset",
      description: "Validate an advertising creative asset against 50+ platform specs. Returns compatible channels, off-size channels with fix suggestions, and incompatible channels.",
      parameters: {
        type: "OBJECT",
        properties: {
          width: { type: "NUMBER", description: "Asset width in pixels" },
          height: { type: "NUMBER", description: "Asset height in pixels" },
          type: { type: "STRING", enum: ["image", "video"], description: "Asset type" },
          category: { type: "STRING", enum: ["social", "gdn", "ttd", "dv360", "ctv", "all"], description: "Filter by platform category" }
        },
        required: ["width", "height", "type"]
      }
    },
    {
      name: "resize_for_ad_platform",
      description: "Generate a Cloudinary transformation URL to resize an asset for a specific advertising channel. Uses AI generative fill for extreme aspect ratio differences.",
      parameters: {
        type: "OBJECT",
        properties: {
          cloudName: { type: "STRING", description: "Cloudinary cloud name" },
          publicId: { type: "STRING", description: "Cloudinary public_id of the source asset" },
          channel: { type: "STRING", description: "Target channel (e.g. GDN Medium Rectangle, Facebook Stories)" },
          sourceWidth: { type: "NUMBER", description: "Source asset width" },
          sourceHeight: { type: "NUMBER", description: "Source asset height" }
        },
        required: ["cloudName", "publicId", "channel"]
      }
    },
    {
      name: "batch_resize_ad_package",
      description: "Generate Cloudinary URLs for an entire platform package (e.g. GDN Essential, Meta Complete). Returns all URLs at once.",
      parameters: {
        type: "OBJECT",
        properties: {
          cloudName: { type: "STRING", description: "Cloudinary cloud name" },
          publicId: { type: "STRING", description: "Cloudinary public_id" },
          package: { type: "STRING", enum: ["GDN Essential", "Meta Complete", "TTD Complete", "DV360 Complete", "Universal Display"], description: "Platform package" },
          sourceWidth: { type: "NUMBER", description: "Source width" },
          sourceHeight: { type: "NUMBER", description: "Source height" }
        },
        required: ["cloudName", "publicId", "package"]
      }
    },
    {
      name: "get_ad_platform_specs",
      description: "Get exact specifications for an advertising platform or channel. Returns dimensions, aspect ratios, file size limits, duration constraints.",
      parameters: {
        type: "OBJECT",
        properties: {
          channel: { type: "STRING", description: "Channel name or category (social, gdn, ttd, dv360, ctv)" }
        },
        required: ["channel"]
      }
    }
  ]
}];
```

### Calling via the Cloudflare API

The creative tools are also available as a REST API on googleadsagent.ai:

```bash
# Validate
curl -X POST https://www.googleadsagent.ai/api/creative-tools \
  -H "Content-Type: application/json" \
  -d '{"action":"validate","width":1080,"height":1080,"type":"image"}'

# Transform
curl -X POST https://www.googleadsagent.ai/api/creative-tools \
  -H "Content-Type: application/json" \
  -d '{"action":"transform","cloudName":"demo","publicId":"sample","channel":"GDN Medium Rectangle","sourceWidth":1080,"sourceHeight":1080}'

# Batch resize
curl -X POST https://www.googleadsagent.ai/api/creative-tools \
  -H "Content-Type: application/json" \
  -d '{"action":"batch","cloudName":"demo","publicId":"sample","package":"GDN Essential","sourceWidth":1080,"sourceHeight":1080}'

# Get specs
curl -X POST https://www.googleadsagent.ai/api/creative-tools \
  -H "Content-Type: application/json" \
  -d '{"action":"specs","category":"gdn"}'
```

### Gemini API Example (Python)

```python
from google import genai
from google.genai import types

client = genai.Client(api_key="YOUR_GEMINI_KEY")
chat = client.chats.create(
    model="gemini-3.8-flash",
    config=types.GenerateContentConfig(tools=tools),
)
response = chat.send_message(
    "I have a 640x600 image. What Google Ads display sizes can I use it for?"
)

# Gemini will call validate_creative_asset with width=640, height=600, type="image", category="gdn"
# Then explain which sizes are compatible and which need resizing
```

## Related Pages

- [[Cloudinary MCP Setup]]
- [[Cowork Instructions]]
- [[Google Ads Creative with Cloudinary MCP]]
