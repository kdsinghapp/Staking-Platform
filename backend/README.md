# Staking Platform Backend

## Overview
Node.js Express API server for the staking platform with MongoDB database integration.

## Features (Planned)
- **Authentication:** JWT-based user authentication
- **Staking APIs:** Stake management and reward calculations
- **Referral System:** Track and manage referrals
- **Admin APIs:** Administrative functions
- **Monitoring:** System metrics and reporting

## Project Structure

\`\`\`
backend/
├── config/                 # Configuration files
│   ├── database.js        # MongoDB connection
│   └── config.js          # App configuration
├── controllers/           # Route controllers
│   ├── auth.js           # Authentication controller
│   ├── staking.js        # Staking operations
│   ├── referral.js       # Referral system
│   ├── admin.js          # Admin functions
│   └── claims.js         # Claims management
├── middleware/            # Custom middleware
│   ├── auth.js           # Authentication middleware
│   ├── validation.js     # Input validation
│   └── errorHandler.js   # Error handling
├── models/               # Database models
│   ├── User.js           # User model
│   ├── Stake.js          # Staking model
│   ├── Referral.js       # Referral model
│   └── Claim.js          # Claims model
├── routes/               # API routes
│   ├── auth.js           # Authentication routes
│   ├── staking.js        # Staking routes
│   ├── referral.js       # Referral routes
│   ├── admin.js          # Admin routes
│   └── claims.js         # Claims routes
├── services/             # Business logic services
│   ├── stakingService.js # Staking calculations
│   ├── rewardService.js  # Reward calculations
│   └── tronService.js    # TRON blockchain integration
├── utils/                # Utility functions
│   ├── helpers.js        # General helpers
│   └── validators.js     # Input validators
├── tests/                # Test files
├── server.js             # Main server file
├── package.json
└── README.md
\`\`\`

## Installation

\`\`\`bash
# Install dependencies
npm install

# Start development server
npm run dev

# Start production server
npm start

# Run tests
npm test
\`\`\`

## Environment Variables
Create `.env` file in root directory:

\`\`\`
NODE_ENV=development
PORT=5000
MONGODB_URI=mongodb://localhost:27017/staking-platform
JWT_SECRET=your-super-secret-jwt-key
JWT_EXPIRE=7d
TRON_NETWORK=shasta
TRON_PRIVATE_KEY=
CONTRACT_ADDRESS=
SUNSWAP_API_URL=
\`\`\`

## API Endpoints (Planned)

### Authentication
- `POST /api/auth/register` - User registration
- `POST /api/auth/login` - User login
- `GET /api/auth/profile` - Get user profile

### Staking
- `GET /api/staking/stats` - Get staking statistics
- `POST /api/staking/stake` - Create new stake
- `POST /api/staking/unstake` - Unstake tokens
- `GET /api/staking/rewards` - Get reward calculations

### Referrals
- `GET /api/referral/stats` - Get referral statistics
- `POST /api/referral/claim` - Claim referral rewards

### Admin
- `GET /api/admin/users` - Get all users
- `GET /api/admin/stakes` - Get all stakes
- `PUT /api/admin/apy` - Update APY rates

## Development Status
- [x] Project structure setup
- [x] API architecture defined
- [ ] Database models (Week 3-4)
- [ ] Authentication system (Week 7)
- [ ] Staking APIs (Week 4-5)
- [ ] Admin APIs (Week 9)

## Week 1 Deliverables
- System architecture definition
- API endpoint specifications
- Database schema planning
- Project structure setup
