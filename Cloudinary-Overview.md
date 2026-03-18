# Cloudinary Integration Overview

Creative Asset Validator uses Cloudinary as its core media processing engine. Every resize, transform, and delivery operation leverages Cloudinary's infrastructure.

## How Cloudinary Powers the Platform

### 1. Asset Upload & Storage

Assets are uploaded to Cloudinary via unsigned upload with preset `cav_unsigned`:

```
POST https://api.cloudinary.com/v1_1/{cloudName}/image/upload
```

- Supports image, video, and raw file types
- Auto-detects resource type from MIME
- Base64 upload for AI-generated content
- Returns public_id, secure_url, dimensions, format

### 2. Image Transformation (URL-Based)

All image resizing happens via Cloudinary URL transformations — no server-side processing required:

```
https://res.cloudinary.com/{cloud}/image/upload/w_{width},h_{height},c_{crop},g_{gravity},f_auto,q_auto/{public_id}
```

**Crop Modes Used:**
| Mode | Usage |
|------|-------|
| `c_fill` | Fill target dimensions, crop excess (default for ads) |
| `c_pad` | Pad to target dimensions with background |
| `c_fit` | Fit within dimensions, maintain aspect ratio |
| `c_limit` | Like fit, but only shrink (never upscale) |
| `c_scale` | Force exact dimensions |

**Gravity Options:**
| Gravity | Usage |
|---------|-------|
| `g_auto` | AI-detected focal point (recommended) |
| `g_auto:faces` | Focus on detected faces |
| `g_center` | Center crop |
| `g_north`, `g_south`, etc. | Compass-based positioning |

### 3. AI Generative Fill

The key differentiator — extends images to new aspect ratios with AI-generated content:

```
https://res.cloudinary.com/{cloud}/image/upload/w_{w},h_{h},c_pad,g_{gravity},b_gen_fill,q_auto:best,f_auto/{public_id}
```

**How it works:**
1. Original image is positioned within the target dimensions
2. Cloudinary's AI generates matching content to fill empty space
3. Result is a seamless extended image (not a cropped one)

**Fallback chain:**
1. `b_gen_fill` (AI generative fill)
2. `b_blurred` (blurred background extension)
3. `b_auto` (auto-detected background color)

### 4. Video Transformation

Video resize and processing via URL transforms:

```
https://res.cloudinary.com/{cloud}/video/upload/w_{w},h_{h},c_{crop},g_{gravity},so_{start},eo_{end},q_auto/{public_id}
```

**Video-specific parameters:**
| Parameter | Description |
|-----------|-------------|
| `so_` | Start offset (seconds) |
| `eo_` | End offset (seconds) |
| `du_` | Duration |
| `ar_` | Aspect ratio |

**Video effects:** `e_accelerate`, `e_reverse`, `e_boomerang`

### 5. Video Frame Extraction

Extract frames from videos for analysis:

```
https://res.cloudinary.com/{cloud}/video/fetch/w_1280,h_720,c_limit,so_{timestamp}/{encoded_video_url}.jpg
```

Used by the Video Intelligence Engine to capture frames at specific timestamps for AI analysis.

### 6. AI Analysis Features

Cloudinary's AI add-ons are leveraged for:

| Feature | Cloudinary API |
|---------|---------------|
| Auto-tagging | `fl_getinfo` with auto-tagging add-on |
| OCR | `image/analyze` with `ocr: adv_ocr` |
| Object detection | Content-aware analysis |
| Face detection | `g_auto:faces` |
| Background removal | `e_background_removal` |
| Content moderation | Safety checks via analysis API |

## Credential Management

### Bring Your Own Key (BYOK)

Users provide their own Cloudinary credentials:

1. **Settings UI** → Enter Cloud Name, API Key, API Secret
2. **Stored in** → Encrypted localStorage (`cav_user_cloudinary`)
3. **Shared keys** → Admin can share org credentials via Supabase

### Credential Resolution Order

1. User-specific credentials (BYOK)
2. Shared organization credentials
3. Platform default credentials (if configured)

## Cloudinary Usage in Each Feature

| Feature | Cloudinary Operations |
|---------|-----------------------|
| **Upload** | `upload` (unsigned preset) |
| **Validate** | Dimension check (client-side from upload response) |
| **AI Fix / Resize** | `c_pad,b_gen_fill` or `c_fill,g_auto` URL transforms |
| **Brand Kit** | `c_fill`, `c_pad`, `c_fit` for 100+ format variations |
| **Video Resize** | Video URL transforms with crop/gravity/duration |
| **Frame Extraction** | `video/fetch` with timestamp offset |
| **AI Analysis** | Auto-tagging, OCR, content analysis add-ons |
| **AI Studio** | Upload + transform for generated images |

## Related Pages

- [[Cloudinary MCP Setup]] — Using the official Cloudinary MCP servers
- [[Transformation Reference]] — Complete parameter reference
- [[BYOK Configuration]] — Setting up your own Cloudinary account
