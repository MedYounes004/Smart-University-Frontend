# Smart University App - Integration Guide

## Overview
React + TypeScript UI template for the Smart University platform. This frontend connects to the Spring Boot + MongoDB backend to provide a complete campus management experience.

## Getting Started

1. Copy `.env.example` to `.env`.
2. Set `VITE_API_URL=http://localhost:8081/api` in `.env`.
3. Ensure MongoDB is running locally on port 27017.
4. Start the backend (see `../backend/README.md`).
5. Run `npm install` to install dependencies.
6. Run `npm run dev` to start the development server.

## Architecture
- **API Layer**: `src/app/services/api.ts` - typed request helpers for all backend endpoints
- **State Management**: Context providers in `src/app/contexts/`
- **UI Components**: Built with shadcn-ui, fully responsive and dark-mode compatible
- **Screens**: 
  - Login & Signup (`LoginScreen`, `SignUpScreen`)
  - Dashboard views for Professor and Student (`Dashboard.tsx`, `ProfessorDashboard.tsx`, `SmartCampusScreen.tsx`)
  - Course management (`CoursesScreen.tsx`, `ProfessorCoursesScreen.tsx`)
  - Event & club management (`EventsClubsScreen.tsx`, `EventsFormationsScreen.tsx`)
  - Document request handling (`DocumentRequestScreen.tsx`)
  - User profile & management (`ProfileScreen.tsx`, `ProfessorManagementScreen.tsx`)

## Development Notes
- The UI contains some demo/mock data that must be connected screen-by-screen to the REST endpoints defined in `api.ts`
- Authentication uses email/password against the Spring Boot backend; signup creates student/professor accounts
- Administrator registration is intentionally blocked - use the demo admin account: `admin@smartuniversity.tn` / `Admin123!`
- All API calls go through `VITE_API_URL` - ensure the backend is running before development

## Production Build
Run `npm run build` to create a production bundle. The build output goes to the `dist/` directory.

---

*Last updated: December 2026*
