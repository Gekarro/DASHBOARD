# CLAUDE.md - AI Assistant Guide for DASHBOARD Project

**Last Updated:** 2026-01-22
**Repository:** Gekarro/DASHBOARD
**Status:** Initial Setup

## Table of Contents
- [Project Overview](#project-overview)
- [Repository Structure](#repository-structure)
- [Development Workflows](#development-workflows)
- [Code Conventions](#code-conventions)
- [AI Assistant Guidelines](#ai-assistant-guidelines)
- [Common Tasks](#common-tasks)
- [Testing Strategy](#testing-strategy)
- [Deployment](#deployment)

---

## Project Overview

### Purpose
This repository contains the DASHBOARD project - a web-based dashboard application designed for [specific purpose to be defined].

### Current State
**Repository Status:** Empty/Initial Setup
The repository is currently in its initial state. This document serves as a foundational guide for AI assistants working on this project.

### Technology Stack
To be determined. Common dashboard stacks include:
- **Frontend:** React/Vue/Angular + TypeScript
- **Backend:** Node.js/Python/Go
- **Database:** PostgreSQL/MongoDB/MySQL
- **State Management:** Redux/Zustand/Context API
- **Styling:** Tailwind CSS/Material-UI/Styled Components
- **Charts/Visualization:** Chart.js/D3.js/Recharts
- **Build Tools:** Vite/Webpack/Turbopack

---

## Repository Structure

### Expected Directory Layout

```
DASHBOARD/
├── .github/                 # GitHub Actions, workflows, issue templates
│   └── workflows/
├── src/                     # Source code
│   ├── components/          # Reusable UI components
│   │   ├── charts/          # Chart components
│   │   ├── widgets/         # Dashboard widgets
│   │   ├── layout/          # Layout components (header, sidebar, etc.)
│   │   └── common/          # Common/shared components
│   ├── pages/              # Page components/routes
│   ├── hooks/              # Custom React hooks (if React)
│   ├── services/           # API services and data fetching
│   ├── utils/              # Utility functions
│   ├── types/              # TypeScript type definitions
│   ├── constants/          # Constants and configuration
│   ├── store/              # State management
│   └── assets/             # Static assets (images, fonts, etc.)
├── public/                 # Public static files
├── tests/                  # Test files
│   ├── unit/
│   ├── integration/
│   └── e2e/
├── docs/                   # Documentation
├── scripts/                # Build and utility scripts
├── config/                 # Configuration files
├── .env.example           # Environment variable template
├── package.json           # Dependencies and scripts (Node.js)
├── tsconfig.json          # TypeScript configuration
├── README.md              # Project README
└── CLAUDE.md              # This file

```

### Key Files to Check When Starting Work

1. **package.json / requirements.txt / go.mod** - Dependencies and scripts
2. **README.md** - Project setup instructions
3. **.env.example** - Required environment variables
4. **tsconfig.json / jsconfig.json** - Language configuration
5. **vite.config.js / webpack.config.js** - Build configuration
6. **.eslintrc / .prettierrc** - Code style configuration

---

## Development Workflows

### Branch Strategy

- **Main Branch:** `main` or `master` (protected)
- **Development Branch:** `develop` (if using git-flow)
- **Feature Branches:** `feature/feature-name` or `claude/session-id`
- **AI Assistant Branches:** Must start with `claude/` and include session ID

### Workflow Steps

1. **Before Starting Work:**
   ```bash
   git fetch origin
   git checkout -b claude/session-id
   ```

2. **During Development:**
   - Read existing code before making changes
   - Follow existing patterns and conventions
   - Test changes locally
   - Commit frequently with clear messages

3. **Completing Work:**
   ```bash
   git add .
   git commit -m "descriptive commit message"
   git push -u origin claude/session-id
   ```

4. **Creating Pull Requests:**
   - Include clear description of changes
   - Reference related issues
   - Add test plan
   - Ensure CI/CD checks pass

### Commit Message Conventions

Follow conventional commits format:
```
<type>(<scope>): <subject>

<body>

<footer>
```

**Types:**
- `feat`: New feature
- `fix`: Bug fix
- `refactor`: Code refactoring
- `docs`: Documentation changes
- `style`: Code style changes (formatting)
- `test`: Adding or updating tests
- `chore`: Maintenance tasks

**Example:**
```
feat(dashboard): add user analytics widget

- Implement real-time user count display
- Add chart for user activity over time
- Integrate with analytics API

Closes #123
```

---

## Code Conventions

### General Principles

1. **Consistency:** Follow existing patterns in the codebase
2. **Simplicity:** Avoid over-engineering; YAGNI (You Aren't Gonna Need It)
3. **Readability:** Write self-documenting code with clear names
4. **DRY:** Don't Repeat Yourself - extract common logic
5. **Single Responsibility:** Each component/function should do one thing well

### Naming Conventions

#### Components (React/Vue)
- **PascalCase** for component files and names: `UserDashboard.tsx`, `ChartWidget.tsx`
- **Props interfaces:** `ComponentNameProps`

```typescript
// Good
interface UserDashboardProps {
  userId: string;
  onUpdate?: () => void;
}

export const UserDashboard: React.FC<UserDashboardProps> = ({ userId, onUpdate }) => {
  // ...
};
```

#### Functions and Variables
- **camelCase** for functions and variables: `getUserData`, `isLoading`
- **SCREAMING_SNAKE_CASE** for constants: `API_BASE_URL`, `MAX_RETRY_COUNT`

```typescript
// Good
const API_BASE_URL = 'https://api.example.com';
const getUserData = async (userId: string) => { /* ... */ };
const isLoading = false;
```

#### Files and Folders
- **lowercase with hyphens** or **camelCase** for utilities: `date-utils.ts`, `dateUtils.ts`
- **PascalCase** for components: `UserProfile.tsx`
- **index** files to re-export from directories

### TypeScript Usage

- **Always use TypeScript** if the project uses it
- **Prefer interfaces** over types for object shapes
- **Use proper typing** - avoid `any`, prefer `unknown` if needed
- **Define types** in separate `types/` directory for complex types

```typescript
// Good
interface DashboardData {
  id: string;
  metrics: Metric[];
  lastUpdated: Date;
}

// Avoid
const data: any = fetchData();
```

### Component Structure (React Example)

```typescript
// 1. Imports
import React, { useState, useEffect } from 'react';
import { fetchUserData } from '@/services/userService';
import { UserCard } from '@/components/UserCard';
import type { User } from '@/types';

// 2. Types/Interfaces
interface UserDashboardProps {
  userId: string;
}

// 3. Component
export const UserDashboard: React.FC<UserDashboardProps> = ({ userId }) => {
  // 3a. Hooks
  const [user, setUser] = useState<User | null>(null);
  const [isLoading, setIsLoading] = useState(true);

  // 3b. Effects
  useEffect(() => {
    loadUser();
  }, [userId]);

  // 3c. Handlers
  const loadUser = async () => {
    setIsLoading(true);
    try {
      const data = await fetchUserData(userId);
      setUser(data);
    } catch (error) {
      console.error('Failed to load user:', error);
    } finally {
      setIsLoading(false);
    }
  };

  // 3d. Render logic
  if (isLoading) return <div>Loading...</div>;
  if (!user) return <div>User not found</div>;

  return (
    <div className="user-dashboard">
      <UserCard user={user} />
    </div>
  );
};
```

### CSS/Styling Conventions

- **Use utility-first approach** if using Tailwind CSS
- **BEM methodology** if using traditional CSS
- **Styled components** should be co-located with components
- **Responsive design** should be mobile-first

### Error Handling

```typescript
// API calls should have proper error handling
try {
  const data = await apiCall();
  return data;
} catch (error) {
  console.error('API call failed:', error);
  // Handle error appropriately (show toast, log to service, etc.)
  throw error; // or return default value
}
```

### Dashboard-Specific Patterns

#### Widget Components
- Each widget should be self-contained
- Implement loading states
- Handle error states gracefully
- Support refresh/reload functionality

```typescript
interface WidgetProps {
  title: string;
  refreshInterval?: number;
  onRefresh?: () => void;
}

export const BaseWidget: React.FC<WidgetProps> = ({
  title,
  refreshInterval,
  onRefresh,
  children
}) => {
  // Widget wrapper logic
  return (
    <div className="widget">
      <div className="widget-header">
        <h3>{title}</h3>
        {onRefresh && <button onClick={onRefresh}>Refresh</button>}
      </div>
      <div className="widget-content">{children}</div>
    </div>
  );
};
```

#### Data Fetching Patterns
- Use React Query, SWR, or similar for data fetching
- Implement proper caching strategies
- Handle real-time updates if needed

---

## AI Assistant Guidelines

### Before Making Changes

1. **Always read files first** - Never propose changes to code you haven't read
2. **Understand the context** - Check related files and dependencies
3. **Follow existing patterns** - Match the current code style and architecture
4. **Check for tests** - Look for existing tests that might need updates

### When Writing Code

1. **Minimize changes** - Only change what's necessary
2. **Preserve formatting** - Match existing indentation and style
3. **Update related files** - Update tests, types, and documentation
4. **No over-engineering** - Don't add unnecessary abstractions

### Security Considerations

1. **Validate user input** at application boundaries
2. **Sanitize data** before rendering (prevent XSS)
3. **Use environment variables** for sensitive data
4. **Never commit secrets** - Check .gitignore
5. **Implement proper authentication** - Use established libraries
6. **API calls** - Use proper CORS, CSRF protection

### Performance Best Practices

1. **Lazy load components** - Use code splitting
2. **Optimize images** - Use appropriate formats and sizes
3. **Memoization** - Use React.memo, useMemo, useCallback appropriately
4. **Debounce/throttle** - For frequent operations (search, scroll)
5. **Virtual scrolling** - For large lists
6. **Optimize bundle size** - Check and reduce bundle size regularly

### Accessibility (a11y)

1. **Semantic HTML** - Use proper HTML elements
2. **ARIA labels** - Add when needed for screen readers
3. **Keyboard navigation** - Ensure all interactive elements are keyboard accessible
4. **Color contrast** - Follow WCAG guidelines
5. **Focus management** - Proper focus indicators

### Common Pitfalls to Avoid

1. ❌ **Don't** add features that weren't requested
2. ❌ **Don't** refactor unrelated code
3. ❌ **Don't** add comments explaining obvious code
4. ❌ **Don't** use `any` type in TypeScript
5. ❌ **Don't** ignore existing patterns
6. ❌ **Don't** commit commented-out code
7. ❌ **Don't** create abstractions for one-time use
8. ❌ **Don't** add backwards-compatibility hacks unless necessary

### What TO Do

1. ✅ **Do** read existing code before making changes
2. ✅ **Do** follow existing conventions
3. ✅ **Do** update tests when changing functionality
4. ✅ **Do** handle errors appropriately
5. ✅ **Do** write clear commit messages
6. ✅ **Do** ask for clarification when requirements are unclear
7. ✅ **Do** keep changes focused and minimal
8. ✅ **Do** test changes locally before committing

---

## Common Tasks

### Setting Up Development Environment

```bash
# Clone repository
git clone <repository-url>
cd DASHBOARD

# Install dependencies (Node.js example)
npm install
# or
yarn install

# Copy environment variables
cp .env.example .env
# Edit .env with your values

# Start development server
npm run dev
```

### Adding a New Dashboard Widget

1. Create component file in `src/components/widgets/`
2. Implement widget following existing patterns
3. Add to widget registry/export
4. Update parent dashboard component
5. Add tests
6. Update documentation

### Adding a New API Endpoint Integration

1. Create service file in `src/services/`
2. Define TypeScript types in `src/types/`
3. Implement error handling
4. Add to existing service or create new one
5. Use in components via hooks
6. Add tests

### Running Tests

```bash
# Unit tests
npm run test

# Watch mode
npm run test:watch

# Coverage
npm run test:coverage

# E2E tests
npm run test:e2e
```

### Building for Production

```bash
# Build
npm run build

# Preview build
npm run preview

# Analyze bundle
npm run analyze
```

---

## Testing Strategy

### Test Types

1. **Unit Tests** - Test individual components and functions
2. **Integration Tests** - Test component interactions
3. **E2E Tests** - Test complete user flows

### Testing Libraries (Common)

- **Jest** - Test runner
- **React Testing Library** - Component testing
- **Vitest** - Modern test runner
- **Cypress/Playwright** - E2E testing

### Test File Organization

```
src/
  components/
    UserDashboard/
      UserDashboard.tsx
      UserDashboard.test.tsx
      UserDashboard.stories.tsx (if using Storybook)
      index.ts
```

### Writing Tests

```typescript
import { render, screen, waitFor } from '@testing-library/react';
import { UserDashboard } from './UserDashboard';

describe('UserDashboard', () => {
  it('should render user data', async () => {
    render(<UserDashboard userId="123" />);

    await waitFor(() => {
      expect(screen.getByText('User Name')).toBeInTheDocument();
    });
  });

  it('should handle loading state', () => {
    render(<UserDashboard userId="123" />);
    expect(screen.getByText('Loading...')).toBeInTheDocument();
  });
});
```

---

## Deployment

### Environment Variables

Always check `.env.example` for required variables:

```env
# API Configuration
VITE_API_URL=https://api.example.com
VITE_API_KEY=your-api-key

# Feature Flags
VITE_ENABLE_ANALYTICS=true

# Environment
NODE_ENV=production
```

### Build Process

1. Run tests: `npm run test`
2. Build application: `npm run build`
3. Check build output: `npm run preview`
4. Deploy to hosting platform

### Common Deployment Platforms

- **Vercel** - Zero-config for Next.js/React
- **Netlify** - Static site hosting
- **AWS S3 + CloudFront** - Scalable hosting
- **Docker** - Containerized deployment

---

## Additional Resources

### Documentation Standards

When adding features, update:
- This CLAUDE.md file if it affects AI workflows
- README.md for user-facing changes
- Code comments for complex logic (sparingly)
- API documentation if backend changes

### Code Review Checklist

- [ ] Code follows existing conventions
- [ ] Tests are added/updated
- [ ] No console.log or debug code left
- [ ] TypeScript types are properly defined
- [ ] Error handling is appropriate
- [ ] Performance considerations addressed
- [ ] Accessibility requirements met
- [ ] Security best practices followed
- [ ] Documentation updated if needed

---

## Questions or Issues?

If you encounter issues or have questions about the codebase:

1. Check existing documentation (README.md, this file)
2. Review similar implementations in the codebase
3. Check git history for context: `git log --follow <file>`
4. Ask for clarification from the development team

---

## Changelog

### 2026-01-22
- Initial CLAUDE.md created for empty repository
- Established foundational guidelines and structure
- Defined conventions for dashboard development

---

**Note to AI Assistants:** This document should be updated as the project evolves. When you make significant architectural changes or establish new patterns, update this file to reflect those changes. Keep it current and useful for future AI assistants working on this project.
