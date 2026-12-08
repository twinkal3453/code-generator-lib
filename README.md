# code-generator-library

[![npm version](https://img.shields.io/npm/v/code-generator-library.svg)](https://www.npmjs.com/package/code-generator-library)
[![license](https://img.shields.io/npm/l/code-generator-library.svg)](https://github.com/twinkal3453/code-generator-lib/blob/main/LICENSE)
[![zero dependencies](https://img.shields.io/badge/dependencies-0-brightgreen.svg)](https://www.npmjs.com/package/code-generator-library)
[![TypeScript](https://img.shields.io/badge/TypeScript-Ready-blue.svg)](https://www.npmjs.com/package/code-generator-library)
[![Live Demo](https://img.shields.io/badge/Live%20Demo-Code%20Studio-8a2be2.svg?style=flat&logo=vercel)](https://codestudio-kappa.vercel.app/)

> **Ultra-fast, 100% Zero-Dependency QR Code & Code 128 Barcode Generator for JavaScript & TypeScript.**  
> Effortlessly generate high-resolution QR codes and barcodes as **SVG strings** or **Base64 Data URIs** in both **Node.js** and **Browser** environments out of the box.

---

## 🌐 Live Interactive Demo

Try out the library live without installing anything! Visit the interactive playground to generate, customize, test, and export QR codes and barcodes directly in your browser:

👉 **[https://codestudio-kappa.vercel.app/](https://codestudio-kappa.vercel.app/)**

- 🔲 **QR Code Generator**: Test custom error correction levels (`L`, `M`, `Q`, `H`), dimensions, quiet zone margins, and foreground/background colors with live visual preview.
- 📊 **Code 128 Barcode Generator**: Validate ASCII characters, tune bar heights and scale multipliers in real time.
- 💾 **Instant Exports**: Download as vector SVG, high-resolution PNG, copy SVG markup, or print labels directly.

---

## ⚡ Features

- 🚀 **100% Zero Dependencies**: Lightweight, secure, and blazingly fast. No heavy native canvas or native binary dependencies.
- 🌐 **Interactive Web Playground**: Generate and test codes live at [codestudio-kappa.vercel.app](https://codestudio-kappa.vercel.app/).
- 📦 **Universal / Cross-Platform**: Runs seamlessly in **Node.js**, **Browsers**, **React**, **Next.js**, **Vue**, **Angular**, **Svelte**, and **React Native**.
- 🔲 **QR Code Generator**: Choose classic, rounded, gradient, logo, or minimal styles with custom error correction levels (`L`, `M`, `Q`, `H`), colors, sizes, and margins.
- 🌈 **Gradient Shades & Logos**: Customize gradient start/end colors and direction, or embed a centered logo with high error correction.
- 📊 **Code 128 Barcode Generator**: Generates crisp, standard Code 128 (Set B) barcodes for inventory, logistics, labels, and products.
- 🎨 **Multiple Output Formats**: Output directly as **Base64 SVG Data URIs** (perfect for `<img src="...">`) or raw **SVG strings**.
- 📘 **First-Class TypeScript Support**: Full type definitions built right into the package.

---

## 📥 Installation

Install via npm, yarn, or pnpm:

```bash
# npm
npm install code-generator-library

# yarn
yarn add code-generator-library

# pnpm
pnpm add code-generator-library
```

To update an existing installation to the latest release:

```bash
npm install code-generator-library@latest
```

Version **1.1.0** adds rounded, gradient, logo, and minimal QR styles. The default
remains `classic`, so existing calls to `generateQR` keep the same appearance.

---

## 🚀 Quick Start & Usage

Supports both **ES Modules (`import`)** and **CommonJS (`require`)**.

### 1. Generating QR Codes (`generateQR`)

Generate QR Code Data URIs for instant rendering in `<img>` tags or get pure SVG markup:

```typescript
import { generateQR } from 'code-generator-library';

async function generateQRCodeExample() {
  // Option A: Generate as Base64 SVG Data URI (Default)
  const qrDataUri = await generateQR('https://github.com/twinkal3453/code-generator-lib');
  // Result: "data:image/svg+xml;base64,PHN2ZyB4bWxucz0..."

  // Option B: Generate as a raw SVG string with custom colors & margin
  const qrSvg = await generateQR('https://example.com', {
    type: 'svg',
    width: 250,
    margin: 2,
    errorCorrectionLevel: 'H',
    color: {
      dark: '#1e293b',  // QR Modules color
      light: '#ffffff'  // Background color
    }
  });
}
```

#### Render in React / Next.js:
```tsx
import React, { useEffect, useState } from 'react';
import { generateQR } from 'code-generator-library';

export function QRCodeComponent({ url }: { url: string }) {
  const [src, setSrc] = useState('');

  useEffect(() => {
    generateQR(url).then(setSrc);
  }, [url]);

  return <img src={src} alt="Generated QR Code" />;
}
```

### QR styles

Choose `classic` (the default), `rounded`, `gradient`, `logo`, or `minimal` using `options.style`.
All styles support both SVG strings and Base64 SVG data URLs, with no runtime dependencies.

```typescript
// Rounded modules with square finder patterns.
const rounded = await generateQR('https://example.com', {
  style: 'rounded',
  type: 'svg'
});

// A diagonal gradient across the QR grid.
const gradient = await generateQR('https://example.com', {
  style: 'gradient',
  gradient: { start: '#4338ca', end: '#0f766e', angle: 45 }
});

// A centered logo. Use your own PNG, JPEG, or WebP image data URL.
const logo = await generateQR('https://example.com', {
  style: 'logo',
  logo: { src: logoDataUrl, size: 0.18, padding: 0.5 }
});

// Circular modules with square finder patterns and the standard quiet zone.
const minimal = await generateQR('https://example.com', {
  style: 'minimal',
  color: { dark: '#1e293b', light: '#ffffff' }
});
```

Gradient defaults are `#4338ca` → `#0f766e` at 45°. Angles range from 0 to 360:
0° runs left to right and 90° runs top to bottom. Gradient colors replace `color.dark`;
`color.light` still controls the background.

Logo QR codes default to error correction `H` and require `H` if you set the level explicitly.
`logo.src` accepts an HTTPS image URL or a Base64 PNG/JPEG/WebP data URL. The library
does not fetch remote images; embedding image data makes the result self-contained.
Remote images may not display when the resulting SVG is used as an `<img>` source.
Logo size ranges from 0.1 to 0.2 of the QR grid width; padding ranges from 0 to 1 module.

Use dark foreground colors on a light, opaque background and keep the default four-module
margin for reliable scanning. Check your final design with a scanner, especially when
using custom colors, small output sizes, or logos.

Run `npm run build` and `node demo.mjs` to generate `qr-styles-demo.svg`, a side-by-side
preview of all five styles. For longer payloads, increase `width` (for example, to 600)
to leave enough pixels per module.

---

### 2. Generating Barcodes (`generateBarcode`)

Generate Code 128 Barcodes instantly:

```typescript
import { generateBarcode } from 'code-generator-library';

async function generateBarcodeExample() {
  // Option A: Generate Code 128 Barcode as Base64 Data URI
  const barcodeDataUri = await generateBarcode('PACKAGE-98765');
  // Result: "data:image/svg+xml;base64,PHN2ZyB4..."

  // Option B: Generate Code 128 Barcode as raw SVG string
  const barcodeSvg = await generateBarcode('1234567890', {
    type: 'svg',
    height: 70,
    scale: 3
  });
}
```

#### Render in Express / Node.js Server:
```javascript
const express = require('express');
const { generateBarcode, generateQR } = require('code-generator-library');

const app = express();

app.get('/api/barcode', async (req, res) => {
  const text = req.query.text || '123456789';
  const svg = await generateBarcode(text, { type: 'svg' });
  res.setHeader('Content-Type', 'image/svg+xml');
  res.send(svg);
});
```

---

## 📖 API Reference

### `generateQR(text, options?)`

| Option | Type | Default | Description |
| :--- | :--- | :--- | :--- |
| `text` | `string` | **Required** | Text, URL, or data payload to encode into the QR code. |
| `options.type` | `'dataUrl' \| 'svg'` | `'dataUrl'` | `'dataUrl'` returns Base64 Data URI, `'svg'` returns raw SVG string. |
| `options.style` | `'classic' \| 'rounded' \| 'gradient' \| 'logo' \| 'minimal'` | `'classic'` | QR appearance. |
| `options.gradient.start` | `string` | `'#4338ca'` | Starting color for the gradient style. |
| `options.gradient.end` | `string` | `'#0f766e'` | Ending color for the gradient style. |
| `options.gradient.angle` | `number` | `45` | Gradient direction in degrees, from 0 to 360. |
| `options.logo.src` | `string` | Required for logo style | HTTPS URL or Base64 PNG/JPEG/WebP data URL. |
| `options.logo.size` | `number` | `0.18` | Logo width relative to the QR grid, from 0.1 to 0.2. |
| `options.logo.padding` | `number` | `0.5` | Padding around the logo in modules, from 0 to 1. |
| `options.width` | `number` | `200` | Width and height dimension in pixels. |
| `options.margin` | `number` | `4` | Quiet zone margin blocks around the QR code. |
| `options.errorCorrectionLevel` | `'L' \| 'M' \| 'Q' \| 'H'` | `'M'` (`'H'` for logo) | Error correction recovery level (`L` ~7%, `M` ~15%, `Q` ~25%, `H` ~30%). Logo style requires `'H'`. |
| `options.color.dark` | `string` | `'#000000'` | Hex/RGB color string for the dark blocks. |
| `options.color.light` | `string` | `'#ffffff'` | Hex/RGB color string for the background. |

### `generateBarcode(text, options?)`

| Option | Type | Default | Description |
| :--- | :--- | :--- | :--- |
| `text` | `string` | **Required** | ASCII text string (Code 128 Set B format) to encode. |
| `options.type` | `'dataUrl' \| 'svg'` | `'dataUrl'` | `'dataUrl'` returns Base64 Data URI, `'svg'` returns raw SVG string. |
| `options.height` | `number` | `50` | Height of barcode bars in pixels. |
| `options.scale` | `number` | `2` | Barcode width scale multiplier. |

---

## 🌐 Compatibility & Keywords

- **Live Playground**: [https://codestudio-kappa.vercel.app/](https://codestudio-kappa.vercel.app/)
- **Frameworks**: React, Next.js, Vue, Nuxt, Angular, Svelte, Express, Fastify, NestJS, Vite, Webpack.
- **Environments**: Node.js, Deno, Bun, Cloudflare Workers, Vercel Edge Functions, Browser JS.
- **Search Keywords**: qr code generator, barcode generator, code 128 barcode, svg qr code, base64 qr code, javascript qr code library, typescript barcode library, zero dependency qr code, zero dependency barcode generator.

---

## 📄 License

[ISC](https://github.com/twinkal3453/code-generator-lib/blob/main/LICENSE) © [Twinkal K Raj](https://github.com/twinkal3453)
