# Shuffle & Sync - GitHub Wiki

## Table of Contents
* [[Project Overview](https://claude.ai/chat/16053609-5d79-440c-a4bb-66343469838a#project-overview)](#project-overview)
* [[The Problem & Solution](https://claude.ai/chat/16053609-5d79-440c-a4bb-66343469838a#the-problem--solution)](#the-problem--solution)
* [[Core Features](https://claude.ai/chat/16053609-5d79-440c-a4bb-66343469838a#core-features)](#core-features)
* [[Technical Architecture](https://claude.ai/chat/16053609-5d79-440c-a4bb-66343469838a#technical-architecture)](#technical-architecture)
* [[Product Roadmap](https://claude.ai/chat/16053609-5d79-440c-a4bb-66343469838a#product-roadmap)](#product-roadmap)
* [[Getting Started](https://claude.ai/chat/16053609-5d79-440c-a4bb-66343469838a#getting-started)](#getting-started)
* [[Deployment](https://claude.ai/chat/16053609-5d79-440c-a4bb-66343469838a#deployment)](#deployment)
* [[Development Status](https://claude.ai/chat/16053609-5d79-440c-a4bb-66343469838a#development-status)](#development-status)
* [[Contributing](https://claude.ai/chat/16053609-5d79-440c-a4bb-66343469838a#contributing)](#contributing)

---
## Project Overview

**Shuffle & Sync** is a streaming coordination platform for collectible card game (TCG) content creators who want to grow their audiences through collaborative content. The platform solves the problem of fragmented, isolated TCG streaming by providing infrastructure that enables multi-creator coordination at scale.

### Quick Facts
- **Repository**: [[github.com/Shuffle-and-Sync/reimagined-guacamole](https://github.com/Shuffle-and-Sync/reimagined-guacamole)](https://github.com/Shuffle-and-Sync/reimagined-guacamole)
- **Status**: Late development phase, preparing for Q1 2026 launch
- **Development Timeline**: 3 months (since late August 2025)


### Supported TCG Communities
- Magic: The Gathering
- Pokemon TCG
- Yu-Gi-Oh
- And other collectible card games

---

## The Problem & Solution

### The Problem
Today's collectible card game streamers operate in a fragmented, isolated space. They struggle to:
- Coordinate schedules across different streaming pods and gaming communities
- Find collaboration opportunities with other creators
- Manage complex event logistics and player coordination
- Grow their audiences beyond solo streaming

This results in missed opportunities for collaboration and audience growth.

### The Solution
Shuffle & Sync provides the infrastructure that TCG communities have been waiting for. This isn't just about streaming—it's about building the infrastructure that will define how card gaming communities coordinate and create content for the next decade.

---

## Core Features

Shuffle & Sync consists of three major product offerings:

### 1. Event Scheduling & Promotion

A comprehensive event management system designed for content creators who need to efficiently schedule and promote high-volume events.

#### Key Features:
- **Events Calendar**: Monthly, weekly, and daily views for easy visualization
- **Bulk Upload**: Schedule multiple events via CSV file upload
- **Event Types**: 
  - Online games (with automatic TableSync integration)
  - In-person meet-and-greets
  - Community tournaments
- **Promotional Graphics**: Auto-generated, high-resolution social media graphics based on event data
- **Player Pod Management**: 
  - Set maximum players per pod
  - Automatic role assignment (Player/Alternate)
  - Intelligent waitlist management
- **Real-time Notifications**: Push and in-app notifications for pod status, player changes, and promotions
- **Two-way Sync**: Automatic synchronization with TableSync for online games

### 2. Admin & Moderation Platform

An enterprise-grade content management and moderation system for internal teams, including moderators, community managers, and Trust & Safety teams.

#### Content Management System (CMS)
- **WYSIWYG Editor**: WordPress-like interface for managing static content (Terms of Service, Privacy Policy, etc.)
- **Version Control**: 
  - Automatic versioning with timestamps and user attribution
  - View and revert to past versions
  - Draft and publish workflow
  - Schedule future publications
- **Role-Based Access Control (RBAC)**: Secure, permission-based access to sensitive tools

#### Automated Moderation & Proactive Tools
- **ML-Powered Content Flagging**: 
  - Automatic detection of text violations (hate speech, spam)
  - Media violation detection (violence, nudity)
- **User Reputation System**: 
  - Trust score based on user actions
  - Prioritize high-score user reports
  - Pre-moderation queue for low-score users
- **Ban Evasion Detection**: Device fingerprinting and IP tracking to flag repeat offenders
- **Shadowbanning**: Make user content visible only to them without their knowledge
- **Unified Moderation Queue**: Single view for all reported and flagged content
- **Enhanced User Profiles**: Complete action history and private moderator notes
- **Moderation Actions**: Mute, restrict, ban with required logged reasons
- **User Appeal System**: On-site appeal process for bans and content removals
- **Comprehensive Audit Log**: Searchable history of all moderation actions
- **Analytics Dashboard**: Key metrics including daily reports, ban rates, and trend analysis

### 3. TableSync

A complete webcam-based digital platform for playing TCGs remotely, replicating and enhancing spelltable.com functionality.

#### Core Features:
- **Account & Authentication**: Standard email/password registration and login
- **Game Lobby Creation**: 
  - Customizable pod titles
  - 2-8 player support
  - TCG selection
  - Game format options
  - Public/private privacy settings
- **Game Board**:
  - Multi-player webcam feeds
  - In-game text chat
  - Life total tracker
  - Virtual dice roller
  - Host controls (kick players)
- **Card Recognition**: 
  - Automatic identification of physical cards via webcam
  - Card detail overlays
  - Comprehensive card database search
  - Real-time card information display

---

## Technical Architecture

### Technology Stack

#### Frontend
- **Framework**: React with TypeScript
- **UI Components**: Modern, responsive design
- **Real-time Updates**: WebSocket integration
- **State Management**: React hooks and context
- **Routing**: React Router

#### Backend
- **Runtime**: Node.js
- **Architecture**: Microservices
- **Database**: SQLite Cloud (formerly Prisma/Postgres)
- **ORM**: Drizzle (migrated from Prisma)
- **Real-time Communication**: WebSocket for live updates
- **API**: RESTful endpoints with comprehensive documentation

#### Authentication & Authorization
- **OAuth Integration**: 
  - Discord
  - Twitch
  - Google
- **Role-Based Access Control (RBAC)**: Enforced at API level

#### Infrastructure
- **Cloud Platform**: Google Cloud Platform (GCP)
- **Project ID**: shuffle-sync-prod
- **Region**: us-central1
- **Database**: SQLite Cloud
  - Connection: cgqwvg83nk.g4.sqlite.cloud:8860
- **Container Orchestration**: Docker/Kubernetes
- **CI/CD**: Automated deployment pipeline
- **Monitoring**: Comprehensive logging and analytics

#### Machine Learning
- **Content Moderation**: ML microservice for automated content flagging
- **Card Recognition**: Computer vision for TCG card identification

#### Security
- **HTTPS/SSL**: All connections encrypted
- **Secret Management**: GCP Secret Manager
- **CORS**: Properly configured for production
- **Input Validation**: Comprehensive validation across all endpoints
- **Rate Limiting**: API rate limiting implemented
- **Content Security Policy**: CSP headers configured

### Database Schema
Key tables include:
- Event data and scheduling
- Document versions for CMS
- User reputation scores
- Comprehensive audit logs
- Game lobby information
- Player pod management
- Card database

---

## Product Roadmap

### Current Phase: Pre-Launch (Q4 2025)
- ✅ Complete microservices architecture
- ✅ Production deployment on GCP
- ✅ OAuth integrations (Discord, Twitch, Google)
- ✅ Core event scheduling features
- ✅ Admin platform CMS
- ✅ TableSync game board
- 🔄 Resolving TypeScript errors (~866 remaining)
- 🔄 Final QA and testing
- 🔄 Security audit
- 🔄 Performance optimization

### Phase 1: Public Launch (Q1 2026)
- Beta user onboarding
- Community feedback collection
- Performance monitoring and optimization
- Bug fixes and stability improvements
- Initial marketing campaign
- Content creator partnerships

### Phase 2: Feature Expansion (Q2-Q3 2026)
- Advanced analytics dashboard
- Tournament mode enhancements
- Mobile app development
- Additional OAuth providers
- Streaming overlay SDK
- Community marketplace

### Phase 3: Enterprise & Monetization (Q4 2026)
- Enterprise API access
- Custom white-label solutions
- Advanced sponsorship tools
- Revenue sharing features
- Tournament organization platform

---

## Getting Started

### Prerequisites
- Node.js (v18 or higher)
- npm or yarn
- Git
- GCP account (for deployment)

### Local Development Setup

#### 1. Clone the Repository
```bash
git clone https://github.com/Shuffle-and-Sync/reimagined-guacamole.git
cd reimagined-guacamole
```

#### 2. Install Dependencies
```bash
npm install
```

#### 3. Environment Configuration
Create a `.env.local` file with the following variables:
```
DATABASE_URL="your-database-connection-string"
DATABASE_DIRECT_URL="your-direct-database-connection"
DISCORD_CLIENT_ID="your-discord-client-id"
DISCORD_CLIENT_SECRET="your-discord-client-secret"
TWITCH_CLIENT_ID="your-twitch-client-id"
TWITCH_CLIENT_SECRET="your-twitch-client-secret"
GOOGLE_CLIENT_ID="your-google-client-id"
GOOGLE_CLIENT_SECRET="your-google-client-secret"
```

#### 4. Build the Project
```bash
npm run build
```

#### 5. Run Development Server
```bash
npm run dev
```

#### 6. Run Tests
```bash
npm test
```

### Resetting Your Local Environment

After major updates or migrations, you may need to reset your environment:

```bash
# Navigate to parent directory
cd ..

# Remove existing directory
rm -rf ./reimagined-guacamole

# Clone fresh copy
git clone https://github.com/Shuffle-and-Sync/reimagined-guacamole.git
cd reimagined-guacamole

# Install dependencies
npm install

# Build and run
npm run build
npm start
```

---

## Deployment

### Production Deployment to GCP

#### Prerequisites
- GCP Project: `shuffle-sync-prod`
- Region: `us-central1`
- GCP CLI installed and authenticated

#### Automated Deployment

```bash
# Navigate to project directory
cd C:/Users/bedic/reimagined-guacamole

# Set environment variables
export PROJECT_ID="shuffle-sync-prod"
export REGION="us-central1"

# Run automated deployment
npm run deploy:production
```

#### Manual Secret Management

```bash
# Update DATABASE_URL secret
echo -n "sqlitecloud://auth:[password]@cgqwvg83nk.g4.sqlite.cloud:8860/auth.sqlitecloud" | \
  gcloud secrets versions add DATABASE_URL --data-file=- --project="shuffle-sync-prod"

# Update DATABASE_DIRECT_URL secret
echo -n "sqlitecloud://auth:[password]@cgqwvg83nk.g4.sqlite.cloud:8860/auth.sqlitecloud" | \
  gcloud secrets versions add DATABASE_DIRECT_URL --data-file=- --project="shuffle-sync-prod"
```

### Deployment Readiness Checklist

#### Code Quality & Testing
- [ ] All unit tests pass
- [ ] Integration tests completed successfully
- [ ] End-to-end tests performed across browsers/devices
- [ ] TypeScript compiler shows no errors (`tsc --noEmit`)
- [ ] Linting issues resolved (`eslint . --ext .ts,.tsx`)
- [ ] Unused code and debug statements removed
- [ ] Feature flags configured for production
- [ ] Console logs cleaned up

#### Security
- [ ] Dependencies audited (`npm audit fix`)
- [ ] Authentication flows tested
- [ ] API rate limiting implemented
- [ ] Environment variables secured
- [ ] CORS settings configured
- [ ] CSP headers configured
- [ ] Input validation across all inputs
- [ ] Sensitive data handling reviewed
- [ ] OAuth scopes minimized
- [ ] Third-party credentials rotated

#### Performance
- [ ] Bundle size optimized
- [ ] Code splitting implemented
- [ ] Images and assets optimized
- [ ] Lazy loading implemented
- [ ] Database queries optimized
- [ ] Redis/caching configured
- [ ] CDN configuration reviewed
- [ ] Load testing completed
- [ ] Stress testing completed

#### Infrastructure
- [ ] CI/CD pipeline verified
- [ ] Production environment variables configured
- [ ] Database migrations tested
- [ ] Rollback strategy documented
- [ ] DNS configuration ready
- [ ] SSL certificates valid
- [ ] Infrastructure-as-code validated
- [ ] Horizontal scaling configured
- [ ] Node.js version pinned
- [ ] Database backup strategy in place

#### Monitoring & Logging
- [ ] Application logging configured
- [ ] Error tracking integrated (Sentry)
- [ ] Performance monitoring set up
- [ ] Key metrics dashboards created
- [ ] Alerting thresholds configured
- [ ] Health check endpoints implemented
- [ ] Database query monitoring enabled

#### Legal & Compliance
- [ ] Privacy policy updated
- [ ] Terms of service updated
- [ ] Copyright notices current
- [ ] GDPR/CCPA compliance verified
- [ ] Third-party license compliance
- [ ] TCG copyright policies reviewed

---

## Development Status

### Current State (November 2025)
- **Phase**: Late development, pre-launch
- **Progress**: Production-ready infrastructure complete
- **Timeline**: On track for Q1 2026 launch

### Technical Debt & Known Issues

#### Active Remediation
1. **TypeScript Errors** (~866 remaining):
   - Unused variables (~300-400)
   - string|undefined narrowing (~200-300)
   - Function signature mismatches (~200-300)

2. **Test Coverage**:
   - Test mock definitions (300+ errors in JoinEventButton, DayView)
   - Event schema mismatches (~1000 errors): `startDate` vs `startTime`/`endTime`
   - WebSocket message types (222 errors)

3. **Code Quality**:
   - Console.log statements to remove
   - Hardcoded values to convert to constants
   - Deprecated APIs to update
   - TODO/FIXME comments to address

### Recent Major Changes
- **October 2025**: Migration from Prisma/Postgres to Drizzle/SQLite Cloud
- **September 2025**: Completion of PRD for all three core products
- **September 2025**: OAuth integration implementation
- **August 2025**: Initial project setup and architecture design

---

## Contributing

### Development Workflow

1. **Create Feature Branch**
```bash
git checkout -b feature/your-feature-name
```

2. **Make Changes**
- Follow TypeScript best practices
- Write tests for new features
- Update documentation

3. **Run Tests**
```bash
npm test
npm run lint
```

4. **Commit Changes**
```bash
git add .
git commit -m "feat: description of your changes"
```

5. **Push and Create PR**
```bash
git push origin feature/your-feature-name
```

### Coding Standards
- TypeScript strict mode enabled
- ESLint configuration followed
- Prettier for code formatting
- Comprehensive JSDoc comments
- Unit tests for all new features
- Integration tests for API endpoints

### Branch Naming Convention
- `feature/` - New features
- `fix/` - Bug fixes
- `docs/` - Documentation updates
- `refactor/` - Code refactoring
- `test/` - Test additions/updates

---

**Last Updated**: November 2025  
**Version**: 1.0.0  
**License**: [To Be Determined]

---

*Shuffle & Sync - Unite the Card Gaming Community*
