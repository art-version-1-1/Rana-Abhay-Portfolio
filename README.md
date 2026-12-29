# Rana Abhay Kumar Portfolio

Modern monochrome portfolio website for Rana Abhay Kumar, an AI Engineer and Web Developer.

The site presents Rana's profile, education, projects, skills, certifications, strengths, and contact links through a responsive single-page experience.

## Features

- Responsive portfolio layout for desktop and mobile
- Floating navigation with active-section tracking
- Smooth reveal, hover, and project-card transitions
- Project list with expandable details and repository links
- Copy-to-clipboard email action
- GitHub and LinkedIn profile links
- Reduced-motion support for users who prefer less animation

## Tech stack

- React
- TypeScript
- Vite
- React Query
- Lucide React
- Express 5
- OpenAPI, Orval, and generated Zod/API client types

## Project structure

```text
artifacts/
  rana-portfolio/       React/Vite portfolio frontend
  api-server/            Express API server
lib/
  api-spec/              OpenAPI source and code generation
  api-client-react/      Generated React API client
  api-zod/               Generated request/response schemas
  db/                    Drizzle schema and database client
```

## Requirements

- Node.js
- pnpm

Install dependencies from the repository root:

```bash
pnpm install
```

## Development

The frontend and API run as separate services:

```bash
pnpm --filter @workspace/api-server run dev
pnpm --filter @workspace/rana-portfolio run dev
```

In Replit, the configured workflows start these services automatically.

After changing the OpenAPI contract, regenerate the API client and Zod schemas:

```bash
pnpm --filter @workspace/api-spec run codegen
```

After changing the Drizzle schema, apply the development database changes:

```bash
pnpm --filter @workspace/db run push
```

## Validation

Run the workspace typechecks:

```bash
pnpm run typecheck
```

Build the workspace:

```bash
pnpm run build
```

## License

This project is private and intended for Rana Abhay Kumar's portfolio.