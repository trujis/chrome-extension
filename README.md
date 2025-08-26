# Chrome Extension Boilerplate

A modern boilerplate for building Chrome extensions with TypeScript, Webpack, and Tailwind CSS.

## Features

- **TypeScript** - Type-safe development with full TypeScript support
- **Webpack** - Modern bundling with hot reload and optimization
- **Tailwind CSS** - Utility-first CSS framework for rapid UI development
- **Modern Chrome APIs** - Ready-to-use structure for Manifest V3
- **Development Tools** - Built-in linting, formatting, and development server

## Project Structure

```
├── src/
│   ├── assets/             # CSS files
│   ├── background/         # Background script files
│   ├── content/            # Content script files
│   ├── options/            # Options page (if needed)
│   ├── popup/              # Extension popup UI
│   └── static/             # There is the manifest, icons...
├── dist/                   # Built extension files
├── webpack.config.js       # Webpack configuration
├── tailwind.config.js      # Tailwind CSS configuration
├── tsconfig.json          # TypeScript configuration
```

## Prerequisites

Before you begin, ensure you have the following installed:

- [Node.js](https://nodejs.org/) (version 16 or higher)
- [pnpm](https://pnpm.io/es/) or [yarn](https://yarnpkg.com/)

## Getting Started

1. **Clone the repository**

```bash
git clone git@github.com:trujis/chrome-extension.git

cd chrome-extension
```

2. **Install dependencies**

```bash
pnpm install
```

3. **Start development**

```bash
pnpm run dev
```

4. **Build for production**

```bash
pnpm build
```

## Development

**Available Scripts**

- pnpm run dev - Start development server with hot reload
- pnpm run build - Build the extension for production

**Loading the Extension**

- Build the project using npm run build
- Open Chrome and navigate to chrome://extensions/
- Enable "Developer mode" in the top right corner
- Click "Load unpacked" and select the dist folder
- Your extension should now appear in the extensions list

**Hot Reload**

During development, the extension supports hot reload:

- Changes to popup, options, and content scripts will automatically reload
- Background script changes require manual extension reload in Chrome

## Configuration

**Webpack**

The webpack configuration is located in webpack.config.js. It includes:

- TypeScript compilation
- Tailwind CSS processing
- Asset optimization
- Development server setup

**Tailwind CSS**

Tailwind configuration is in tailwind.config.js. Customize:

- Color schemes
- Typography
- Spacing
- Custom utilities

**TypeScript**

TypeScript settings are in tsconfig.json. The configuration includes:

- Chrome extension type definitions
- Strict type checking
- Modern ES features

**Manifest Configuration**T

Update manifest.json to configure your extension:

```
{
  "manifest_version": 3,
  "name": "Your Extension Name",
  "version": "1.0.0",
  "description": "Your extension description",
  "permissions": [
    "activeTab",
    "storage"
  ],
  "action": {
    "default_popup": "popup.html"
  },
  "background": {
    "service_worker": "service_worker.js"
  },
  "content_scripts": [
    {
      "matches": ["<all_urls>"],
      "js": ["content.js"]
    }
  ]
}
```
