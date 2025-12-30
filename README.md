# 10xdev

A modern, opinionated starter template for building fast, accessible, and AI-friendly web applications.

## Tech Stack

- **Astro v5.5.5** - Modern web framework for building fast, content-focused websites
- **React v19.0.0** - UI library for building interactive components
- **TypeScript v5** - Type-safe JavaScript
- **Tailwind CSS v4.0.17** - Utility-first CSS framework

## Prerequisites

- Node.js v22.14.0 (as specified in `.nvmrc`)
- npm (comes with Node.js)

## Getting Started

1. Install dependencies:

```bash
npm install
```

2. Run the development server:

```bash
npm run dev
```

3. Build for production:

```bash
npm run build
```

## Available Scripts

- `npm run dev` - Start development server
- `npm run build` - Build for production
- `npm run preview` - Preview production build
- `npm run lint` - Run ESLint
- `npm run lint:fix` - Fix ESLint issues

## Project Structure

```
.
├── src/
│   ├── layouts/    # Astro layouts
│   ├── pages/      # Astro pages
│   │   └── api/    # API endpoints
│   ├── components/ # UI components (Astro & React)
│   ├── assets/     # Static assets
│   └── styles/     # Global styles
├── public/         # Public assets
└── ...
```

## AI Development Support

This project is configured with AI development tools to enhance the development experience.

### Cursor IDE

The project includes AI rules in `.cursor/rules/` directory.

### GitHub Copilot

AI instructions for GitHub Copilot are available in `.github/copilot-instructions.md`

### Windsurf

The `.windsurfrules` file contains AI configuration for Windsurf.

## License

MIT

