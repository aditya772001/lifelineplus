# Overview

LifeLine+ is a comprehensive organ donation platform designed for India, connecting patients, donors, hospitals, and medical colleges through a real-time web application. The platform facilitates organ matching, donation pledging, medical record management, and communication between all stakeholders in the organ donation ecosystem. Built with a modern tech stack, it provides multi-language support, role-based access control, and real-time notifications to save lives through technology.

# User Preferences

Preferred communication style: Simple, everyday language.

# System Architecture

## Frontend Architecture
- **Framework**: React 18 with TypeScript for type safety and modern development practices
- **Routing**: Wouter for lightweight client-side routing without the complexity of React Router
- **UI Components**: Radix UI primitives with shadcn/ui component library for accessible, customizable components
- **Styling**: Tailwind CSS with CSS variables for theming support, including dark mode capability
- **State Management**: TanStack Query (React Query) for server state management and caching
- **Forms**: React Hook Form with Zod validation for type-safe form handling
- **Build Tool**: Vite for fast development and optimized production builds

## Backend Architecture
- **Runtime**: Node.js with Express.js framework for RESTful API endpoints
- **Language**: TypeScript for full-stack type safety
- **Real-time Communication**: WebSocket server for live chat, notifications, and organ matching updates
- **Authentication**: JWT-based authentication with bcrypt for password hashing
- **File Handling**: Multer for medical document and image uploads with type and size validation
- **API Structure**: RESTful endpoints organized by domain (users, hospitals, organ requests, matching)

## Database and ORM
- **Database**: PostgreSQL for robust relational data storage and ACID compliance
- **ORM**: Drizzle ORM with typed schema definitions for type-safe database operations
- **Database Provider**: Neon serverless PostgreSQL for scalable cloud database hosting
- **Schema Management**: Drizzle Kit for database migrations and schema synchronization
- **Connection Pooling**: Built-in connection pooling for optimal database performance

## Authentication and Authorization
- **Authentication Method**: JWT tokens stored in localStorage with automatic token refresh
- **Role-Based Access**: Five distinct user roles (patient, donor, hospital, medical_college, admin)
- **Route Protection**: Middleware-based authentication for protected API endpoints
- **Password Security**: bcrypt hashing with salt rounds for secure password storage
- **Session Management**: Token-based sessions with configurable expiration

## Real-time Features
- **WebSocket Implementation**: Native WebSocket server for real-time communication
- **Message Types**: Structured message system for chat, notifications, and system alerts
- **Connection Management**: User-specific WebSocket connections with authentication
- **Live Updates**: Real-time organ match notifications and chat messaging

## Multi-language Support
- **Internationalization**: Custom i18n implementation supporting English, Hindi, and Marathi
- **Language Switching**: Dynamic language switching with page reload for full translation
- **Localized Content**: Comprehensive translation coverage for UI elements and system messages

## File and Media Management
- **Upload Handling**: Multer-based file upload system with validation
- **Supported Formats**: Medical documents (PDF, DOC, DOCX) and images (JPG, PNG)
- **File Validation**: Type checking and size limits (10MB) for security
- **Storage**: Local file storage with configurable upload directory

## UI/UX Design System
- **Design Tokens**: CSS custom properties for consistent theming
- **Component Library**: shadcn/ui components built on Radix UI primitives
- **Responsive Design**: Mobile-first approach with Tailwind CSS responsive utilities
- **Accessibility**: ARIA compliant components with keyboard navigation support
- **Color System**: Comprehensive color palette with semantic naming conventions

## Development and Build Process
- **Development Server**: Vite dev server with HMR and error overlay
- **TypeScript**: Strict type checking across frontend, backend, and shared code
- **Code Organization**: Monorepo structure with shared types and schemas
- **Build Process**: Vite for frontend bundling and esbuild for backend compilation
- **Path Aliases**: Configured import aliases for cleaner code organization

# External Dependencies

## Database Services
- **Neon Database**: Serverless PostgreSQL hosting with connection pooling
- **Database Connection**: @neondatabase/serverless driver for optimized serverless connections

## UI and Component Libraries
- **Radix UI**: Complete set of accessible, unstyled UI primitives
- **shadcn/ui**: Pre-built component library with customizable styling
- **Lucide React**: Comprehensive icon library with consistent design language
- **TailwindCSS**: Utility-first CSS framework for rapid UI development

## Communication and Notifications
- **SendGrid**: Email delivery service for transactional emails and notifications
- **WebSocket**: Native WebSocket implementation for real-time communication
- **Real-time Infrastructure**: Custom WebSocket server for live updates and chat

## Development and Build Tools
- **Vite**: Modern build tool with fast HMR and optimized production builds
- **TypeScript**: Static type checking for improved developer experience
- **ESBuild**: Fast JavaScript bundler for backend compilation
- **PostCSS**: CSS processing with Tailwind CSS integration

## Authentication and Security
- **bcrypt**: Password hashing library for secure credential storage
- **jsonwebtoken**: JWT implementation for stateless authentication
- **Zod**: Runtime type validation for API inputs and forms

## Form and Validation
- **React Hook Form**: Performant form library with minimal re-renders
- **Hookform Resolvers**: Integration layer for Zod schema validation
- **Zod**: TypeScript-first schema validation library

## Development Environment
- **Replit Integration**: Custom Vite plugins for Replit development environment
- **Error Handling**: Runtime error overlay for enhanced debugging experience
- **Environment Configuration**: Environment-based configuration for different deployment stages