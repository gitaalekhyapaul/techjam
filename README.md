# TikTok TechJam 2025 - Complete Platform

A revolutionary creator economy platform that combines **interest-bearing stablecoins**, **social engagement tokens**, and **delegated transfers** with advanced **AML/KYC compliance** and **AI-powered risk assessment**. Built with cutting-edge blockchain technology and modern web frameworks.

## 🎯 Project Overview

TikTok TechJam 2025 is a comprehensive creator economy ecosystem featuring:

- **Dual-Token System**: TK (stable USD) + TKI (interest-bearing engagement tokens)
- **Smart Contract Infrastructure**: Ethereum-based DeFi with ERC-7710 delegation
- **Creator Dashboard**: Comprehensive earnings tracking and analytics
- **AML/KYC Compliance**: Real-time transaction monitoring with AI risk assessment
- **Delegation Management**: Permissionless delegation with enhanced security
- **Real-time Analytics**: Live monitoring of creator performance and compliance metrics

## 🏗️ System Architecture

The platform consists of three main components:

1. **Smart Contracts** (`techjam-be/`) - Ethereum-based DeFi infrastructure
2. **Backend Server** (`techjam-be/server/`) - TypeScript Express.js API with job processing
3. **Frontend Applications** (`techjam-fe/` + `TikTokDashboards/`) - Next.js 15 React applications

### **Smart Contract System**

The smart contract architecture implements a **dual-token model**:

- **TK (TikTok USD)** - A stablecoin representing real USD value
- **TKI (TikTok Interest)** - An interest-bearing token that accrues value over time

#### **Key Features:**

- **Compound-like Interest Accrual** - Global interest rate that compounds over time
- **Intent-Based Architecture** - Batches user actions for efficient processing
- **ERC-7710 Integration** - Permissionless delegation system for enhanced UX
- **Automated Settlement** - Periodic processing of approved intents
- **TKI to TK Conversion** - Converts creators' accumulated TKI to spendable TK

#### **Core Contracts:**

- `RevenueController` - Central orchestrator managing all interactions
- `TK` - Stable USD token with role-based access control
- `TKI` - Interest-bearing engagement token with actor registry
- `DelegationValidator` - ERC-7710 delegation validation

### **Backend Server Architecture**

A robust TypeScript Express.js backend with:

- **API Server** - HTTP endpoints for contract interactions
- **Job Server** - Background task processing and cron jobs
- **MongoDB** - User data and intent tracking
- **Redis** - Caching and job queues
- **BullMQ** - Advanced job scheduling and processing

### **Frontend Applications**

#### **Creator Economy Platform** (`techjam-fe/`)

- **Next.js 15** with App Router and server-side rendering
- **React 19** with latest concurrent features
- **TypeScript** for full type safety
- **Tailwind CSS** with custom component library
- **Wallet Integration** for MetaMask and other wallets

#### **AML/KYC Dashboard** (`TikTokDashboards/`)

- **Real-time Transaction Monitoring** with risk scoring
- **WorldCheck & MAS Integration** for global sanctions databases
- **AI-Powered Risk Assessment** with machine learning algorithms
- **Delegation Management** with ERC-7710 integration
- **Creator Analytics** with performance metrics and optimization insights

## 🚀 Quick Start

### **Prerequisites**

- Node.js 18+
- Foundry (Forge, Anvil, Cast)
- Docker & Docker Compose
- MongoDB (or use Docker)
- Redis (or use Docker)

### **1. Clone and Setup**

```bash
# Clone all repositories
git clone <repository-url>
cd techjam

# Backend setup
cd techjam-be
forge install
cd server
npm install

# Frontend setup
cd ../../techjam-fe
npm install

# AML Dashboard setup
cd ../TikTokDashboards
npm install
```

### **2. Environment Configuration**

#### **Backend Environment** (`techjam-be/server/.env`)

```bash
# Server Configuration
NODE_ENV=development
PORT=3000
JOB_SERVER_PORT=3001

# JWT Configuration
JWT_SECRET=your-secret-key
JWT_EXPIRES_IN=7d

# Database Configuration
MONGODB_URI=mongodb://localhost:27017/tiktok-techjam
REDIS_URL=redis://localhost:6379

# Blockchain Configuration
RPC_URL=http://localhost:8545
CHAIN_ID=31337
PRIVATE_KEY=your-private-key

# Contract Addresses
TK_CONTRACT_ADDRESS=0x...
TKI_CONTRACT_ADDRESS=0x...
REVENUE_CONTROLLER_ADDRESS=0x...
VALIDATOR_ADDRESS=0x...
```

#### **Frontend Environment** (`techjam-fe/.env.local`)

```bash
# Backend API Configuration
NEXT_PUBLIC_API_URL=http://localhost:3000
NEXT_PUBLIC_BACKEND_URL=http://localhost:3000

# Blockchain Configuration
NEXT_PUBLIC_CHAIN_ID=84532
NEXT_PUBLIC_RPC_URL=http://localhost:8545
NEXT_PUBLIC_CONTRACT_ADDRESSES={"revenueController":"0x...","tkToken":"0x...","tkiToken":"0x..."}

# Feature Flags
NEXT_PUBLIC_ENABLE_TESTNET=true
NEXT_PUBLIC_ENABLE_ANALYTICS=true
```

#### **AML Dashboard Environment** (`TikTokDashboards/.env.local`)

```bash
# API Configuration
NEXT_PUBLIC_API_URL=http://localhost:3000/api
NEXT_PUBLIC_WORLDCHECK_API_KEY=your_worldcheck_api_key
NEXT_PUBLIC_MAS_API_KEY=your_mas_api_key

# Database Configuration
DATABASE_URL=your_database_connection_string
REDIS_URL=your_redis_connection_string

# Security
JWT_SECRET=your_jwt_secret
ENCRYPTION_KEY=your_encryption_key
```

### **3. Deploy Smart Contracts**

```bash
# Start local blockchain
anvil

# In another terminal, deploy contracts
cd techjam-be
forge script script/DeployAll.s.sol --tc DeployAll --rpc-url http://localhost:8545 --broadcast
```

### **4. Start Backend Services**

```bash
# Option 1: Docker (recommended)
cd techjam-be/server
docker-compose up -d

# Option 2: Local development
cd techjam-be/server
npm run build
npm run dev          # API server
npm run dev:job      # Job server (in another terminal)
```

### **5. Start Frontend Applications**

```bash
# Creator Economy Platform
cd techjam-fe
npm run dev

# AML Dashboard
cd ../TikTokDashboards
npm run dev
```

## 📚 Documentation

### **Smart Contracts**

- [Contract Architecture](./techjam-be/CONTRACT_ARCHITECTURE.md) - Comprehensive smart contract documentation
- [Deployment Guide](./techjam-be/script/DeployAll.s.sol) - Contract deployment instructions

### **Backend Server**

- [Backend Architecture](./techjam-be/server/ARCHITECTURE.md) - Detailed backend system design
- [API Documentation](./techjam-be/server/README.md) - Backend server setup and usage
- [Database Schema](./techjam-be/server/src/models/) - Data models and relationships

### **Frontend Applications**

- [Creator Platform README](./techjam-fe/README.md) - Frontend application details
- [AML Dashboard README](./TikTokDashboards/README.md) - Compliance dashboard documentation

## 🔧 Development

### **Smart Contract Development**

```bash
cd techjam-be

# Build contracts
forge build

# Run tests
forge test

# Run specific test
forge test --match-test testSettleEpochExecutesApprovedIntentsAndConverts

# Gas optimization
forge snapshot

# Format code
forge fmt
```

### **Backend Development**

```bash
cd techjam-be/server

# Development mode with hot reload
npm run dev

# Build for production
npm run build

# Run tests
npm test

# Code quality
npm run lint
npm run format
```

### **Frontend Development**

```bash
# Creator Platform
cd techjam-fe
npm run dev          # Start development server
npm run build        # Build for production
npm run lint         # Run ESLint

# AML Dashboard
cd ../TikTokDashboards
npm run dev          # Start development server
npm run build        # Build for production
npm run lint         # Run ESLint
```

## 🐳 Docker Deployment

### **Complete Stack**

```bash
# Start all services
cd techjam-be/server
docker-compose up -d

# View logs
docker-compose logs -f

# Stop services
docker-compose down
```

### **Services**

| Service    | Port  | Description               |
| ---------- | ----- | ------------------------- |
| API Server | 3000  | Express.js HTTP API       |
| Job Server | 3001  | Background task processor |
| MongoDB    | 27017 | User data and intents     |
| Redis      | 6379  | Caching and job queues    |

### **Health Checks**

```bash
# API health
curl http://localhost:3000/health

# Check containers
docker-compose ps
```

## 🔐 Security Features

### **Smart Contracts**

- **Reentrancy Protection** - OpenZeppelin ReentrancyGuard
- **Access Control** - Role-based permissions
- **Input Validation** - Comprehensive parameter checks
- **Reservation System** - Prevents double-spending

### **Backend Server**

- **JWT Authentication** - Secure token-based auth
- **Rate Limiting** - Configurable per-IP limits
- **Input Validation** - Express-validator middleware
- **Security Headers** - Helmet.js protection
- **CORS Configuration** - Controlled cross-origin access

### **Frontend Applications**

- **Input Validation** - Client-side validation for all user inputs
- **XSS Protection** - Sanitize all user-generated content
- **CSRF Protection** - Token-based request validation
- **Content Security Policy** - Restrict resource loading

## 📊 API Endpoints

### **Authentication**

- `POST /api/auth/signup` - User registration
- `POST /api/auth/login` - User authentication
- `GET /api/auth/profile` - User profile

### **Contract Interactions**

- `POST /api/contracts/clap` - Submit TKI clap
- `POST /api/contracts/gift` - Submit TK gift
- `POST /api/contracts/mint-tk` - Mint TK after payment
- `POST /api/contracts/withdraw` - Creator withdrawal
- `GET /api/contracts/balances` - Get user balances
- `GET /api/contracts/intents` - Get user intents

### **System**

- `GET /health` - Health check endpoint

## 🔄 Background Jobs

### **Cron Jobs**

- **Settlement** - Every 7 days (processes approved intents)
- **Accrual** - Daily (interest accrual for all users)
- **Approval** - Hourly (auto-approves pending intents)

### **Job Queues**

- **Settlement Queue** - Intent processing (concurrency: 1)
- **Accrual Queue** - Interest calculations (concurrency: 5)
- **Payment Queue** - TK minting (concurrency: 3)
- **Withdrawal Queue** - Creator payouts (concurrency: 3)

## 💰 Economic Model

### **Interest Accrual**

- **Base Rate**: Configurable monthly interest (default: 2%)
- **Safety Cap**: Maximum rate limit (default: 10%)
- **Accrual Interval**: Daily index updates
- **Conversion Ratio**: 100 TKI = 1 TK

### **Creator Support**

- **Claps**: Users spend earned TKI to support creators
- **Gifts**: Users spend TK directly to support creators
- **Settlement**: Weekly batch processing of all intents
- **Conversion**: Creators' TKI automatically converted to TK

## 🔒 AML/KYC Compliance

### **Real-time Monitoring**

- **Transaction Risk Scoring** - Dynamic risk assessment based on multiple factors
- **Geographic Risk Mapping** - Country-based risk analysis and sanctions monitoring
- **Behavioral Pattern Analysis** - AI detection of unusual transaction patterns
- **Real-time Compliance Metrics** - Live monitoring of compliance KPIs and thresholds

### **External Integrations**

- **WorldCheck API** - Global sanctions and PEP database
- **MAS API** - Monetary Authority of Singapore database
- **Fuzzy Logic Matching** - Advanced name matching against blacklists
- **Multi-Source Data Integration** - Combines internal databases with external compliance APIs

## 🧪 Testing & Quality Assurance

### **Smart Contract Testing**

- **Unit Tests** - Individual function testing
- **Integration Tests** - Contract interaction testing
- **Gas Optimization** - Performance benchmarking
- **Security Tests** - Vulnerability assessment

### **Backend Testing**

- **API Tests** - Endpoint functionality testing
- **Database Tests** - Data persistence testing
- **Job Tests** - Background task testing
- **Integration Tests** - End-to-end workflow testing

### **Frontend Testing**

- **Unit Tests** - Individual component testing with Jest
- **Integration Tests** - Component interaction testing
- **E2E Tests** - Complete user workflow testing
- **Visual Regression** - UI consistency testing

## 🚀 Deployment

### **Smart Contracts**

```bash
# Local development
forge script script/DeployAll.s.sol --tc DeployAll --rpc-url http://localhost:8545 --broadcast

# Testnet deployment
forge script script/DeployAll.s.sol --tc DeployAll --rpc-url $TESTNET_RPC --broadcast

# Mainnet deployment
forge script script/DeployAll.s.sol --tc DeployAll --rpc-url $MAINNET_RPC --broadcast
```

### **Backend Services**

```bash
# Production build
cd techjam-be/server
npm run build

# Start production servers
npm start          # API server
npm run start:job  # Job server

# Or use Docker
docker-compose -f docker-compose.prod.yml up -d
```

### **Frontend Applications**

```bash
# Creator Platform
cd techjam-fe
npm run build
npm start

# AML Dashboard
cd ../TikTokDashboards
npm run build
npm start
```

## 🔍 Monitoring & Logging

### **Smart Contracts**

- **Events** - Comprehensive state change logging
- **Indexing** - Off-chain event processing
- **Analytics** - Transaction and gas monitoring

### **Backend Services**

- **Structured Logging** - Winston-based JSON logging
- **Health Checks** - Service availability monitoring
- **Performance Metrics** - Response time and throughput
- **Error Tracking** - Comprehensive error logging

### **Frontend Applications**

- **Performance Monitoring** - Core Web Vitals tracking
- **Error Tracking** - Client-side error monitoring
- **Analytics** - User behavior and engagement metrics
- **Real-time Updates** - WebSocket connections for live data

## 🤝 Contributing

### **Development Workflow**

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Add tests for new functionality
5. Ensure all tests pass
6. Submit a pull request

### **Code Standards**

- **Smart Contracts**: Solidity style guide compliance
- **Backend**: TypeScript strict mode, ESLint rules
- **Frontend**: TypeScript strict mode, ESLint rules, Prettier formatting
- **Testing**: Minimum 80-90% test coverage
- **Documentation**: Inline code documentation

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 🆘 Support

### **Getting Help**

- **Issues**: Create GitHub issues for bugs or feature requests
- **Documentation**: Check the detailed architecture docs
- **Discussions**: Use GitHub Discussions for questions
- **Security**: Report security issues privately

### **Community**

- **Discord**: Join our developer community
- **Twitter**: Follow for updates and announcements
- **Blog**: Technical articles and tutorials

## 🌟 Key Innovations

### **1. Dual-Token Interest Model**

Combines stable value storage with interest-bearing engagement tokens

### **2. Intent-Based Architecture**

Batches user actions for efficiency and enables complex approval workflows

### **3. ERC-7710 Integration**

Permissionless delegation system for enhanced user experience

### **4. Automated Settlement**

Periodic batch processing with automatic TKI to TK conversion

### **5. Creator Economy Focus**

Designed specifically for content creator monetization and fan engagement

### **6. AI-Powered Compliance**

Advanced AML/KYC monitoring with machine learning risk assessment

### **7. Real-time Analytics**

Live monitoring of creator performance and compliance metrics

---

_TikTok TechJam 2025 represents a novel approach to creator economy monetization, combining the stability of stablecoins with the engagement of social tokens through a secure, efficient, and user-friendly system with advanced compliance capabilities._

## 📚 Additional Resources

- [Foundry Book](https://book.getfoundry.sh/) - Foundry development framework
- [OpenZeppelin Contracts](https://docs.openzeppelin.com/contracts/) - Secure smart contract library
- [Viem Documentation](https://viem.sh/) - TypeScript Ethereum client
- [Express.js Guide](https://expressjs.com/) - Node.js web framework
- [Next.js Documentation](https://nextjs.org/docs) - React framework
- [MongoDB Documentation](https://docs.mongodb.com/) - NoSQL database
- [Redis Documentation](https://redis.io/documentation) - In-memory data store
- [Tailwind CSS](https://tailwindcss.com/) - Utility-first CSS framework
