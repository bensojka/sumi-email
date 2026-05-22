# Sumi Email Builder

A Cloudflare Email Builder (similar to Knak) that runs on Cloudflare Workers and Pages.

## Features

- **Block-based Email Editor**: Build emails using draggable blocks
- **Rich Text Editing**: Full rich text editor with formatting options
- **SparkPost Integration**: Send emails directly through SparkPost
- **HTML/JSON Export**: Export your email designs as HTML or JSON
- **Import HTML**: Parse existing HTML email templates into blocks
- **QA Scorecard**: Validate your email designs
- **Responsive Preview**: Preview your emails in different contexts

## Live Demo

https://sumi-email.pages.dev/

## Development

### Prerequisites

- Node.js (v24.16.0 or later)
- npm
- Wrangler CLI

### Installation

```bash
# Install dependencies
npm install
```

### Local Development

```bash
# Start local development server
npm run dev
```

### Deployment

```bash
# Deploy to Cloudflare Pages
npm run deploy
```

### Configuration

#### SparkPost Integration

To configure SparkPost API key (stored as encrypted Cloudflare secret):

```bash
npm run secret:sparkpost
```

To set a default from address:

```bash
npm run secret:from
```

## Project Structure

```
sumi-email/
├── public/
│   └── index.html          # Main application (single-file app with embedded JavaScript)
├── wrangler.toml           # Cloudflare Workers/Pages configuration
├── package.json            # Node.js dependencies and scripts
└── README.md              # This file
```

## Recovery Notes

This project was recovered from Cloudflare Pages after losing access to the original GitLab repository. The source code was downloaded from the live deployment at https://sumi-email.pages.dev/.

## License

MIT
