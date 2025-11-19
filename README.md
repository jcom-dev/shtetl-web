# Shtetl Web

**Purpose:** Admin web application for Zmanim Provider Builder and Shul Administration

## Overview

The Shtetl Web application provides web-based interfaces for rabbinic authorities to build zmanim calculation streams and for synagogue administrators (gaboim) to configure minyan schedules.

## Architecture

- **Framework:** Next.js 16 with App Router
- **Language:** TypeScript 5.x
- **Styling:** TailwindCSS
- **Authentication:** Clerk
- **State Management:** React Context + hooks

## Key Features

### Zmanim Provider Builder

- DSL-based formula editor with autocomplete
- Calendar stream publishing
- Version control and validation
- Halachic calculation methodologies

### Shul Administration

- Minyan tree configuration
- Schedule rule builder with coverage validation
- PDF timetable generation
- Primitive management

## Directory Structure

```
shtetl-web/
├── src/
│   ├── features/                    # Feature-based modules
│   │   ├── zmanim-builder/          # Zmanim Provider Builder UI
│   │   └── shul-admin/              # Shul Admin UI
│   ├── shared/                      # Shared code
│   │   ├── components/              # Reusable components
│   │   ├── hooks/                   # Custom React hooks
│   │   └── api/                     # API client code
│   └── lib/                         # Utilities
├── app/                             # Next.js App Router
│   ├── layout.tsx                   # Root layout
│   ├── page.tsx                     # Home page
│   ├── zmanim-builder/              # Zmanim builder routes
│   └── shul-admin/                  # Shul admin routes
├── public/                          # Static assets
├── next.config.ts                   # Next.js configuration
├── tsconfig.json                    # TypeScript configuration
├── tailwind.config.ts               # TailwindCSS configuration
└── package.json                     # Dependencies
```

## Getting Started

### Prerequisites

- Node.js 24.x LTS
- npm

### Installation

```bash
# Install dependencies
npm install
```

### Running Locally

```bash
# Development server
npm run dev
```

Open [http://localhost:3000](http://localhost:3000) with your browser.

### Building for Production

```bash
# Create optimized production build
npm run build

# Run production server
npm start
```

## Development

### Adding a New Feature

1. Create feature directory in `src/features/your-feature/`
2. Add components, hooks, and API clients
3. Create routes in `app/your-feature/`
4. Import sh ared components from `src/shared/`

### Formula Input Component

Both DSLs (Zmanim and Minyan Scheduling) use the shared formula input component with autocomplete:

- Location: `src/shared/components/FormulaInput.tsx` (to be created in Story 1.7)
- Uses: Downshift for autocomplete + @floating-ui/react for positioning
- Each feature provides custom suggestion providers

## Deployment

Deploys to AWS S3 + CloudFront via CI/CD (Story 1.10).

## API Integration

The web app consumes:

- **Zmanim Service** (gRPC via HTTP/2) - Calendar streams
- **Shul Service** (REST) - Shul management, minyan scheduling, PDF generation

Type generation from OpenAPI specs (Story 1.3):

```bash
npm run generate-types
```

## Related Documentation

- [Architecture](../../docs/architecture.md)
- [Epics & Stories](../../docs/epics.md)

## License

See [LICENSE](./LICENSE) file.
