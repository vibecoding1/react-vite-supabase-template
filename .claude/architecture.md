# Architecture Documentation

## Technical Stack

### Frontend
- **React**: UI library for component-based development
- **Vite**: Fast build tool and dev server
- **CSS**: Styling with CSS modules/vanilla CSS

### Backend
- **Supabase**: Backend-as-a-Service providing:
  - PostgreSQL database
  - Authentication
  - Real-time subscriptions
  - Storage

### Build & Development
- **Vite**: Development server and bundler
- **ESLint**: Code linting and formatting
- **npm/bun**: Package management

## Architecture Decisions

### Why Vite?
- Faster development builds
- Better development experience
- Modern ES modules support
- Optimized production builds

### Why Supabase?
- Rapid development setup
- Built-in authentication
- Real-time capabilities
- PostgreSQL with REST API
- No backend maintenance required

## Project Structure
```
src/
├── components/     # Reusable UI components
├── pages/         # Route-based page components
├── utils/         # Utility functions
├── assets/        # Static assets
└── main.jsx       # Application entry point
```

## Data Flow
1. React components interact with Supabase client
2. Supabase handles authentication and database operations
3. Real-time updates through Supabase subscriptions
4. State management through React hooks/context

## Security Considerations
- Row Level Security (RLS) in Supabase
- Secure authentication flow
- Environment variables for sensitive data
- HTTPS in production 