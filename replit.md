# Aradhya's Birthday Proposal Experience

## Overview

A romantic, interactive birthday proposal website built for Aradhya from Jeet. The application creates an emotional storytelling journey with photo galleries, memory timelines, countdown reveals, and proposal acceptance functionality. The design follows a cute kawaii pink theme with elegant typography and smooth animations.

## User Preferences

Preferred communication style: Simple, everyday language.

## System Architecture

### Frontend Architecture
- **Framework**: React 18 with TypeScript
- **Routing**: Wouter (lightweight React router)
- **State Management**: TanStack React Query for server state
- **Styling**: Tailwind CSS with shadcn/ui component library
- **Animations**: Framer Motion for smooth transitions and effects
- **Build Tool**: Vite with hot module replacement

### Backend Architecture
- **Runtime**: Node.js with Express
- **Language**: TypeScript (compiled with tsx for development, esbuild for production)
- **API Pattern**: REST endpoints under `/api` prefix
- **Static Serving**: Express serves built frontend assets in production

### Data Storage
- **Database**: PostgreSQL with Drizzle ORM
- **Schema Location**: `shared/schema.ts` contains all table definitions
- **Migrations**: Drizzle Kit handles schema pushes via `npm run db:push`
- **Tables**:
  - `users`: Basic user authentication (username/password)
  - `proposal_responses`: Tracks proposal acceptance with optional message
  - `site_visits`: Analytics for tracking page visits with user agent

### Project Structure
```
├── client/           # React frontend application
│   ├── src/
│   │   ├── components/   # UI components (shadcn + custom)
│   │   ├── pages/        # Page components (home, not-found)
│   │   ├── hooks/        # Custom React hooks
│   │   └── lib/          # Utilities and query client
├── server/           # Express backend
│   ├── index.ts      # Server entry point
│   ├── routes.ts     # API route definitions
│   ├── storage.ts    # Database access layer
│   └── db.ts         # Database connection
├── shared/           # Shared code between client/server
│   └── schema.ts     # Drizzle database schema
└── attached_assets/  # Static images and assets
```

### Design System
- **Theme**: Kawaii pink color palette with HSL-based CSS variables
- **Typography**: Playfair Display for headings, Inter/DM Sans for body text
- **Components**: Full shadcn/ui library with Radix UI primitives
- **Animations**: Confetti effects, floating hearts, scroll-triggered reveals

### Build Configuration
- Development uses Vite dev server with HMR proxied through Express
- Production build compiles frontend to `dist/public` and bundles server with esbuild
- Path aliases: `@/` for client src, `@shared/` for shared code, `@assets/` for attached assets

## External Dependencies

### Database
- **PostgreSQL**: Required via `DATABASE_URL` environment variable
- **Connection**: Uses `pg` driver with connection pooling

### Third-Party Libraries
- **Radix UI**: Complete primitive component suite for accessibility
- **Framer Motion**: Animation library for transitions and effects
- **date-fns**: Date manipulation utilities
- **Zod**: Schema validation for API requests
- **drizzle-zod**: Generates Zod schemas from Drizzle table definitions

### Development Tools
- **Replit Plugins**: Dev banner, cartographer, and runtime error overlay for Replit environment
- **TypeScript**: Strict mode enabled with bundler module resolution