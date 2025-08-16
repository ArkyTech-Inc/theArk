# The Ark - Community Astronomy & STEM Learning Hub

## Overview

The Ark is a modern full-stack web application built to promote a community astronomy and STEM learning hub in Abuja, Nigeria. The application serves as both an informational website and a platform for community engagement, featuring club membership signup, donation processing, and contact management.

## User Preferences

Preferred communication style: Simple, everyday language.

## System Architecture

### Frontend Architecture
- **Framework**: React 18 with TypeScript using Vite as the build tool
- **Routing**: wouter for client-side routing (lightweight React router alternative)
- **UI Components**: shadcn/ui component library built on Radix UI primitives
- **Styling**: Tailwind CSS with custom space-themed design tokens
- **State Management**: TanStack Query (React Query) for server state management
- **Form Handling**: React Hook Form with Zod validation

### Backend Architecture
- **Runtime**: Node.js with Express.js framework
- **Language**: TypeScript with ES modules
- **Database**: PostgreSQL with Drizzle ORM
- **Database Provider**: Neon Database (serverless PostgreSQL)
- **API Design**: RESTful APIs with JSON responses
- **Validation**: Zod schemas for request/response validation

### Development Setup
- **Build System**: Vite for frontend, esbuild for backend bundling
- **Development**: Hot module replacement with Vite middleware integration
- **Type Safety**: Shared TypeScript schemas between frontend and backend
- **Path Aliases**: Configured for clean imports (@/, @shared/, @assets/)

## Key Components

### Database Schema
The application uses four main entities:
- **users**: Basic user authentication (username/password)
- **club_members**: AstroKnights club membership applications
- **donations**: Financial support tracking with optional anonymity
- **contact_messages**: General inquiries and communication

### API Endpoints
- `POST /api/club-members`: Submit club membership applications
- `GET /api/club-members/count`: Retrieve membership statistics
- `POST /api/donations`: Process donation submissions
- `GET /api/donations/stats`: Get donation analytics
- `POST /api/contact`: Handle contact form submissions

### Frontend Pages & Components
- **Home Page**: Single-page application with multiple sections
- **Navigation**: Smooth scrolling navigation with mobile responsiveness
- **Hero Section**: Space-themed landing with call-to-action buttons
- **Mission Section**: Educational goals and SDG alignment
- **Features Section**: Interactive showcase of hub facilities
- **AstroKnights Section**: Club membership signup form
- **Support Section**: Donation processing with preset amounts
- **Timeline Section**: Project development phases
- **Contact Section**: General inquiry form

## Data Flow

### Form Submissions
1. User fills out forms (membership, donation, or contact)
2. React Hook Form validates data using Zod schemas
3. TanStack Query mutations send data to Express API endpoints
4. Backend validates requests and stores data using Drizzle ORM
5. Success/error responses trigger toast notifications
6. Query cache invalidation updates UI state

### Storage Layer
- **Development**: In-memory storage implementation
- **Production**: PostgreSQL database with connection pooling
- **Data Persistence**: Drizzle ORM handles database operations
- **Schema Management**: Drizzle Kit for migrations and schema updates

## External Dependencies

### UI & Styling
- **Radix UI**: Accessible component primitives
- **Tailwind CSS**: Utility-first styling framework
- **Lucide React**: Icon library for consistent iconography
- **Class Variance Authority**: Dynamic CSS class management

### Database & Backend
- **@neondatabase/serverless**: PostgreSQL connection driver
- **Drizzle ORM**: Type-safe database operations
- **Express.js**: Web application framework
- **connect-pg-simple**: PostgreSQL session store

### Development Tools
- **Vite**: Build tool and development server
- **TypeScript**: Type safety across the stack
- **esbuild**: Fast JavaScript bundling
- **PostCSS**: CSS processing pipeline

## Deployment Strategy

### Build Process
- **Frontend**: Vite builds optimized React application to `dist/public`
- **Backend**: esbuild bundles Express server to `dist/index.js`
- **Assets**: Static files served from built frontend directory

### Environment Configuration
- **Database**: `DATABASE_URL` environment variable for PostgreSQL connection
- **Development**: Local development with Vite dev server proxy
- **Production**: Express serves both API and static frontend files

### Database Setup
- **Schema**: Defined in `shared/schema.ts` for type safety
- **Migrations**: Generated and managed through Drizzle Kit
- **Deployment**: `npm run db:push` applies schema changes

### Hosting Requirements
- Node.js runtime environment
- PostgreSQL database instance
- Environment variables for database connection
- Support for ES modules and modern JavaScript features

The application follows a monolithic architecture with clear separation between client and server code, shared type definitions, and a robust development workflow supporting both local development and production deployment.