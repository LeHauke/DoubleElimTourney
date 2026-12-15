# Phase 1: Foundation (Weeks 1-3)
## Development Plan - Detailed Implementation Guide

**Duration:** 3 weeks  
**Effort:** 6-9 person-weeks  
**Status:** Ready to Begin

[← Back to Main Plan](DEVELOPMENT_PLAN.md) | [Next: Phase 2 →](DEVELOPMENT_PLAN_PHASE2.md)

---

## Phase Overview

Phase 1 establishes the foundation for the entire project. This includes setting up the development environment, implementing the database schema, and creating the basic API structure with authentication and validation.

### Goals
- Create a working development environment
- Implement complete database schema
- Build RESTful API foundation
- Set up CI/CD pipeline
- Establish coding standards and practices

### Key Deliverables
✅ Working Node.js/Express backend with TypeScript  
✅ React/Vite frontend with TypeScript  
✅ PostgreSQL database with complete schema  
✅ Docker Compose for local development  
✅ CI/CD pipeline configured  
✅ API documentation (Swagger)  
✅ >50% test coverage  

---

## Week 1: Project Setup

### Backend Setup

#### Tasks Checklist

**Project Initialization**
- [ ] Create project directory structure
- [ ] Initialize Node.js project: `npm init -y`
- [ ] Install TypeScript: `npm install -D typescript @types/node`
- [ ] Create `tsconfig.json` with strict mode
- [ ] Install Express: `npm install express` and `npm install -D @types/express`
- [ ] Create folder structure:
  ```
  backend/
  ├── src/
  │   ├── controllers/
  │   ├── services/
  │   ├── models/
  │   ├── middleware/
  │   ├── utils/
  │   ├── routes/
  │   └── index.ts
  ├── tests/
  │   ├── unit/
  │   └── integration/
  ├── prisma/
  │   └── schema.prisma
  ├── package.json
  ├── tsconfig.json
  └── .env.example
  ```

**Express Server Configuration**
- [ ] Create basic Express server in `src/index.ts`
- [ ] Configure port from environment variables
- [ ] Add basic middleware (cors, body-parser, helmet)
- [ ] Create health check endpoint: `GET /health`
- [ ] Test server starts successfully

**Code Quality Tools**
- [ ] Install ESLint: `npm install -D eslint @typescript-eslint/parser @typescript-eslint/eslint-plugin`
- [ ] Create `.eslintrc.json` configuration
- [ ] Install Prettier: `npm install -D prettier eslint-config-prettier`
- [ ] Create `.prettierrc` configuration
- [ ] Install Husky for git hooks: `npm install -D husky lint-staged`
- [ ] Configure pre-commit hooks

**Testing Setup**
- [ ] Install Jest: `npm install -D jest @types/jest ts-jest`
- [ ] Install Supertest: `npm install -D supertest @types/supertest`
- [ ] Create `jest.config.js`
- [ ] Create sample test file
- [ ] Verify tests run: `npm test`

**Environment Configuration**
- [ ] Install dotenv: `npm install dotenv`
- [ ] Create `.env.example` with all required variables:
  ```
  DATABASE_URL=postgresql://user:password@localhost:5432/tournament_db
  JWT_SECRET=your-secret-key-here
  PORT=3000
  NODE_ENV=development
  ```
- [ ] Add `.env` to `.gitignore`
- [ ] Document all environment variables

**Docker Setup**
- [ ] Create `Dockerfile` for backend:
  ```dockerfile
  FROM node:18-alpine
  WORKDIR /app
  COPY package*.json ./
  RUN npm install
  COPY . .
  RUN npm run build
  EXPOSE 3000
  CMD ["npm", "start"]
  ```
- [ ] Create `.dockerignore`
- [ ] Test Docker build locally

**Scripts Configuration**
Add to `package.json`:
```json
{
  "scripts": {
    "dev": "ts-node-dev --respawn src/index.ts",
    "build": "tsc",
    "start": "node dist/index.js",
    "test": "jest",
    "test:watch": "jest --watch",
    "test:coverage": "jest --coverage",
    "lint": "eslint src/**/*.ts",
    "lint:fix": "eslint src/**/*.ts --fix",
    "format": "prettier --write \"src/**/*.ts\""
  }
}
```

---

### Frontend Setup

#### Tasks Checklist

**Project Initialization**
- [ ] Create React project with Vite: `npm create vite@latest frontend -- --template react-ts`
- [ ] Navigate to frontend directory: `cd frontend`
- [ ] Install dependencies: `npm install`
- [ ] Verify app runs: `npm run dev`

**TypeScript Configuration**
- [ ] Review and update `tsconfig.json`
- [ ] Enable strict mode
- [ ] Configure path aliases:
  ```json
  {
    "compilerOptions": {
      "baseUrl": ".",
      "paths": {
        "@/*": ["src/*"],
        "@components/*": ["src/components/*"],
        "@services/*": ["src/services/*"],
        "@utils/*": ["src/utils/*"]
      }
    }
  }
  ```
- [ ] Update `vite.config.ts` for path resolution

**UI Framework Setup (Choose One)**

**Option A: Tailwind CSS**
- [ ] Install Tailwind: `npm install -D tailwindcss postcss autoprefixer`
- [ ] Initialize Tailwind: `npx tailwindcss init -p`
- [ ] Configure `tailwind.config.js`
- [ ] Add Tailwind directives to `src/index.css`
- [ ] Test with sample component

**Option B: Material-UI**
- [ ] Install MUI: `npm install @mui/material @emotion/react @emotion/styled`
- [ ] Install icons: `npm install @mui/icons-material`
- [ ] Create theme configuration
- [ ] Wrap app with ThemeProvider
- [ ] Test with sample component

**Routing Setup**
- [ ] Install React Router: `npm install react-router-dom`
- [ ] Create route structure in `src/routes/`
- [ ] Set up main routes:
  - `/` - Home/Landing
  - `/admin` - Admin Dashboard
  - `/tournament/:id` - Spectator View
- [ ] Create route constants file

**State Management Setup (Choose One)**

**Option A: Redux Toolkit**
- [ ] Install Redux Toolkit: `npm install @reduxjs/toolkit react-redux`
- [ ] Create store structure in `src/store/`
- [ ] Create slices for: tournaments, fighters, matches
- [ ] Configure store
- [ ] Wrap app with Provider

**Option B: Zustand**
- [ ] Install Zustand: `npm install zustand`
- [ ] Create stores in `src/stores/`
- [ ] Create stores for: tournaments, fighters, matches
- [ ] Test store functionality

**Code Quality Tools**
- [ ] Install ESLint: `npm install -D eslint @typescript-eslint/parser @typescript-eslint/eslint-plugin`
- [ ] Install Prettier: `npm install -D prettier eslint-config-prettier`
- [ ] Create `.eslintrc.json` and `.prettierrc`
- [ ] Configure import sorting
- [ ] Set up pre-commit hooks

**Project Structure**
Create folder structure:
```
frontend/
├── src/
│   ├── components/
│   │   ├── layout/
│   │   ├── forms/
│   │   ├── cards/
│   │   └── common/
│   ├── pages/
│   │   ├── admin/
│   │   └── spectator/
│   ├── services/
│   │   └── api/
│   ├── store/ (or stores/)
│   ├── utils/
│   ├── types/
│   ├── App.tsx
│   └── main.tsx
├── public/
├── tests/
├── package.json
└── vite.config.ts
```

**Environment Configuration**
- [ ] Create `.env.example`:
  ```
  VITE_API_URL=http://localhost:3000
  VITE_WS_URL=ws://localhost:3000
  ```
- [ ] Add `.env` to `.gitignore`
- [ ] Document environment variables

---

### DevOps Setup

#### Tasks Checklist

**Git Repository**
- [ ] Initialize Git repository: `git init`
- [ ] Create `.gitignore` for Node.js and React
- [ ] Create initial commit
- [ ] Create GitHub/GitLab repository
- [ ] Push to remote: `git remote add origin <url>`
- [ ] Set up branch protection rules:
  - Require PR reviews
  - Require status checks
  - No direct pushes to main

**GitHub Actions / GitLab CI**

**Backend CI Workflow** (`.github/workflows/backend-ci.yml`):
```yaml
name: Backend CI

on:
  push:
    branches: [ main, develop ]
  pull_request:
    branches: [ main, develop ]

jobs:
  test:
    runs-on: ubuntu-latest
    
    services:
      postgres:
        image: postgres:14
        env:
          POSTGRES_PASSWORD: postgres
        options: >-
          --health-cmd pg_isready
          --health-interval 10s
          --health-timeout 5s
          --health-retries 5
    
    steps:
    - uses: actions/checkout@v3
    - uses: actions/setup-node@v3
      with:
        node-version: '18'
    - run: cd backend && npm ci
    - run: cd backend && npm run lint
    - run: cd backend && npm test
    - run: cd backend && npm run build
```

**Frontend CI Workflow** (`.github/workflows/frontend-ci.yml`):
```yaml
name: Frontend CI

on:
  push:
    branches: [ main, develop ]
  pull_request:
    branches: [ main, develop ]

jobs:
  test:
    runs-on: ubuntu-latest
    
    steps:
    - uses: actions/checkout@v3
    - uses: actions/setup-node@v3
      with:
        node-version: '18'
    - run: cd frontend && npm ci
    - run: cd frontend && npm run lint
    - run: cd frontend && npm test
    - run: cd frontend && npm run build
```

**Docker Compose Configuration**

Create `docker-compose.yml` in project root:
```yaml
version: '3.8'

services:
  postgres:
    image: postgres:14-alpine
    environment:
      POSTGRES_USER: tournament_user
      POSTGRES_PASSWORD: tournament_pass
      POSTGRES_DB: tournament_db
    ports:
      - "5432:5432"
    volumes:
      - postgres_data:/var/lib/postgresql/data
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U tournament_user"]
      interval: 10s
      timeout: 5s
      retries: 5

  backend:
    build:
      context: ./backend
      dockerfile: Dockerfile
    ports:
      - "3000:3000"
    environment:
      DATABASE_URL: postgresql://tournament_user:tournament_pass@postgres:5432/tournament_db
      JWT_SECRET: dev-secret-key
      NODE_ENV: development
    depends_on:
      postgres:
        condition: service_healthy
    volumes:
      - ./backend:/app
      - /app/node_modules
    command: npm run dev

  frontend:
    build:
      context: ./frontend
      dockerfile: Dockerfile
    ports:
      - "5173:5173"
    environment:
      VITE_API_URL: http://localhost:3000
      VITE_WS_URL: ws://localhost:3000
    volumes:
      - ./frontend:/app
      - /app/node_modules
    command: npm run dev

volumes:
  postgres_data:
```

**Environment Setup**
- [ ] Create `docker-compose.dev.yml` for development overrides
- [ ] Create `docker-compose.prod.yml` for production
- [ ] Document Docker commands in README

**Code Review Process**
- [ ] Create PR template (`.github/pull_request_template.md`):
  ```markdown
  ## Description
  Brief description of changes
  
  ## Type of Change
  - [ ] Bug fix
  - [ ] New feature
  - [ ] Breaking change
  - [ ] Documentation update
  
  ## Testing
  - [ ] Unit tests pass
  - [ ] Integration tests pass
  - [ ] Manual testing completed
  
  ## Checklist
  - [ ] Code follows style guidelines
  - [ ] Self-review completed
  - [ ] Comments added for complex code
  - [ ] Documentation updated
  - [ ] No new warnings generated
  ```
- [ ] Define review guidelines document
- [ ] Set up required reviewers

---

### Week 1 Deliverables

**Completed Items:**
- ✅ Backend project initialized with TypeScript
- ✅ Frontend project initialized with React + Vite
- ✅ Docker Compose configuration working
- ✅ CI/CD pipelines configured
- ✅ Code quality tools set up
- ✅ Development environment documented

**Verification:**
- [ ] `docker-compose up` starts all services
- [ ] Backend health check responds: `curl http://localhost:3000/health`
- [ ] Frontend loads in browser: `http://localhost:5173`
- [ ] CI pipeline runs successfully on push
- [ ] Linting and formatting work correctly

---

## Week 2: Database Setup

### PostgreSQL Configuration

#### Tasks Checklist

**Database Installation**
- [ ] Verify PostgreSQL 14+ running in Docker
- [ ] Test connection: `psql -h localhost -U tournament_user -d tournament_db`
- [ ] Create database if not exists
- [ ] Configure connection pooling parameters

**Prisma ORM Setup**
- [ ] Install Prisma: `npm install prisma @prisma/client`
- [ ] Install Prisma CLI: `npm install -D prisma`
- [ ] Initialize Prisma: `npx prisma init`
- [ ] Configure `prisma/schema.prisma` with PostgreSQL datasource

**Database Schema Implementation**

Create complete schema in `prisma/schema.prisma`:

```prisma
generator client {
  provider = "prisma-client-js"
}

datasource db {
  provider = "postgresql"
  url      = env("DATABASE_URL")
}

model Tournament {
  id                   String    @id @default(uuid())
  name                 String
  status               TournamentStatus @default(SETUP)
  pairingStrategy      PairingStrategy
  currentRound         Int       @default(0)
  winnersBracketRound  Int       @default(0)
  losersBracketRound   Int       @default(0)
  settings             Json      @default("{\"targetSize\": 16, \"bracketSize\": 16, \"allowRematches\": false, \"byeDistribution\": \"auto\", \"visualizationMode\": \"full\"}")
  createdAt            DateTime  @default(now())
  startedAt            DateTime?
  completedAt          DateTime?
  championId           String?
  
  fighters             Fighter[]
  matches              Match[]
  matchHistory         MatchHistory[]
  champion             Fighter?  @relation("TournamentChampion", fields: [championId], references: [id])
  
  @@index([status])
  @@index([createdAt])
}

model Fighter {
  id              String        @id @default(uuid())
  tournamentId    String
  name            String
  fighterNumber   Int
  fighterType     FighterType   @default(TOURNAMENT)
  ranking         Int?
  isChivalry      Boolean       @default(false)
  notes           String?
  status          FighterStatus @default(ACTIVE)
  currentBracket  BracketType   @default(WINNERS)
  losses          Int           @default(0)
  wins            Int           @default(0)
  createdAt       DateTime      @default(now())
  
  tournament      Tournament    @relation(fields: [tournamentId], references: [id], onDelete: Cascade)
  matchesAsFighter1 Match[]     @relation("Fighter1")
  matchesAsFighter2 Match[]     @relation("Fighter2")
  matchesAsWinner Match[]       @relation("Winner")
  matchesAsLoser  Match[]       @relation("Loser")
  matchesAsBye    Match[]       @relation("ByeFighter")
  championOf      Tournament[]  @relation("TournamentChampion")
  matchHistory1   MatchHistory[] @relation("MatchHistoryFighter1")
  matchHistory2   MatchHistory[] @relation("MatchHistoryFighter2")
  
  @@unique([tournamentId, fighterNumber])
  @@unique([tournamentId, name])
  @@index([tournamentId, fighterType])
  @@index([tournamentId, status])
  @@index([tournamentId, currentBracket])
  @@index([tournamentId, ranking])
}

model Match {
  id              String        @id @default(uuid())
  tournamentId    String
  matchNumber     Int
  round           Int
  bracketType     BracketType
  stage           MatchStage
  fighter1Id      String?
  fighter2Id      String?
  winnerId        String?
  loserId         String?
  status          MatchStatus   @default(PENDING)
  isByeFight      Boolean       @default(false)
  isByePairing    Boolean       @default(false)
  byeFighterId    String?
  actualOutcome   String?
  notes           String?
  createdAt       DateTime      @default(now())
  completedAt     DateTime?
  
  tournament      Tournament    @relation(fields: [tournamentId], references: [id], onDelete: Cascade)
  fighter1        Fighter?      @relation("Fighter1", fields: [fighter1Id], references: [id], onDelete: SetNull)
  fighter2        Fighter?      @relation("Fighter2", fields: [fighter2Id], references: [id], onDelete: SetNull)
  winner          Fighter?      @relation("Winner", fields: [winnerId], references: [id], onDelete: SetNull)
  loser           Fighter?      @relation("Loser", fields: [loserId], references: [id], onDelete: SetNull)
  byeFighter      Fighter?      @relation("ByeFighter", fields: [byeFighterId], references: [id], onDelete: SetNull)
  matchHistory    MatchHistory[]
  
  @@unique([tournamentId, matchNumber])
  @@index([tournamentId, round])
  @@index([tournamentId, bracketType])
  @@index([tournamentId, status])
  @@index([fighter1Id, fighter2Id])
}

model MatchHistory {
  id              String        @id @default(uuid())
  tournamentId    String
  matchId         String
  fighter1Id      String
  fighter2Id      String
  round           Int
  bracketType     String
  createdAt       DateTime      @default(now())
  
  tournament      Tournament    @relation(fields: [tournamentId], references: [id], onDelete: Cascade)
  match           Match         @relation(fields: [matchId], references: [id], onDelete: Cascade)
  fighter1        Fighter       @relation("MatchHistoryFighter1", fields: [fighter1Id], references: [id], onDelete: Cascade)
  fighter2        Fighter       @relation("MatchHistoryFighter2", fields: [fighter2Id], references: [id], onDelete: Cascade)
  
  @@unique([tournamentId, fighter1Id, fighter2Id, matchId])
  @@index([tournamentId])
  @@index([tournamentId, fighter1Id, fighter2Id])
}

enum TournamentStatus {
  SETUP
  IN_PROGRESS
  COMPLETED
}

enum PairingStrategy {
  RANDOM
  PRECEDENCE
  CHALLENGE
}

enum FighterType {
  TOURNAMENT
  BYE
}

enum FighterStatus {
  ACTIVE
  ELIMINATED
  CHAMPION
  BYE
}

enum BracketType {
  WINNERS
  LOSERS
  ELIMINATED
  NONE
}

enum MatchStatus {
  PENDING
  IN_PROGRESS
  COMPLETED
}

enum MatchStage {
  INITIAL
  SWEET_16
  ELITE_8
  SEMI_FINALS
  FINALS
  GRAND_FINALS
}
```

**Database Migrations**
- [ ] Generate initial migration: `npx prisma migrate dev --name init`
- [ ] Verify migration applied successfully
- [ ] Generate Prisma Client: `npx prisma generate`
- [ ] Test database connection in code

**Database Functions and Triggers**

Create SQL file `prisma/migrations/add_functions.sql`:

```sql
-- Auto-generate fighter numbers
CREATE OR REPLACE FUNCTION generate_fighter_number()
RETURNS TRIGGER AS $$
BEGIN
    IF NEW."fighterNumber" IS NULL THEN
        SELECT COALESCE(MAX("fighterNumber"), 0) + 1
        INTO NEW."fighterNumber"
        FROM "Fighter"
        WHERE "tournamentId" = NEW."tournamentId";
    END IF;
    RETURN NEW;
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER set_fighter_number
    BEFORE INSERT ON "Fighter"
    FOR EACH ROW
    EXECUTE FUNCTION generate_fighter_number();

-- Auto-create match history
CREATE OR REPLACE FUNCTION create_match_history()
RETURNS TRIGGER AS $$
BEGIN
    IF NEW.status = 'COMPLETED' AND NEW."isByeFight" = false THEN
        INSERT INTO "MatchHistory" (
            id,
            "tournamentId",
            "matchId",
            "fighter1Id",
            "fighter2Id",
            round,
            "bracketType",
            "createdAt"
        ) VALUES (
            gen_random_uuid(),
            NEW."tournamentId",
            NEW.id,
            LEAST(NEW."fighter1Id", NEW."fighter2Id"),
            GREATEST(NEW."fighter1Id", NEW."fighter2Id"),
            NEW.round,
            NEW."bracketType"::text,
            NOW()
        )
        ON CONFLICT DO NOTHING;
    END IF;
    RETURN NEW;
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER record_match_history
    AFTER UPDATE ON "Match"
    FOR EACH ROW
    WHEN (NEW.status = 'COMPLETED' AND OLD.status != 'COMPLETED')
    EXECUTE FUNCTION create_match_history();
```

- [ ] Apply functions: `psql -h localhost -U tournament_user -d tournament_db -f prisma/migrations/add_functions.sql`
- [ ] Verify triggers work with test data

**Database Indexes**

Additional indexes are already included in Prisma schema. Verify with:
- [ ] Check indexes: `\di` in psql
- [ ] Analyze query performance with EXPLAIN
- [ ] Add additional indexes if needed

**Seed Data Scripts**

Create `prisma/seed.ts`:

```typescript
import { PrismaClient } from '@prisma/client';

const prisma = new PrismaClient();

async function main() {
  // Create sample tournament
  const tournament = await prisma.tournament.create({
    data: {
      name: 'Test Tournament',
      pairingStrategy: 'RANDOM',
      status: 'SETUP',
    },
  });

  // Create sample fighters
  const fighters = [];
  for (let i = 1; i <= 16; i++) {
    fighters.push({
      name: `Fighter ${i}`,
      tournamentId: tournament.id,
      fighterType: 'TOURNAMENT',
      isChivalry: i % 3 === 0,
      ranking: i,
    });
  }

  await prisma.fighter.createMany({
    data: fighters,
  });

  console.log('Seed data created successfully');
}

main()
  .catch((e) => {
    console.error(e);
    process.exit(1);
  })
  .finally(async () => {
    await prisma.$disconnect();
  });
```

- [ ] Add seed script to `package.json`:
  ```json
  {
    "prisma": {
      "seed": "ts-node prisma/seed.ts"
    }
  }
  ```
- [ ] Run seed: `npx prisma db seed`
- [ ] Verify data in database

**Database Utility Functions**

Create `src/utils/database.ts`:

```typescript
import { PrismaClient } from '@prisma/client';

const prisma = new PrismaClient({
  log: process.env.NODE_ENV === 'development' ? ['query', 'error', 'warn'] : ['error'],
});

export default prisma;

export async function connectDatabase() {
  try {
    await prisma.$connect();
    console.log('Database connected successfully');
  } catch (error) {
    console.error('Database connection failed:', error);
    process.exit(1);
  }
}

export async function disconnectDatabase() {
  await prisma.$disconnect();
}
```

- [ ] Import and use in `src/index.ts`
- [ ] Test connection on server start

**Backup Strategy**

Create backup script `scripts/backup-db.sh`:

```bash
#!/bin/bash
TIMESTAMP=$(date +%Y%m%d_%H%M%S)
BACKUP_DIR="./backups"
mkdir -p $BACKUP_DIR

docker exec tournament-postgres pg_dump -U tournament_user tournament_db > "$BACKUP_DIR/backup_$TIMESTAMP.sql"

echo "Backup created: $BACKUP_DIR/backup_$TIMESTAMP.sql"
```

- [ ] Make script executable: `chmod +x scripts/backup-db.sh`
- [ ] Test backup script
- [ ] Document backup/restore procedures

---

### Week 2 Deliverables

**Completed Items:**
- ✅ PostgreSQL database running
- ✅ Prisma ORM configured
- ✅ Complete database schema implemented
- ✅ Migrations created and applied
- ✅ Triggers and functions working
- ✅ Seed data scripts created
- ✅ Database utilities implemented
- ✅ Backup strategy documented

**Verification:**
- [ ] Database schema matches requirements
- [ ] All tables created successfully
- [ ] Triggers fire correctly
- [ ] Seed data loads without errors
- [ ] Prisma Client generates successfully
- [ ] Connection from backend works

---

## Week 3: Basic API Structure

### API Foundation

#### Tasks Checklist

**Route Structure**

Create route files in `src/routes/`:

**`src/routes/index.ts`** (Main router):
```typescript
import express from 'express';
import tournamentRoutes from './tournament.routes';
import fighterRoutes from './fighter.routes';
import matchRoutes from './match.routes';
import bracketRoutes from './bracket.routes';
import pairingRoutes from './pairing.routes';

const router = express.Router();

router.use('/tournaments', tournamentRoutes);
router.use('/tournaments/:tournamentId/fighters', fighterRoutes);
router.use('/tournaments/:tournamentId/matches', matchRoutes);
router.use('/tournaments/:tournamentId/bracket', bracketRoutes);
router.use('/tournaments/:tournamentId/pairings', pairingRoutes);

export default router;
```

- [ ] Create `tournament.routes.ts`
- [ ] Create `fighter.routes.ts`
- [ ] Create `match.routes.ts`
- [ ] Create `bracket.routes.ts`
- [ ] Create `pairing.routes.ts`
- [ ] Mount routes in main app

**JWT Authentication**

Install dependencies:
```bash
npm install jsonwebtoken bcrypt
npm install -D @types/jsonwebtoken @types/bcrypt
```

Create `src/middleware/auth.ts`:
```typescript
import { Request, Response, NextFunction } from 'express';
import jwt from 'jsonwebtoken';

export interface AuthRequest extends Request {
  user?: {
    id: string;
    role: string;
  };
}

export const authenticate = (req: AuthRequest, res: Response, next: NextFunction) => {
  try {
    const token = req.headers.authorization?.split(' ')[1];
    
    if (!token) {
      return res.status(401).json({ error: 'No token provided' });
    }
    
    const decoded = jwt.verify(token, process.env.JWT_SECRET!) as any;
    req.user = decoded;
    next();
  } catch (error) {
    return res.status(401).json({ error: 'Invalid token' });
  }
};

export const requireAdmin = (req: AuthRequest, res: Response, next: NextFunction) => {
  if (req.user?.role !== 'admin') {
    return res.status(403).json({ error: 'Admin access required' });
  }
  next();
};

export const generateToken = (userId: string, role: string): string => {
  return jwt.sign({ id: userId, role }, process.env.JWT_SECRET!, {
    expiresIn: '24h',
  });
};
```

- [ ] Implement authentication middleware
- [ ] Create token generation utility
- [ ] Add role-based authorization
- [ ] Test authentication flow

**Request Validation**

Install Zod:
```bash
npm install zod
```

Create validation schemas in `src/validators/`:

**`src/validators/tournament.validator.ts`**:
```typescript
import { z } from 'zod';

export const createTournamentSchema = z.object({
  body: z.object({
    name: z.string().min(1).max(255),
    pairingStrategy: z.enum(['RANDOM', 'PRECEDENCE', 'CHALLENGE']),
  }),
});

export const updateTournamentSchema = z.object({
  body: z.object({
    name: z.string().min(1).max(255).optional(),
    status: z.enum(['SETUP', 'IN_PROGRESS', 'COMPLETED']).optional(),
  }),
});
```

Create validation middleware `src/middleware/validate.ts`:
```typescript
import { Request, Response, NextFunction } from 'express';
import { AnyZodObject, ZodError } from 'zod';

export const validate = (schema: AnyZodObject) => {
  return async (req: Request, res: Response, next: NextFunction) => {
    try {
      await schema.parseAsync({
        body: req.body,
        query: req.query,
        params: req.params,
      });
      next();
    } catch (error) {
      if (error instanceof ZodError) {
        return res.status(400).json({
          error: 'Validation failed',
          details: error.errors,
        });
      }
      next(error);
    }
  };
};
```

- [ ] Create validation schemas for all entities
- [ ] Implement validation middleware
- [ ] Apply to all routes
- [ ] Test validation errors

**Error Handling**

Create `src/middleware/errorHandler.ts`:
```typescript
import { Request, Response, NextFunction } from 'express';

export class AppError extends Error {
  constructor(
    public statusCode: number,
    public message: string,
    public isOperational = true
  ) {
    super(message);
    Object.setPrototypeOf(this, AppError.prototype);
  }
}

export const errorHandler = (
  err: Error,
  req: Request,
  res: Response,
  next: NextFunction
) => {
  if (err instanceof AppError) {
    return res.status(err.statusCode).json({
      error: err.message,
      ...(process.env.NODE_ENV === 'development' && { stack: err.stack }),
    });
  }
  
  console.error('Unexpected error:', err);
  
  return res.status(500).json({
    error: 'Internal server error',
    ...(process.env.NODE_ENV === 'development' && { 
      message: err.message,
      stack: err.stack 
    }),
  });
};

export const notFoundHandler = (req: Request, res: Response) => {
  res.status(404).json({ error: 'Route not found' });
};
```

- [ ] Create custom error classes
- [ ] Implement global error handler
- [ ] Add 404 handler
- [ ] Test error responses

**Logging**

Install Winston:
```bash
npm install winston
```

Create `src/utils/logger.ts`:
```typescript
import winston from 'winston';

const logger = winston.createLogger({
  level: process.env.LOG_LEVEL || 'info',
  format: winston.format.combine(
    winston.format.timestamp(),
    winston.format.errors({ stack: true }),
    winston.format.json()
  ),
  transports: [
    new winston.transports.File({ filename: 'logs/error.log', level: 'error' }),
    new winston.transports.File({ filename: 'logs/combined.log' }),
  ],
});

if (process.env.NODE_ENV !== 'production') {
  logger.add(new winston.transports.Console({
    format: winston.format.combine(
      winston.format.colorize(),
      winston.format.simple()
    ),
  }));
}

export default logger;
```

Create request logging middleware `src/middleware/requestLogger.ts`:
```typescript
import { Request, Response, NextFunction } from 'express';
import logger from '../utils/logger';

export const requestLogger = (req: Request, res: Response, next: NextFunction) => {
  const start = Date.now();
  
  res.on('finish', () => {
    const duration = Date.now() - start;
    logger.info({
      method: req.method,
      url: req.url,
      status: res.statusCode,
      duration: `${duration}ms`,
      ip: req.ip,
    });
  });
  
  next();
};
```

- [ ] Configure Winston logger
- [ ] Add request logging middleware
- [ ] Create log directory
- [ ] Test logging output

**CORS Configuration**

Install CORS:
```bash
npm install cors
npm install -D @types/cors
```

Configure in `src/index.ts`:
```typescript
import cors from 'cors';

const corsOptions = {
  origin: process.env.ALLOWED_ORIGINS?.split(',') || ['http://localhost:5173'],
  credentials: true,
  optionsSuccessStatus: 200,
};

app.use(cors(corsOptions));
```

- [ ] Configure CORS middleware
- [ ] Set allowed origins from environment
- [ ] Enable credentials
- [ ] Test CORS from frontend

**API Documentation (Swagger)**

Install Swagger:
```bash
npm install swagger-jsdoc swagger-ui-express
npm install -D @types/swagger-jsdoc @types/swagger-ui-express
```

Create `src/config/swagger.ts`:
```typescript
import swaggerJsdoc from 'swagger-jsdoc';

const options = {
  definition: {
    openapi: '3.0.0',
    info: {
      title: 'Tournament Management API',
      version: '1.0.0',
      description: 'API for SCA Heavy Combat Tournament System',
    },
    servers: [
      {
        url: 'http://localhost:3000',
        description: 'Development server',
      },
    ],
    components: {
      securitySchemes: {
        bearerAuth: {
          type: 'http',
          scheme: 'bearer',
          bearerFormat: 'JWT',
        },
      },
    },
  },
  apis: ['./src/routes/*.ts'],
};

export const swaggerSpec = swaggerJsdoc(options);
```

Add to `src/index.ts`:
```typescript
import swaggerUi from 'swagger-ui-express';
import { swaggerSpec } from './config/swagger';

app.use('/api-docs', swaggerUi.serve, swaggerUi.setup(swaggerSpec));
```

- [ ] Configure Swagger
- [ ] Add JSDoc comments to routes
- [ ] Test Swagger UI at `/api-docs`
- [ ] Document all endpoints

**Rate Limiting**

Install rate limiter:
```bash
npm install express-rate-limit
```

Create `src/middleware/rateLimiter.ts`:
```typescript
import rateLimit from 'express-rate-limit';

export const apiLimiter = rateLimit({
  windowMs: 15 * 60 * 1000, // 15 minutes
  max: 100, // Limit each IP to 100 requests per windowMs
  message: 'Too many requests from this IP, please try again later.',
});

export const authLimiter = rateLimit({
  windowMs: 15 * 60 * 1000,
  max: 5, // Limit auth attempts
  message: 'Too many authentication attempts, please try again later.',
});
```

- [ ] Configure rate limiters
- [ ] Apply to routes
- [ ] Test rate limiting
- [ ] Add rate limit headers

**Health Check Endpoints**

Create `src/routes/health.routes.ts`:
```typescript
import express from 'express';
import prisma from '../utils/database';

const router = express.Router();

router.get('/health', (req, res) => {
  res.json({ status: 'ok', timestamp: new Date().toISOString() });
});

router.get('/health/db', async (req, res) => {
  try {
    await prisma.$queryRaw`SELECT 1`;
    res.json({ status: 'ok', database: 'connected' });
  } catch (error) {
    res.status(503).json({ status: 'error', database: 'disconnected' });
  }
});

export default router;
```

- [ ] Create health check routes
- [ ] Add database connectivity check
- [ ] Test health endpoints
- [ ] Document for monitoring

**API Integration Tests**

Create `tests/integration/api.test.ts`:
```typescript
import request from 'supertest';
import app from '../../src/index';
import prisma from '../../src/utils/database';

describe('API Integration Tests', () => {
  beforeAll(async () => {
    // Setup test database
  });

  afterAll(async () => {
    await prisma.$disconnect();
  });

  describe('Health Endpoints', () => {
    it('should return health status', async () => {
      const response = await request(app).get('/health');
      expect(response.status).toBe(200);
      expect(response.body.status).toBe('ok');
    });
  });

  describe('Authentication', () => {
    it('should reject requests without token', async () => {
      const response = await request(app).get('/api/tournaments');
      expect(response.status).toBe(401);
    });
  });

  describe('Validation', () => {
    it('should validate request body', async () => {
      const response = await request(app)
        .post('/api/tournaments')
        .send({ name: '' }); // Invalid
      expect(response.status).toBe(400);
    });
  });
});
```

- [ ] Write integration tests for API
- [ ] Test authentication
- [ ] Test validation
- [ ] Test error handling
- [ ] Achieve >50% coverage

---

### Week 3 Deliverables

**Completed Items:**
- ✅ Complete route structure
- ✅ JWT authentication implemented
- ✅ Request validation with Zod
- ✅ Global error handling
- ✅ Logging with Winston
- ✅ CORS configured
- ✅ Swagger documentation
- ✅ Rate limiting
- ✅ Health check endpoints
- ✅ API integration tests (>50% coverage)

**Verification:**
- [ ] All routes defined and documented
- [ ] Authentication works correctly
- [ ] Validation catches invalid requests
- [ ] Errors handled gracefully
- [ ] Logs written correctly
- [ ] CORS allows frontend requests
- [ ] Swagger UI accessible
- [ ] Rate limiting works
- [ ] Health checks respond
- [ ] Tests pass

---

## Phase 1 Completion Checklist

### Final Verification

- [ ] **Development Environment**
  - [ ] Docker Compose starts all services
  - [ ] Backend runs on port 3000
  - [ ] Frontend runs on port 5173
  - [ ] PostgreSQL accessible on port 5432

- [ ] **Database**
  - [ ] Schema matches requirements
  - [ ] Migrations applied successfully
  - [ ] Triggers and functions working
  - [ ] Seed data loads correctly
  - [ ] Prisma Client generated

- [ ] **API**
  - [ ] All routes defined
  - [ ] Authentication working
  - [ ] Validation working
  - [ ] Error handling working
  - [ ] Logging working
  - [ ] Documentation complete

- [ ] **Testing**
  - [ ] Unit tests pass
  - [ ] Integration tests pass
  - [ ] >50% code coverage
  - [ ] CI pipeline green

- [ ] **Documentation**
  - [ ] README updated
  - [ ] API documented in Swagger
  - [ ] Environment variables documented
  - [ ] Setup instructions clear

### Success Metrics

- ✅ All services start with `docker-compose up`
- ✅ Health check returns 200 OK
- ✅ Database connection successful
- ✅ API responds to requests
- ✅ Frontend loads in browser
- ✅ CI/CD pipeline passes
- ✅ Test coverage >50%

---

## Next Steps

**Ready for Phase 2?** Proceed to [Phase 2: Core Features →](DEVELOPMENT_PLAN_PHASE2.md)

**Need Help?**
- Review [ARCHITECTURE.md](ARCHITECTURE.md) for system design
- Check [DATABASE_SCHEMA.md](DATABASE_SCHEMA.md) for schema details
- Consult [REQUIREMENTS.md](REQUIREMENTS.md) for functional requirements

---

[← Back to Main Plan](DEVELOPMENT_PLAN.md) | [Next: Phase 2 →](DEVELOPMENT_PLAN_PHASE2.md)