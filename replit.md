# Overview

This is a personal finance AI assistant application built with React and Express. The app provides an intelligent chat interface where users can interact with an AI to get financial advice, track expenses, manage portfolios, and monitor market data. It features a modern dashboard design with real-time market updates and personalized financial insights.

# User Preferences

Preferred communication style: Simple, everyday language.

# System Architecture

## Frontend Architecture

The client uses a modern React stack with TypeScript and Vite for fast development. The UI is built with Radix UI components and styled using Tailwind CSS following the shadcn/ui design system. Navigation is handled by Wouter for client-side routing, and TanStack Query manages server state and API caching.

**Key Design Decisions:**
- **Component Library**: Radix UI provides accessible, unstyled components that are then customized with Tailwind
- **State Management**: TanStack Query eliminates the need for global state management by handling server state caching and synchronization
- **Routing**: Wouter was chosen over React Router for its minimal bundle size and simple API
- **Styling**: Tailwind CSS with CSS variables for theming allows for consistent design tokens and easy theme switching

## Backend Architecture

The server follows a RESTful API design using Express.js with TypeScript. It implements a storage abstraction layer that can work with different database implementations while maintaining a consistent interface.

**Key Design Decisions:**
- **API Design**: RESTful endpoints with consistent error handling and request/response patterns
- **Storage Abstraction**: The IStorage interface allows switching between different database implementations (currently supports both in-memory and PostgreSQL via Drizzle)
- **Middleware Pattern**: Custom logging middleware captures API performance metrics and request/response data
- **Service Layer**: Separate services for external integrations (OpenAI, market data) keep business logic organized

## Database Design

The application uses PostgreSQL with Drizzle ORM for type-safe database operations. The schema is designed around core financial entities with proper relationships and constraints.

**Key Design Decisions:**
- **ORM Choice**: Drizzle provides excellent TypeScript integration and generates type-safe database operations
- **Schema Design**: Normalized database structure with separate tables for users, portfolio holdings, expenses, chat messages, and financial goals
- **Data Types**: Uses PostgreSQL's DECIMAL type for financial data to ensure precision in monetary calculations
- **Validation**: Zod schemas provide runtime validation and automatic TypeScript type generation

## AI Integration

The application integrates with OpenAI's GPT models to provide personalized financial advice and insights.

**Key Design Decisions:**
- **Context Awareness**: The AI receives user portfolio, expense, and profile data to provide personalized recommendations
- **Structured Responses**: AI responses follow a consistent JSON structure with categorized insights and actionable recommendations
- **Financial Safety**: System prompts include appropriate disclaimers about financial advice and licensing

## Market Data Integration

Real-time market data is sourced from Yahoo Finance API as the primary source, with fallback mechanisms for reliability.

**Key Design Decisions:**
- **Primary Data Source**: Yahoo Finance API chosen for its free access and comprehensive coverage
- **Fallback Strategy**: Error handling includes graceful degradation when market data is unavailable
- **Caching Strategy**: Market data is cached on the client side with 30-second refresh intervals to balance freshness with API limits

# External Dependencies

## Core Technologies
- **React 18**: Frontend framework with modern hooks and concurrent features
- **TypeScript**: Provides type safety across the entire application
- **Express.js**: Node.js web framework for the backend API
- **PostgreSQL**: Primary database for production deployments
- **Drizzle ORM**: Type-safe database operations with automatic migrations

## UI and Styling
- **Radix UI**: Comprehensive set of accessible, customizable React components
- **Tailwind CSS**: Utility-first CSS framework for rapid UI development
- **shadcn/ui**: Pre-built component library following modern design patterns
- **Lucide React**: Icon library with consistent design and good tree-shaking

## Data and State Management
- **TanStack Query**: Server state management with caching, background updates, and error handling
- **Axios**: HTTP client for API requests with interceptors and request/response transformation
- **Zod**: Schema validation library for runtime type checking and data validation

## External APIs
- **OpenAI API**: GPT models for generating financial insights and conversational AI responses
- **Yahoo Finance API**: Real-time stock quotes and market data (free tier)
- **Alpha Vantage**: Backup market data provider (requires API key)

## Development Tools
- **Vite**: Fast build tool and development server with hot module replacement
- **ESBuild**: Fast JavaScript bundler for production builds
- **Wouter**: Lightweight client-side routing library
- **date-fns**: Modern date utility library for formatting and manipulation

## Database and Storage
- **Neon Database**: Serverless PostgreSQL provider for cloud deployments
- **Drizzle Kit**: Database migration tool and schema management
- **connect-pg-simple**: PostgreSQL session store for Express sessions