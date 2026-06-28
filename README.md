[Image Converter API](https://apify.com/parseforge/image-converter-api?fpr=data)

![ParseForge Banner](https://images.apifyusercontent.com/RHzPvdHJ2joNXJHSWjeziGDTOTaycOsfmbNq9q8ZVRM/w:1800/cb:1/aHR0cHM6Ly9yYXcuZ2l0aHVidXNlcmNvbnRlbnQuY29tL1BhcnNlRm9yZ2UvYXBpZnktYXNzZXRzL21haW4vYmFubmVyLmpwZw.webp)

# 🖼️ Image Converter API

> 🚀 Batch convert images between PNG, JPG, WEBP, AVIF, and SVG. Adjust quality, aspect ratio, and SVG vectorization color. No design software needed.

> 🕒 Last updated: 2026-04-17

The Image Converter API transforms images between five output formats: JPEG, PNG, WEBP, AVIF, and SVG. Upload image URLs, pick a target format, set compression quality and aspect ratio, and the Actor converts everything in one run. SVG output traces raster images into scalable vector graphics, which is ideal for logos and icons.

Designers, developers, e-commerce teams, and content managers use this to skip repetitive manual conversions. Instead of opening each file in Photoshop or running CLI tools, you paste URLs, click Start, and download the results. Batch processing means 50 images take barely longer than one.

| Target | Image format conversion (raster and vector) |
| --- | --- |
| Use Cases | Web image optimization, SVG vectorization, batch format conversion, aspect ratio adjustment |

---

## 📋 What it does

- 🔄 **Multi-format output.** Convert to JPEG, PNG, WEBP, AVIF, or SVG from any common input format.
- 🎨 **SVG vectorization.** Trace raster images into scalable vector graphics with configurable path color.
- 📏 **Aspect ratio control.** Crop to 16:9, 4:3, 1:1, 3:2, 21:9, or keep the original proportions.
- 🎚️ **Quality levels.** Choose lossless, maximum, high, medium, or low compression for each run.
- 📦 **Batch processing.** Convert multiple images in a single run with consistent settings.

Each output record includes the converted image URL (in the Key-Value Store), original and converted file sizes, output format, and processing time.

> 💡 **Why it matters:** Converting images one by one in a graphics editor takes minutes per file. This Actor handles batches with consistent settings in seconds, freeing up your team for actual design work.

---

## 🎬 Full Demo

*🚧 Coming soon: a 3-minute walkthrough showing how to go from sign-up to a downloaded dataset.*

---

## ⚙️ Input

| Input | Type | Default | Behavior |
| --- | --- | --- | --- |
| `imageFiles` | array | `[]` | Image URLs to convert. Supports JPEG, PNG, WEBP, GIF, AVIF, TIFF, and SVG inputs. |
| `outputFormat` | string | `"svg"` | Target format: jpeg, jpg, png, webp, avif, or svg. |
| `aspectRatio` | string | `"original"` | Quick aspect ratio: original, 16:9, 4:3, 1:1, 3:2, or 21:9. |
| `svgColor` | string | `"black"` | Path color for SVG output. Accepts "black", "white", or hex codes like "#FF5733". |
| `quality` | string | `"lossless"` | Compression quality: lossless, maximum, high, medium, or low. |

**Example: Convert PNGs to WEBP with high quality.**

```
{
    "imageFiles": [
        {"url": "https://example.com/photo1.png"},
        {"url": "https://example.com/photo2.png"}
    ],
    "outputFormat": "webp",
    "quality": "high"
}
```

**Example: Vectorize a logo to SVG with custom color.**

```
{
    "imageFiles": [
        {"url": "https://cdn.pixabay.com/photo/2021/12/06/13/45/meta-6850393_1280.png"}
    ],
    "outputFormat": "svg",
    "svgColor": "#FF5733"
}
```

> ⚠️ **Good to Know:** SVG vectorization works best on logos, icons, and simple graphics. Complex photographs produce large SVG files. For photos, WEBP or AVIF give much better file size reduction.

---

## 📊 Output

Each record contains **8+ fields**. Download as CSV, Excel, JSON, or XML.

### 🧾 Schema

| Field | Type | Example |
| --- | --- | --- |
| 🖼️ `originalImageUrl` | string | `"https://example.com/photo1.png"` |
| 🔗 `convertedImageUrl` | string | `"https://api.apify.com/v2/key-value-stores/..."` |
| 📦 `outputFormat` | string | `"webp"` |
| 📐 `originalWidth` | number | `1280` |
| 📐 `originalHeight` | number | `720` |
| 📏 `originalSize` | number | `1250000` |
| 📏 `convertedSize` | number | `420000` |
| 🎚️ `quality` | string | `"high"` |
| ⏱️ `processingTimeMs` | number | `650` |

### 📦 Sample records

 
 
 

---

## ✨ Why choose this Actor

|  | Capability |
| --- | --- |
| 🔄 | **5 output formats.** JPEG, PNG, WEBP, AVIF, and SVG in one tool. |
| 🎨 | **SVG vectorization.** Trace raster images to scalable vectors with custom color. |
| 🎚️ | **5 quality presets.** From lossless to low compression, pick what fits your use case. |
| 📏 | **6 aspect ratios.** Original, 16:9, 4:3, 1:1, 3:2, and 21:9 built in. |
| 📦 | **Batch processing.** Convert dozens of images in one run with consistent settings. |
| ⚡ | **Sub-second per image.** Most raster conversions finish in under a second. |
| 🚫 | **No software needed.** No Photoshop, GIMP, or command-line tools required. |

> AVIF can reduce file sizes by 50-80% compared to JPEG at similar visual quality, making it one of the most efficient web image formats available today.

---

## 📈 How it compares to alternatives

| Approach | Cost | Coverage | Refresh | Setup |
| --- | --- | --- | --- | --- |
| **⭐ Image Converter API** *(this Actor)* | $5 free credit, then pay-per-use | 5 output formats + SVG vectorize | **Live per run** | ⚡ 2 min |
| Desktop graphics editors | $0-22/month | Many formats | Manual per file | 🕐 Install + learn |
| Online converters | Free | 2-3 formats | Per upload | 🕐 5 min/file |
| CLI tools (ImageMagick, ffmpeg) | Free | Many formats | Scripted | 🔧 1-2 hours setup |

Pick this Actor when you want batch conversion across modern formats (including AVIF and SVG) without installing or scripting anything.

---

## 🚀 How to use

1. 📝 **Sign up.** [Create a free account with $5 credit](https://console.apify.com/sign-up?fpr=vmoqkp) (takes 2 minutes).
2. 🌐 **Open the Actor.** Go to the Image Converter API page on the Apify Store.
3. 🎯 **Set input.** Add image URLs, choose output format, quality level, and aspect ratio.
4. 🚀 **Run it.** Click **Start** and let the Actor convert your images.
5. 📥 **Download.** Grab converted images from the **Key-Value Store** tab.

> ⏱️ Total time from signup to converted images: **3-5 minutes.** No coding required.

---

## 💼 Business use cases

| ### 🌐 Web Performance     - Convert all site images to WEBP or AVIF for faster loads - Generate multiple format variants for browser compatibility - Batch optimize images before deploying a new site - Compress hero banners and product photos | ### 🛒 E-commerce     - Standardize product images to one format and aspect ratio - Convert catalogs to WEBP for mobile-first stores - Vectorize brand logos to SVG for crisp display at any size - Batch process seasonal inventory photo uploads |
| --- | --- |
| ### 🎨 Design and Branding     - Vectorize raster logos for print and signage - Export design assets in multiple web-ready formats - Convert between print (TIFF) and web (WEBP) formats - Standardize image dimensions with aspect ratio presets | ### 🤖 Automation Pipelines     - Feed converted images into downstream workflows via webhooks - Schedule weekly batch conversions for content updates - Integrate with CMS systems through the Apify API - Build image processing steps into Make or Zapier automations |

---

---

## 🌟 Beyond business use cases

Data like this powers more than commercial workflows. The same structured records support research, education, civic projects, and personal initiatives.

| ### 🎓 Research and academia     - Empirical datasets for papers, thesis work, and coursework - Longitudinal studies tracking changes across snapshots - Reproducible research with cited, versioned data pulls - Classroom exercises on data analysis and ethical scraping | ### 🎨 Personal and creative     - Side projects, portfolio demos, and indie app launches - Data visualizations, dashboards, and infographics - Content research for bloggers, YouTubers, and podcasters - Hobbyist collections and personal trackers |
| --- | --- |
| ### 🤝 Non-profit and civic     - Transparency reporting and accountability projects - Advocacy campaigns backed by public-interest data - Community-run databases for local issues - Investigative journalism on public records | ### 🧪 Experimentation     - Prototype AI and machine-learning pipelines with real data - Validate product-market hypotheses before engineering spend - Train small domain-specific models on niche corpora - Test dashboard concepts with live input |

## 🤖 Ask an AI assistant about this scraper

Open a ready-to-send prompt about this ParseForge actor in the AI of your choice:

- 💬 [**ChatGPT**](https://chat.openai.com/?q=How%20do%20I%20use%20the%20Image%20Converter%20API%20by%20ParseForge%20on%20Apify%3F%20Show%20me%20input%20examples%2C%20output%20fields%2C%20common%20use%20cases%2C%20and%20how%20to%20integrate%20it%20into%20a%20workflow.)
- 🧠 [**Claude**](https://claude.ai/new?q=How%20do%20I%20use%20the%20Image%20Converter%20API%20by%20ParseForge%20on%20Apify%3F%20Show%20me%20input%20examples%2C%20output%20fields%2C%20common%20use%20cases%2C%20and%20how%20to%20integrate%20it%20into%20a%20workflow.)
- 🔍 [**Perplexity**](https://perplexity.ai/search?q=How%20do%20I%20use%20the%20Image%20Converter%20API%20by%20ParseForge%20on%20Apify%3F%20Show%20me%20input%20examples%2C%20output%20fields%2C%20common%20use%20cases%2C%20and%20how%20to%20integrate%20it%20into%20a%20workflow.)
- 🅒 [**Copilot**](https://copilot.microsoft.com/?q=How%20do%20I%20use%20the%20Image%20Converter%20API%20by%20ParseForge%20on%20Apify%3F%20Show%20me%20input%20examples%2C%20output%20fields%2C%20common%20use%20cases%2C%20and%20how%20to%20integrate%20it%20into%20a%20workflow.)

## ❓ Frequently Asked Questions

### 💳 Do I need a paid Apify plan to run this actor?

No. You can start right now on the free Apify plan, which includes **$5 in free monthly credit**. That is enough to run this actor several times and explore the output before committing to anything. Paid plans unlock higher limits, more concurrent runs, and larger datasets. [Create a free Apify account here](https://console.apify.com/sign-up?fpr=vmoqkp) to get started.

### 🚨 What happens if my run fails or returns no results?

Failed runs are not charged. If the source site changes, proxies get rate-limited, or a specific input matches nothing, re-run the actor or open our [contact form](https://tally.so/r/BzdKgA) and we will investigate. You can also check the run log in the Apify console to see why the run stopped.

### 📏 How many items can I scrape per run?

Free users are limited to **10 items per run** so you can preview the output and confirm the actor works for your use case. Paid users can raise `maxItems` up to **1,000,000** per run. [Upgrade here](https://console.apify.com/sign-up?fpr=vmoqkp) if you need full scale.

### 🕒 How fresh is the data?

Every run fetches live data at the moment of execution. There is no cache or delay: the records you get reflect what the source returned at that moment. Schedule the actor to maintain a rolling snapshot of the data you need.

### 🧑‍💻 Can I call this actor from my own code?

Yes. Apify exposes every actor as a REST endpoint and ships first-class SDKs for [Node.js](https://docs.apify.com/sdk/js) and [Python](https://docs.apify.com/sdk/python). You can start a run, read the dataset, and handle webhooks from your own app in a few lines. All you need is your Apify API token.

### 📤 How do I export the data?

Every Apify dataset can be downloaded in one click from the console as CSV, JSON, JSONL, Excel, HTML, XML, or RSS. You can also pull results programmatically via the [Apify API](https://docs.apify.com/api/v2) or stream them into BigQuery, S3, and other destinations through built-in integrations.

### 📅 Can I schedule the actor to run automatically?

Yes. Use the Apify scheduler to run the actor on any cadence, from hourly to monthly. Results are saved to your dataset and can be delivered to webhooks, email, Slack, cloud storage, or automation tools such as Zapier and Make.

---

## 🔌 Automating Image Converter API

Control the converter programmatically for scheduled runs and pipeline integrations:

- 🟢 **Node.js.** Install the `apify-client` NPM package.
- 🐍 **Python.** Use the `apify-client` PyPI package.
- 📚 See the [Apify API documentation](https://docs.apify.com/api/v2) for full details.

The [Apify Schedules feature](https://docs.apify.com/platform/schedules) lets you trigger this Actor on any cron interval. Schedule weekly runs to optimize new product images or content uploads automatically.

## 🔌 Integrate with any app

Image Converter API connects to any cloud service via [Apify integrations](https://apify.com/integrations):

- [**Make**](https://docs.apify.com/platform/integrations/make) - Automate multi-step workflows
- [**Zapier**](https://docs.apify.com/platform/integrations/zapier) - Connect with 5,000+ apps
- [**Slack**](https://docs.apify.com/platform/integrations/slack) - Get run notifications
- [**Airbyte**](https://docs.apify.com/platform/integrations/airbyte) - Pipe data into your warehouse
- [**GitHub**](https://docs.apify.com/platform/integrations/github) - Trigger runs from commits
- [**Google Drive**](https://docs.apify.com/platform/integrations/drive) - Export datasets straight to Sheets

You can also use webhooks to trigger downstream actions when a run finishes.

---

## 🔗 Recommended Actors

- [**🎥 Auto Video Thumbnail Generator**](https://apify.com/parseforge/auto-video-thumbnail-generator) - Generate video thumbnails automatically
- [**🍔 Restaurant Photo Enhancer**](https://apify.com/parseforge/restaurant-photo-enhancer) - Enhance food photography with AI
- [**🔗 MultiSite URL Shortener**](https://apify.com/parseforge/multisite-url-shortener) - Generate short links across multiple services
- [**📄 Markdown to PDF MCP Server**](https://apify.com/parseforge/markdown-to-pdf-mcp) - Convert Markdown documents to PDF
- [**🧠 HTML to JSON Smart Parser**](https://apify.com/parseforge/html-to-json-smart-parser) - Parse HTML pages into structured JSON

> 💡 **Pro Tip:** browse the complete [ParseForge collection](https://apify.com/parseforge) for more data scrapers and tools.

---

**🆘 Need Help?** [**Open our contact form**](https://tally.so/r/BzdKgA) to request a new scraper, propose a custom data project, or report an issue.

---

> **⚠️ Disclaimer:** this Actor is an independent tool and is not affiliated with, endorsed by, or sponsored by any image format standards body. All trademarks mentioned are the property of their respective owners.