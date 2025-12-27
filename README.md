# RaptrAI Documentation

Documentation for [RaptrAI](https://github.com/raptrx/raptrai) - The Complete AI Framework for Flutter.

Built with [Mintlify](https://mintlify.com).

## Requirements

- **Node.js 18-24** (Mintlify does not support Node 25+)

If you have Node 25+, use nvm to switch:

```bash
# Install nvm (if not installed)
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.39.0/install.sh | bash

# Install and use Node LTS
nvm install --lts
nvm use --lts
```

## Local Development

```bash
# Install dependencies
npm install

# Start development server
npm run dev
```

The docs will be available at `http://localhost:3000`.

## Build

```bash
npm run build
```

## Deployment

### Vercel (Recommended)

1. Push to GitHub
2. Import repository in Vercel
3. Vercel auto-detects Mintlify and deploys

### Mintlify Cloud

Alternatively, deploy directly via Mintlify:

```bash
npx mintlify deploy
```

## Structure

```
raptraidocs/
├── mint.json           # Mintlify configuration
├── introduction.mdx    # Introduction
├── quickstart.mdx      # Quick start guide
├── installation.mdx    # Installation guide
├── essentials/         # Core concepts
├── components/         # UI components
├── features/           # Features documentation
└── api-reference/      # API documentation
```

## License

MIT
