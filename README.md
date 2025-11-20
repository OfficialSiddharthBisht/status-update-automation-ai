# Status Update - AI-Powered GitHub Status Report Generator

An intelligent Next.js 16 application that automatically generates daily status reports from your GitHub commit history using AI. The application learns your writing style and creates personalized, professional status reports.

## Features

- **GitHub OAuth Authentication** via Clerk
- **Repository Selection** - Choose multiple repositories to track
- **AI-Powered Analysis** - Uses Google Gemini to analyze your writing style
- **Personalized Reports** - Generates reports matching your communication patterns
- **Date Range Selection** - Generate reports for any time period
- **Export Options** - Copy to clipboard or download as Markdown
- **TypeScript** - Fully typed for better development experience
- **Error Handling** - Comprehensive error handling throughout
- **Global Logger** - Configurable logging system that can be toggled on/off

## Tech Stack

- **Framework:** Next.js 16 (App Router)
- **Language:** TypeScript
- **Authentication:** Clerk (GitHub OAuth)
- **AI:** Google Gemini API
- **GitHub API:** Octokit
- **Styling:** Tailwind CSS
- **Validation:** Zod

## Project Structure

```
status-update/
├── app/
│   ├── (auth)/
│   │   ├── sign-in/         # Sign in page
│   │   └── sign-up/         # Sign up page
│   ├── api/
│   │   ├── repos/           # Repository fetching API
│   │   ├── commits/         # Commit fetching API
│   │   └── report/          # Report generation API
│   ├── dashboard/           # Main dashboard page
│   ├── layout.tsx           # Root layout with ClerkProvider
│   ├── page.tsx             # Landing page
│   └── globals.css          # Global styles
├── components/
│   ├── ui/                  # Reusable UI components
│   │   ├── button.tsx
│   │   ├── card.tsx
│   │   └── loading.tsx
│   └── features/            # Feature-specific components
│       ├── repositories/
│       │   └── repository-selector.tsx
│       └── reports/
│           ├── report-generator.tsx
│           └── report-display.tsx
├── lib/
│   ├── services/            # Business logic services
│   │   ├── github.service.ts
│   │   ├── gemini.service.ts
│   │   └── report.service.ts
│   ├── types/               # TypeScript type definitions
│   │   └── index.ts
│   ├── utils/               # Utility functions
│   │   ├── logger.ts
│   │   └── error-handler.ts
│   └── validations/         # Zod schemas
│       └── schemas.ts
├── middleware.ts            # Clerk authentication middleware
└── package.json
```

## Prerequisites

Before you begin, ensure you have:

- Node.js 18+ installed
- A GitHub account
- A Clerk account (free tier available)
- A Google Cloud account with Gemini API access

## Setup Instructions

### 1. Clone and Install

```bash
cd status-update
npm install
```

### 2. Configure Clerk

1. Go to [Clerk Dashboard](https://dashboard.clerk.com/)
2. Create a new application
3. Enable GitHub OAuth provider:
   - Go to "Configure" → "SSO Connections" → "GitHub"
   - Enable GitHub and configure OAuth scopes
   - **Important:** Request the following scopes: `repo`, `read:user`
4. Copy your API keys

### 3. Configure Google Gemini

1. Go to [Google AI Studio](https://makersuite.google.com/app/apikey)
2. Create a new API key
3. Copy the API key

### 4. Environment Variables

Create a `.env.local` file in the root directory:

```bash
# Clerk Authentication
NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY=pk_test_...
CLERK_SECRET_KEY=sk_test_...
NEXT_PUBLIC_CLERK_SIGN_IN_URL=/sign-in
NEXT_PUBLIC_CLERK_SIGN_UP_URL=/sign-up
NEXT_PUBLIC_CLERK_AFTER_SIGN_IN_URL=/dashboard
NEXT_PUBLIC_CLERK_AFTER_SIGN_UP_URL=/dashboard

# Gemini API
GEMINI_API_KEY=AIza...

# Logger Configuration (set to false to disable all console logs)
NEXT_PUBLIC_ENABLE_LOGGER=true
```

### 5. Run the Application

```bash
# Development mode
npm run dev

# Production build
npm run build
npm start
```

The application will be available at `http://localhost:3000`

## Usage Guide

### Generating Your First Report

1. **Sign In**
   - Navigate to the application
   - Sign in with your GitHub account via Clerk
   - Authorize the requested permissions

2. **Select Repositories**
   - Browse your GitHub repositories
   - Use the search bar to filter repositories
   - Select one or more repositories to include in your report
   - Use "Select All" or "Clear" for bulk operations

3. **Set Date Range**
   - Choose the "From" date (start of reporting period)
   - Choose the "To" date (end of reporting period)
   - Default is set to today

4. **Generate Report**
   - Click "Generate Report"
   - Wait for the AI to analyze your commits and writing style
   - The report will appear below

5. **Export Report**
   - Click "Copy" to copy the report to your clipboard
   - Click "Download" to save as a Markdown file

## Architecture Overview

### Service Layer

**GitHubService** (`lib/services/github.service.ts`)
- Handles all GitHub API interactions
- Fetches repositories and commits
- Uses Octokit for API communication

**GeminiService** (`lib/services/gemini.service.ts`)
- Manages Google Gemini AI interactions
- Analyzes writing style from commit messages
- Generates personalized status reports

**ReportService** (`lib/services/report.service.ts`)
- Orchestrates report generation workflow
- Combines GitHub and Gemini services
- Manages data transformation

### Component Architecture

**UI Components** (`components/ui/`)
- Reusable, presentation-only components
- No business logic
- Fully typed with TypeScript

**Feature Components** (`components/features/`)
- Feature-specific components with state management
- Handle user interactions
- Connect to API routes

### API Routes

**GET /api/repos**
- Fetches user's GitHub repositories
- Requires authentication

**POST /api/commits**
- Fetches commits for selected repositories
- Accepts date range parameters

**POST /api/report**
- Generates status report
- Requires selected repositories and date range

## Global Logger

The application includes a global logger that can be toggled on/off:

```typescript
import { logger } from '@/lib/utils/logger';

// Use throughout the application
logger.info('Information message');
logger.warn('Warning message');
logger.error('Error message', errorObject);
logger.debug('Debug message');
```

To disable all console logs, set in `.env.local`:
```
NEXT_PUBLIC_ENABLE_LOGGER=false
```

## Error Handling

The application uses a centralized error handling system:

```typescript
import { handleError, withErrorHandling } from '@/lib/utils/error-handler';

// Wrap async functions
const result = await withErrorHandling(
  async () => {
    // Your code here
  },
  'Custom error message'
);
```

All errors are:
- Logged via the global logger
- Transformed into `AppError` instances
- Returned with appropriate HTTP status codes
- Displayed to users in a friendly format

## Validation

All API inputs are validated using Zod schemas:

```typescript
import { reportGenerationSchema } from '@/lib/validations/schemas';

const validation = reportGenerationSchema.safeParse(data);
if (!validation.success) {
  // Handle validation errors
}
```

## Security Best Practices

- GitHub tokens are stored securely by Clerk
- API keys are never exposed to the client
- All API routes require authentication
- Input validation on all user data
- Proper error messages without sensitive data leakage

## Troubleshooting

### "GitHub access token not found"

- Ensure you've enabled GitHub OAuth in Clerk
- Check that you've authorized the application
- Verify the required scopes are requested

### "Gemini API key not configured"

- Add `GEMINI_API_KEY` to your `.env.local` file
- Restart the development server

### No commits found

- Verify the selected date range includes commits
- Check that you have access to the selected repositories
- Ensure the repositories have commits in the specified period

## Development

### Type Checking

```bash
npm run type-check
```

### Linting

```bash
npm run lint
```

### Building

```bash
npm run build
```

## Contributing

This is a personal project template. Feel free to fork and customize for your needs.

## License

MIT License - feel free to use this project for personal or commercial purposes.

## Support

For issues or questions, please check the documentation or create an issue in the repository.

## Acknowledgments

- Built with Next.js 16
- Authentication by Clerk
- AI powered by Google Gemini
- GitHub API integration via Octokit
# status-update-automation-ai
