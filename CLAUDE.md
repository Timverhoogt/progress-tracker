# 🤖 CLAUDE.md - AI Assistant Guide

**Purpose:** This document provides context and guidelines for Claude (or other AI assistants) when working with the Progress Tracker codebase.

---

## 📋 Project Overview

**What is this?** An AI-enhanced personal progress tracking application for Tim Verhoogt at Evos Amsterdam, designed for continuous improvement projects in petrochemical storage operations.

**Core Purpose:**
- Track continuous improvement initiatives
- Generate professional reports for management
- Provide AI coaching and mentoring
- Organize notes, todos, timelines, and milestones
- Automate weekly progress reporting via email

**Key Context:**
- **User:** Tim Verhoogt, working on continuous improvement at Evos Amsterdam
- **Industry:** Petrochemical storage operations
- **Use Case:** Track ML models, terminal operations optimization, stakeholder engagement

---

## 🏗️ Architecture & Tech Stack

### Backend
- **Language:** TypeScript
- **Framework:** Express.js
- **Database:** SQLite (single file: `backend/data/progress_tracker.db`)
- **AI Integration:** OpenRouter API (Claude 3.5 Sonnet)
- **Authentication:** JWT tokens + bcrypt
- **Email:** SendGrid integration
- **Scheduling:** node-cron for automated reports
- **Testing:** Jest with supertest

### Frontend
- **Stack:** Vanilla JavaScript (ES6), HTML5, CSS3
- **Build:** Webpack
- **No Framework:** Intentionally simple, DOM manipulation only
- **Features:** Voice recording, real-time updates, responsive design

### Infrastructure
- **Deployment:** Docker Compose
- **Containers:** Frontend (nginx), Backend (Node.js)
- **Reverse Proxy:** Nginx + Cloudflare
- **Database:** Local SQLite file (persisted via Docker volume)

---

## 📁 Directory Structure

```
progress-tracker/
├── backend/
│   ├── src/
│   │   ├── server.ts              # Main entry point
│   │   ├── routes/                # API endpoints
│   │   ├── database/              # Database setup, migrations
│   │   ├── services/              # Business logic (LLM, email)
│   │   └── types/                 # TypeScript types
│   ├── tests/                     # Jest tests (unit, integration, e2e)
│   ├── data/                      # SQLite database location
│   ├── package.json
│   ├── tsconfig.json
│   └── jest.config.js
├── frontend/
│   ├── src/
│   │   ├── index.html             # Main page
│   │   ├── app.js                 # Main application logic
│   │   ├── api.js                 # API client
│   │   ├── components/            # UI modules
│   │   └── styles/                # CSS files
│   ├── webpack.config.js
│   └── package.json
├── docs/                          # Organized documentation
│   ├── README.md                  # Documentation index
│   ├── database/                  # Database guides
│   ├── testing/                   # Testing guides
│   ├── reference/                 # Historical references
│   └── archive/                   # Deprecated docs
├── docker/                        # Dockerfile configs
├── .claude/                       # Claude Code configuration
├── .vscode/                       # VS Code settings
├── DATABASE.md                    # Primary database guide
├── README.md                      # Project overview
└── docker-compose.yml             # Container orchestration
```

---

## 🛠️ Development Workflow

### Starting Development

```bash
# Start the application
docker-compose up -d --build

# View logs
docker-compose logs -f backend
docker-compose logs -f frontend

# Access the app
# Frontend: http://localhost:8080
# Backend API: http://localhost:3060
```

### Running Tests

```bash
# Backend tests
cd backend
npm test                    # All tests with coverage
npm run test:watch          # Watch mode
npm run test:unit           # Unit tests only
npm run test:integration    # Integration tests only
npm run test:e2e           # End-to-end tests

# Frontend tests
cd frontend
npm test
```

### Building

```bash
# Backend
cd backend
npm run build              # TypeScript → JavaScript (dist/)

# Frontend
cd frontend
npm run build              # Webpack build
npm run dev                # Development mode with watch
```

### Database Operations

```bash
# Check database contents
cd backend && npx ts-node check-db.ts

# Run migrations
npm run migrate

# Backup database
./backup.sh                # Linux/Mac
backup.bat                 # Windows

# Restore from SQL export
# See DATABASE.md for detailed instructions
```

---

## 🔍 Important Files & Locations

### Configuration
- **Environment:** `.env.local` (gitignored) - API keys, database path
- **Docker Compose:** `docker-compose.yml` - Container configuration
- **TypeScript Config:** `backend/tsconfig.json`
- **Webpack Config:** `frontend/webpack.config.js`
- **Jest Config:** `backend/jest.config.js`

### Database
- **Location:** `backend/data/progress_tracker.db` (SQLite)
- **Migrations:** `backend/src/database/migrate.ts`
- **Schema:** See `database_export.sql` for current structure
- **Initialization:** `backend/src/database/init.ts`

### API Routes
- **Projects:** `backend/src/routes/projects.ts`
- **Notes:** `backend/src/routes/notes.ts`
- **Todos:** `backend/src/routes/todos.ts`
- **Timelines:** `backend/src/routes/timelines.ts`
- **Reports:** `backend/src/routes/reports.ts`
- **LLM:** `backend/src/routes/llm.ts`
- **Settings:** `backend/src/routes/settings.ts`
- **Coaching:** `backend/src/routes/coaching.ts`

### Services
- **LLM Service:** `backend/src/services/llmService.ts` - OpenRouter integration
- **Email Service:** `backend/src/services/emailService.ts` - SendGrid integration
- **Scheduler:** `backend/src/services/schedulerService.ts` - Cron jobs

---

## 🧪 Testing Guidelines

### Test Organization
- **Unit Tests:** `backend/tests/unit/` - Individual functions/modules
- **Integration Tests:** `backend/tests/integration/` - API endpoints, database
- **E2E Tests:** `backend/tests/e2e/` - Complete workflows

### Testing Principles
1. **Always run tests before committing** changes
2. **Write tests for new features** (TDD encouraged)
3. **Use in-memory SQLite** for test isolation
4. **Mock external APIs** (OpenRouter, SendGrid)
5. **Clean up test data** after each test

### Test Patterns
```typescript
// Unit test example
describe('Service', () => {
  it('should perform action', () => {
    // Arrange
    // Act
    // Assert
  });
});

// Integration test example
describe('API Endpoint', () => {
  beforeEach(() => {
    // Setup test database
  });

  afterEach(() => {
    // Cleanup
  });

  it('should return expected response', async () => {
    const response = await request(app).get('/api/endpoint');
    expect(response.status).toBe(200);
  });
});
```

---

## 🤖 AI Integration Details

### OpenRouter Configuration
- **Model:** `anthropic/claude-3.5-sonnet`
- **API Key:** `OPENROUTER_API_KEY` environment variable
- **Service:** `backend/src/services/llmService.ts`
- **Rate Limiting:** Implemented in service layer

### AI Features
1. **Note Enhancement** - Restructure diary entries professionally
2. **Todo Suggestions** - Generate contextual action items
3. **Timeline Estimation** - Smart milestone date suggestions
4. **Report Generation** - Create professional status/stakeholder reports
5. **AI Coaching** - Personal mentoring and motivation
6. **Insight Extraction** - Identify risks, opportunities, stakeholders

### Customization
- **AI Settings:** Managed via `/api/settings` endpoint
- **System Prompts:** Customizable per user preference
- **Templates:** Role-based (consultant, analyst, PM, technical expert)
- **Communication Style:** Professional, friendly, formal, concise, etc.

---

## 📝 Code Conventions

### TypeScript
- **Strict Mode:** Enabled (`tsconfig.json`)
- **Types:** Define in `backend/src/types/`
- **Interfaces:** Prefer interfaces over types for objects
- **Validation:** Use Zod for runtime validation

### Naming Conventions
- **Files:** `camelCase.ts` for modules, `PascalCase.ts` for classes
- **Variables:** `camelCase`
- **Constants:** `UPPER_SNAKE_CASE`
- **Interfaces:** `PascalCase` (prefix with `I` if needed)
- **Database Tables:** `snake_case`
- **API Routes:** `kebab-case` or `camelCase`

### Error Handling
```typescript
// Consistent error response format
res.status(errorCode).json({
  error: 'Error message',
  details: optionalDetails
});

// Use try-catch for async operations
try {
  const result = await operation();
  res.json(result);
} catch (error) {
  console.error('Operation failed:', error);
  res.status(500).json({ error: 'Internal server error' });
}
```

---

## 🚨 Common Tasks & Quick Commands

### Add a New API Endpoint
1. Create route handler in `backend/src/routes/`
2. Add route to `backend/src/server.ts`
3. Add types to `backend/src/types/`
4. Write tests in `backend/tests/`
5. Update frontend API client if needed

### Add a Database Table
1. Update `backend/src/database/init.ts` with CREATE TABLE
2. Create migration in `backend/src/database/migrate.ts`
3. Add TypeScript types in `backend/src/types/`
4. Test manually and write integration tests

### Modify AI Behavior
1. Edit prompts in `backend/src/services/llmService.ts`
2. Adjust system messages for different features
3. Test with various inputs
4. Consider making it configurable via settings

### Add Frontend Feature
1. Create component in `frontend/src/components/`
2. Import and use in `frontend/src/app.js`
3. Add API calls in `frontend/src/api.js`
4. Style in `frontend/src/styles/`

---

## 🔧 Troubleshooting

### Database Issues
- **Location:** `backend/data/progress_tracker.db`
- **Locked Database:** Check for stale connections, restart backend
- **Missing Tables:** Run migrations (`npm run migrate`)
- **Data Loss:** Restore from backup (see `DATABASE.md`)

### API Issues
- **CORS Errors:** Check `backend/src/server.ts` CORS configuration
- **401 Unauthorized:** Check JWT token validity
- **500 Errors:** Check backend logs: `docker-compose logs backend`

### Docker Issues
- **Container won't start:** Check `docker-compose logs`
- **Port conflicts:** Ensure 8080 and 3060 are available
- **Volume issues:** Check `docker-compose.yml` volume mounts

### AI/LLM Issues
- **No response:** Verify `OPENROUTER_API_KEY` in `.env.local`
- **Rate limiting:** Implement backoff in `llmService.ts`
- **Poor responses:** Adjust system prompts and temperature

---

## ✅ Best Practices for AI-Assisted Development

### When Making Changes
1. **Read existing code first** - Understand patterns before modifying
2. **Run tests** - Ensure nothing breaks (`npm test`)
3. **Check documentation** - Update relevant `.md` files
4. **Follow conventions** - Match existing code style
5. **Test manually** - Start Docker and verify in browser

### When Writing Code
1. **Prefer editing over creating** - Extend existing files when possible
2. **Maintain type safety** - Add proper TypeScript types
3. **Write tests** - Especially for new features or bug fixes
4. **Handle errors** - Add try-catch and meaningful error messages
5. **Log appropriately** - Use `console.log` for debugging, `console.error` for errors

### When Refactoring
1. **Small changes** - Incremental refactoring is safer
2. **Test coverage** - Ensure tests exist before refactoring
3. **Preserve behavior** - Don't change functionality unintentionally
4. **Update docs** - Keep documentation in sync
5. **Commit frequently** - Small, logical commits

### Communication
1. **Be specific** - Provide file paths with line numbers (e.g., `server.ts:42`)
2. **Explain reasoning** - Help user understand why, not just what
3. **Show context** - Include relevant code snippets
4. **Suggest alternatives** - Offer multiple solutions when applicable
5. **Ask when uncertain** - Don't guess critical details

---

## 📚 Documentation References

### Primary Guides
- **README.md** - Project overview, features, setup instructions
- **DATABASE.md** - Complete database operations reference
- **docs/README.md** - Documentation index and navigation

### Specific Topics
- **Testing:** `docs/testing/VSCODE_TESTING_GUIDE.md`
- **Database Scripts:** `docs/database/database-scripts.md`
- **AI Features:** `docs/reference/AI_DEVELOPMENT_PLAN.md`
- **Timeline Features:** `docs/reference/TIMELINE_IMPROVEMENTS.md`

### Historical Context
- **Cleanup Record:** `docs/reference/cleanup-summary-2025-10-06.md`
- **Migration Plans:** `WELLBEING_MODULES_MIGRATION_PLAN.md`
- **Feature Gaps:** `FEATURE_GAP_ANALYSIS.md`
- **Refactoring:** `REFACTORING_RECOMMENDATIONS.md`

---

## 🎯 Project-Specific Context

### User Context
- **Name:** Tim Verhoogt
- **Company:** Evos Amsterdam
- **Role:** Continuous Improvement / Analytics
- **Industry:** Petrochemical storage operations
- **Focus:** ML models, terminal operations, customer service integration

### Feature Priorities
1. **Reliability** - Data persistence and backup are critical
2. **AI Quality** - Accurate, professional AI outputs for management
3. **Simplicity** - Keep UI intuitive, avoid over-engineering
4. **Privacy** - All data local, minimal external dependencies
5. **Automation** - Weekly reports, AI suggestions, smart features

### Deployment Context
- **Environment:** Production Docker containers
- **Hosting:** Private server with Cloudflare + nginx
- **Access:** Password-protected, single-user application
- **Backup:** Manual backups, automated export scripts

---

## 🔐 Security Considerations

### Sensitive Data
- **Never commit:** `.env`, `.env.local`, `*.db` files
- **API Keys:** OpenRouter, SendGrid (environment variables only)
- **Passwords:** Hashed with bcrypt, never plain text
- **JWT Secrets:** Strong random strings in environment

### Best Practices
1. **Validate inputs** - Use Zod schemas for API requests
2. **Sanitize outputs** - Prevent XSS in frontend rendering
3. **Rate limiting** - Implement for AI and email endpoints
4. **SQL injection** - Use parameterized queries (better-sqlite3)
5. **Authentication** - Verify JWT on protected routes

---

## 🚀 Quick Start for New Claude Sessions

```bash
# 1. Verify environment
docker-compose ps
docker-compose logs backend | tail -20

# 2. Check database
cd backend && npx ts-node check-db.ts

# 3. Run tests
cd backend && npm test

# 4. Start development
docker-compose up -d --build

# 5. Access application
# Frontend: http://localhost:8080
# Login: tim.verhoogt / Evos2025!
```

### First Steps Checklist
- [ ] Read `README.md` for project overview
- [ ] Review `DATABASE.md` for database operations
- [ ] Check `docs/README.md` for documentation structure
- [ ] Understand tech stack and architecture
- [ ] Run tests to verify everything works
- [ ] Review recent commits for context
- [ ] Check `.env.local` for required configuration

---

## 📞 Getting Help

### Documentation Hierarchy
1. **Start here:** `README.md` (project overview)
2. **Navigate:** `docs/README.md` (documentation index)
3. **Deep dive:** Topic-specific guides in `docs/`
4. **Reference:** Historical docs in `docs/reference/`

### Common Questions
- **"Where is X stored?"** → Check `DATABASE.md` or `docs/database/`
- **"How do I test Y?"** → Check `docs/testing/`
- **"What does this feature do?"** → Check `README.md` features section
- **"How do I deploy?"** → Check `README.md` deployment section

---

**Last Updated:** 2025-11-17
**Maintained by:** AI-assisted development sessions
**For:** Claude Code and other AI assistants working with this codebase

---

**Remember:** This project is for a single user's continuous improvement work. Keep it simple, reliable, and privacy-focused. When in doubt, prioritize data integrity and professional AI output quality.
