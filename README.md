# SCA Heavy Combat Double Elimination Tournament System

A comprehensive web-based tournament management system designed specifically for SCA (Society for Creative Anachronism) heavy combat tournaments. This system manages fighter registration, bracket generation with multiple pairing strategies, real-time match scoring, and complete double elimination bracket progression with support for tournaments ranging from 2 to 128 fighters.

[![License](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)
[![Version](https://img.shields.io/badge/version-2.0-green.svg)](REQUIREMENTS.md)
[![Status](https://img.shields.io/badge/status-Planning%20Complete-yellow.svg)](IMPLEMENTATION_ROADMAP.md)

---

## 📋 Table of Contents

- [Overview](#-overview)
- [Key Features](#-key-features)
- [Documentation](#-documentation)
- [Technology Stack](#-technology-stack)
- [Getting Started](#-getting-started)
- [Usage Guide](#-usage-guide)
- [Development](#-development)
- [Testing](#-testing)
- [Deployment](#-deployment)
- [Contributing](#-contributing)
- [License](#-license)

---

## 🎯 Overview

This tournament management system provides a complete solution for running SCA heavy combat tournaments with the following capabilities:

### Dynamic Bracket Sizing
- **2-16 fighters** → 16-fighter bracket (Sweet 16 format)
- **17-32 fighters** → 32-fighter bracket (Round of 32 → Sweet 16)
- **33-64 fighters** → 64-fighter bracket (Round of 64 → Round of 32 → Sweet 16)
- **65-128 fighters** → 128-fighter bracket (Round of 128 → Round of 64 → Round of 32 → Sweet 16)

### Core Capabilities
- **Fighter Management** with Chivalry status tracking and fighter types (tournament/bye)
- **Three Pairing Strategies**: Random, Precedence-based, and Challenge-based
- **Intelligent Bye System** with actual matches against designated bye fighters
- **Bye-Pairing Feature** for handling insufficient bye fighters
- **Double Elimination Bracket** with Winner's and Loser's brackets
- **Rematch Prevention** throughout the tournament
- **Real-time Updates** for live scoring and bracket progression
- **Adaptive Visualization** optimized for different tournament sizes

---

## 🎯 Key Features

### 1. Fighter Management

#### Registration System
- Register fighters with name, auto-generated ID, fighter type, ranking, Chivalry status, and notes
- Support for two fighter types:
  - **Tournament fighters**: Compete to progress through the bracket and win
  - **Bye fighters**: Provide combat experience but do not advance
- Edit and manage fighter information before tournament start
- Support for up to 128 tournament fighters plus bye fighters as needed

### 2. Pairing Strategies

#### Random Pairing
- Randomly pairs fighters for the initial round
- Distributes byes randomly among fighters
- Re-randomize option available before tournament start

#### Precedence-Based Pairing
- Pairs based on manual seeding/ranking
- Higher seeds face lower seeds (traditional tournament seeding)
- Top seeds receive byes when needed
- Respects fighter hierarchy and experience

#### Challenge-Based Pairing
- Fighters select their opponents for the first round
- Tracks challenges and prevents duplicates
- Auto-pairs unchallenged fighters
- Flexible and fighter-driven format

### 3. Intelligent Bye System

#### Bye Fights
- Bye fights are **actual combat matches** against designated bye fighters
- Tournament fighters automatically advance regardless of fight outcome
- Bye fighters provide valuable combat experience but never progress
- Actual fight outcomes recorded for reference and assessment
- Bye fights distributed across rounds as needed to reach target bracket size

#### Bye-Pairing Feature
When there are insufficient designated bye fighters:
- System automatically detects the shortage
- Pairs two tournament fighters who would have received byes
- **Both fighters advance** to the next round regardless of outcome
- Both fighters receive a win in their statistics
- Actual match outcome recorded for reference
- Clearly marked and distinguished from regular matches

### 4. Double Elimination Bracket

#### Winner's Bracket
Progression varies by tournament size:
- **16-fighter**: Sweet 16 → Elite 8 → Semi-Finals → Finals
- **32-fighter**: Round of 32 → Sweet 16 → Elite 8 → Semi-Finals → Finals
- **64-fighter**: Round of 64 → Round of 32 → Sweet 16 → Elite 8 → Semi-Finals → Finals
- **128-fighter**: Round of 128 → Round of 64 → Round of 32 → Sweet 16 → Elite 8 → Semi-Finals → Finals

#### Loser's Bracket
- Parallel bracket for fighters with one loss
- Multiple rounds to determine loser's champion
- Elimination after second loss
- Feeds into Grand Finals

#### Grand Finals
- Winner's champion vs Loser's champion
- Bracket reset if loser's champion wins
- Determines tournament champion

### 5. Rematch Prevention
- Tracks all matchups within tournament
- Prevents unnecessary rematches
- Only allows rematches when mathematically necessary
- Visual indication when rematch is unavoidable

### 6. Real-time Updates
- WebSocket-based live updates
- Bracket updates within 1-2 seconds based on tournament size
- Synchronized across all viewers
- Optimistic UI updates for instant feedback

### 7. Adaptive Visualization
- **Small tournaments (≤32)**: Full bracket view with animations and detailed match cards
- **Medium tournaments (33-64)**: Focused view with collapsible completed rounds
- **Large tournaments (65-128)**: Compact view with minimap navigation and virtual scrolling
- **Mobile**: Responsive list view with expandable match details

---

## 📚 Documentation

### Core Documents

| Document | Description |
|----------|-------------|
| **[REQUIREMENTS.md](REQUIREMENTS.md)** | Complete functional and non-functional requirements, including 128-fighter support |
| **[ARCHITECTURE.md](ARCHITECTURE.md)** | System architecture, technology stack, component design, and performance optimization |
| **[DATABASE_SCHEMA.md](DATABASE_SCHEMA.md)** | Database design, schema, triggers, functions, and performance considerations |
| **[TOURNAMENT_FLOW.md](TOURNAMENT_FLOW.md)** | Visual diagrams and workflows for tournament lifecycle and bracket progression |
| **[IMPLEMENTATION_ROADMAP.md](IMPLEMENTATION_ROADMAP.md)** | 6-phase development plan with detailed tasks and timeline (12-16 weeks) |

### Feature Documents

| Document | Description |
|----------|-------------|
| **[BYE_PAIRING_FEATURE.md](BYE_PAIRING_FEATURE.md)** | Detailed specification for bye-pairing when bye fighters are insufficient |
| **[BYE_PAIRING_FLOW.md](BYE_PAIRING_FLOW.md)** | Flow diagrams and examples for bye-pairing scenarios |
| **[128_FIGHTER_SUPPORT_SUMMARY.md](128_FIGHTER_SUPPORT_SUMMARY.md)** | Summary of 128-fighter support enhancements |
| **[128_FIGHTER_INTEGRATION_SUMMARY.md](128_FIGHTER_INTEGRATION_SUMMARY.md)** | Integration details for large tournament support |

---

## 🏗️ Technology Stack

### Frontend
- **Framework**: React 18+ with TypeScript
- **State Management**: Redux Toolkit or Zustand
- **UI Components**: Material-UI or Tailwind CSS
- **Bracket Visualization**: D3.js or custom SVG/Canvas rendering
- **Real-time**: Socket.io-client
- **Build Tool**: Vite

### Backend
- **Runtime**: Node.js 18+
- **Framework**: Express.js with TypeScript
- **Real-time**: Socket.io
- **Authentication**: JWT
- **Validation**: Zod or Joi
- **API Style**: RESTful with WebSocket events

### Database
- **Primary**: PostgreSQL 14+
- **ORM**: Prisma
- **Features**: ACID compliance, triggers, functions, advanced indexing

### DevOps
- **Containerization**: Docker
- **CI/CD**: GitHub Actions
- **Hosting**: Cloud platform (AWS/Azure/DigitalOcean)
- **Monitoring**: Application and performance monitoring

---

## 🚀 Getting Started

### Prerequisites

- Node.js 18 or higher
- PostgreSQL 14 or higher
- Docker (optional, for containerized development)
- Git

### Installation

```bash
# Clone the repository
git clone https://github.com/yourusername/DoubleElimTourney.git
cd DoubleElimTourney

# Install backend dependencies
cd backend
npm install

# Install frontend dependencies
cd ../frontend
npm install

# Set up database
cd ../backend
npm run db:setup
npm run db:migrate
npm run db:seed

# Start development servers
npm run dev:backend  # Backend on port 3000
npm run dev:frontend # Frontend on port 5173
```

### Environment Configuration

**Backend `.env`:**
```env
DATABASE_URL=postgresql://user:password@localhost:5432/tournament_db
JWT_SECRET=your-secret-key-here
PORT=3000
NODE_ENV=development
```

**Frontend `.env`:**
```env
VITE_API_URL=http://localhost:3000
VITE_WS_URL=ws://localhost:3000
```

---

## 📖 Usage Guide

### For Tournament Administrators

#### 1. Create Tournament
1. Navigate to Admin Dashboard
2. Click "Create Tournament"
3. Enter tournament name and select settings
4. Choose target bracket size (auto-calculated based on fighter count)

#### 2. Register Fighters
1. Add tournament fighters one by one
2. Enter name, ranking (optional), Chivalry status
3. Add bye fighters if available
4. System will detect if bye-pairing is needed

#### 3. Generate Bracket
1. Select pairing strategy:
   - **Random**: For casual or practice tournaments
   - **Precedence**: For ranked/seeded tournaments
   - **Challenge**: For fighter-driven matchups
2. Review generated bracket and bye assignments
3. Adjust if needed before starting
4. Start tournament

#### 4. Manage Matches
1. View active matches for current round
2. Record match results as they complete
3. System automatically advances fighters
4. Progress through rounds until completion

#### 5. Complete Tournament
1. System handles Grand Finals automatically
2. Bracket reset if needed
3. View final results and champion
4. Export tournament data

### For Spectators

#### View Live Bracket
1. Open tournament URL
2. View real-time bracket updates
3. See current active matches
4. Track fighter progress through brackets

#### Monitor Progress
1. Watch live match results
2. See bracket animations and updates
3. View tournament statistics
4. Follow favorite fighters

---

## 🧪 Testing

### Run Tests

```bash
# Backend tests
cd backend
npm test                 # Run all tests
npm run test:unit       # Unit tests only
npm run test:integration # Integration tests
npm run test:coverage   # Coverage report

# Frontend tests
cd frontend
npm test                # Run all tests
npm run test:watch     # Watch mode
npm run test:coverage  # Coverage report
```

### Test Scenarios

Comprehensive test scenarios are documented in [REQUIREMENTS.md](REQUIREMENTS.md), including:

- **Small Tournament (13 fighters)**: Random pairing with 3 byes
- **Medium Tournament (47 fighters)**: Precedence pairing with 17 byes
- **Large Tournament (83 fighters)**: 128-fighter bracket with 45 byes
- **Bye-Pairing Scenario**: Insufficient bye fighters with automatic pairing
- **Rematch Prevention**: Tracking and preventing unnecessary rematches
- **Real-time Updates**: Multi-client synchronization testing
- **Performance Testing**: Bracket generation and rendering for all sizes

---

## 📊 Development

### Project Structure

```
DoubleElimTourney/
├── backend/
│   ├── src/
│   │   ├── services/      # Business logic
│   │   ├── controllers/   # API endpoints
│   │   ├── models/        # Data models
│   │   ├── middleware/    # Express middleware
│   │   └── utils/         # Utility functions
│   ├── prisma/            # Database schema and migrations
│   └── tests/             # Backend tests
├── frontend/
│   ├── src/
│   │   ├── components/    # React components
│   │   ├── pages/         # Page components
│   │   ├── services/      # API services
│   │   ├── store/         # State management
│   │   └── utils/         # Utility functions
│   └── tests/             # Frontend tests
└── docs/                  # Documentation
```

### Development Timeline

**Total Duration**: 12-16 weeks

- **Phase 1**: Foundation (Weeks 1-3)
- **Phase 2**: Core Features (Weeks 4-8)
- **Phase 3**: Tournament Logic (Weeks 9-11)
- **Phase 4**: Frontend Development (Weeks 4-11, parallel)
- **Phase 5**: Real-time Features (Weeks 12-13)
- **Phase 6**: Testing & Deployment (Weeks 14-16)

See [IMPLEMENTATION_ROADMAP.md](IMPLEMENTATION_ROADMAP.md) for detailed breakdown.

### Code Standards

- Follow TypeScript strict mode
- Maintain 80%+ test coverage
- Use ESLint and Prettier
- Write descriptive commit messages
- Document complex logic
- Conduct code reviews

---

## 🚢 Deployment

### Production Deployment

```bash
# Build frontend
cd frontend
npm run build

# Build backend
cd ../backend
npm run build

# Run database migrations
npm run db:migrate:prod

# Start production server
npm run start:prod
```

### Docker Deployment

```bash
# Build and run with Docker Compose
docker-compose up -d

# View logs
docker-compose logs -f

# Stop services
docker-compose down
```

### Performance Targets

- **Bracket Generation**: < 2 seconds (128 fighters)
- **Page Load Time**: < 4 seconds (large brackets)
- **Real-time Updates**: < 2 seconds (200+ viewers)
- **Concurrent Viewers**: 200+ for large tournaments
- **Uptime**: 99.9%

---

## 🔒 Security

- JWT-based authentication for admin access
- Read-only access for spectators
- Input validation on all endpoints
- SQL injection prevention via ORM
- XSS protection
- CORS configuration
- Rate limiting
- Audit logging for administrative actions

---

## 🤝 Contributing

We welcome contributions! Please follow these steps:

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

### Contribution Guidelines

- Follow existing code style and conventions
- Write tests for new features
- Update documentation as needed
- Ensure all tests pass before submitting PR
- Keep PRs focused and atomic

---

## 📝 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

---

## 👥 Authors

**Project Team**
- Lead Developer: [Your Name]
- Contributors: See [CONTRIBUTORS.md](CONTRIBUTORS.md)

---

## 🙏 Acknowledgments

- **Society for Creative Anachronism (SCA)** - For the inspiration and community
- **SCA Heavy Combat Community** - For feedback and requirements
- **Open Source Community** - For the amazing tools and libraries

---

## 📞 Support

### Getting Help

- **Documentation**: See the [docs](/) folder for comprehensive guides
- **Issues**: Report bugs or request features via [GitHub Issues](https://github.com/yourusername/DoubleElimTourney/issues)
- **Discussions**: Join our [GitHub Discussions](https://github.com/yourusername/DoubleElimTourney/discussions)
- **Email**: support@example.com

### Troubleshooting

Common issues and solutions:

1. **Database Connection Issues**: Check DATABASE_URL in .env file
2. **WebSocket Connection Failed**: Verify VITE_WS_URL configuration
3. **Bracket Not Rendering**: Check browser console for errors
4. **Performance Issues**: See [ARCHITECTURE.md](ARCHITECTURE.md) for optimization tips

---

## 🗺️ Roadmap

### Version 2.0 (Current - Planning Complete)
- ✅ Fighter registration with types (tournament/bye)
- ✅ Three pairing strategies (random, precedence, challenge)
- ✅ Double elimination bracket with dynamic sizing
- ✅ Real-time updates via WebSocket
- ✅ Support for 2-128 fighters
- ✅ Bye-pairing feature for insufficient bye fighters
- ✅ Adaptive visualization for all tournament sizes
- ✅ Rematch prevention algorithm

### Version 3.0 (Future)
- Multi-tournament support
- Historical fighter statistics across tournaments
- Advanced analytics and reporting
- Mobile native applications
- Tournament scheduling with time slots
- Video replay integration
- Fighter self-registration portal
- Integration with external tournament platforms
- AI-powered bracket optimization

---

## 📚 Additional Resources

- [SCA Official Website](https://www.sca.org/)
- [Double Elimination Tournament Rules](https://en.wikipedia.org/wiki/Double-elimination_tournament)
- [React Documentation](https://react.dev/)
- [Node.js Documentation](https://nodejs.org/)
- [PostgreSQL Documentation](https://www.postgresql.org/docs/)
- [Socket.io Documentation](https://socket.io/docs/)

---

## 📈 Project Status

**Current Version**: 2.0  
**Status**: Planning Phase Complete  
**Last Updated**: 2026-02-23  
**Next Milestone**: Phase 1 - Foundation (Week 1-3)

---

**Built with ❤️ for the SCA Heavy Combat Community**