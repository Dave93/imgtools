# ImgTools — Free Online Image Processing Tools

[![Live](https://img.shields.io/badge/Live-imgtools.davrapps.dev-blue)](https://imgtools.davrapps.dev)
[![License](https://img.shields.io/badge/License-MIT-green)](LICENSE)

**7 free browser-based image tools.** Compress, resize, crop, rotate, convert, watermark, and remove backgrounds. No signup, fast processing.

🔗 **Try it:** [imgtools.davrapps.dev](https://imgtools.davrapps.dev)

## Tools

| Tool | Description | Link |
|------|-------------|------|
| **Compress** | MozJPEG compression — up to 80% size reduction with minimal quality loss | [Open](https://imgtools.davrapps.dev/en/compress) |
| **Resize** | Custom dimensions + social media presets (Instagram, Twitter, Facebook, LinkedIn) | [Open](https://imgtools.davrapps.dev/en/resize) |
| **Crop** | Aspect ratio presets (16:9, 4:3, 1:1, etc.) or custom crop area | [Open](https://imgtools.davrapps.dev/en/crop) |
| **Rotate & Flip** | Any angle rotation + horizontal/vertical flip | [Open](https://imgtools.davrapps.dev/en/rotate) |
| **Convert** | Between JPEG, PNG, WebP, AVIF, GIF, TIFF formats | [Open](https://imgtools.davrapps.dev/en/convert) |
| **Watermark** | Text overlay with customizable position, font size, and opacity | [Open](https://imgtools.davrapps.dev/en/watermark) |
| **Remove Background** | AI-powered background removal | [Open](https://imgtools.davrapps.dev/en/remove-bg) |

## Why ImgTools?

- **Server-Side Processing** — Heavy image operations use Sharp (libvips) for professional-quality results.
- **No Signup Required** — Start using immediately.
- **No Ads** — Clean, fast interface.
- **Dark Mode** — Automatic theme detection.
- **Batch Ready** — Pro users can process multiple images at once.
- **Multiple Formats** — JPEG, PNG, WebP, AVIF, GIF, TIFF support.

## Tech Stack

- **Frontend:** Next.js 16 + React 19
- **Backend:** Elysia.js (Bun runtime)
- **Image Processing:** Sharp (libvips)
- **UI:** shadcn/ui + Tailwind CSS v4
- **Auth:** Better Auth
- **Database:** PostgreSQL + Drizzle ORM

## Free vs Pro

| Feature | Free | Pro ($3/mo) |
|---------|------|-------------|
| All 7 tools | ✅ | ✅ |
| Operations per day | 5 | Unlimited |
| Batch processing | ❌ | ✅ |
| Max file size | 5 MB | 25 MB |

## Part of DavrApps

ImgTools is part of the [DavrApps](https://davrapps.dev) tool ecosystem:
- **[ImgTools](https://imgtools.davrapps.dev)** — Image processing tools (this repo)
- **[DevTools](https://devtools.davrapps.dev)** — Developer utilities
- **[Picefy](https://picefy.davrapps.dev)** — Photo editor

## License

MIT
