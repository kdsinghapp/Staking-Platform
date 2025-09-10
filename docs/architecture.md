# Staking Platform - System Architecture

## Overview
The staking platform is built as a distributed system with four main components working together to provide a comprehensive DeFi staking solution.

## System Components

### 1. Smart Contract Layer (TRON Network)
**Purpose:** Core business logic and token management

**Key Responsibilities:**
- Token staking and unstaking operations
- Reward calculation and distribution
- Referral system management
- APY tier implementation
- Security and access control

**Technology Stack:**
- **Platform:** TRON Network
- **Language:** Solidity
- **Integration:** SunSwap for price feeds
- **Testing:** Truffle framework

### 2. Backend API (Node.js)
**Purpose:** Business logic orchestration and data management

**Key Responsibilities:**
- User authentication and authorization
- API endpoints for frontend consumption
- Database operations and data persistence
- Smart contract interaction
- Analytics and reporting
- Admin functionality

**Technology Stack:**
- **Runtime:** Node.js
- **Framework:** Express.js
- **Database:** MongoDB
- **Authentication:** JWT
- **Blockchain Integration:** TronWeb

### 3. Frontend Application (ReactJS)
**Purpose:** User interface and wallet integration

**Key Responsibilities:**
- User dashboard and staking interface
- TronLink wallet integration
- Real-time data display
- Claims and referral management
- Responsive design for all devices

**Technology Stack:**
- **Framework:** ReactJS (JavaScript)
- **Styling:** CSS3, Styled Components
- **Wallet:** TronLink integration
- **HTTP Client:** Axios
- **Routing:** React Router

### 4. Admin Panel (ReactJS)
**Purpose:** Administrative control and monitoring

**Key Responsibilities:**
- User management and oversight
- APY configuration and updates
- Claims processing and approval
- System monitoring and analytics
- Platform configuration

**Technology Stack:**
- **Framework:** ReactJS (JavaScript)
- **UI Components:** Custom admin components
- **Charts:** Chart.js for analytics
- **Authentication:** JWT-based admin access

## Data Flow Architecture

### User Staking Flow
\`\`\`
User → Frontend → Backend API → Smart Contract → TRON Network
                     ↓
                Database (User records, transactions)
\`\`\`

### Reward Calculation Flow
\`\`\`
Smart Contract → Price Oracle (SunSwap) → Reward Calculation
                     ↓
Backend API → Database → Frontend Display
\`\`\`

### Admin Management Flow
\`\`\`
Admin Panel → Backend API → Database/Smart Contract
                ↓
            System Updates → Frontend Reflection
\`\`\`

## Database Schema Design

### User Collection
\`\`\`javascript
{
  _id: ObjectId,
  walletAddress: String,
  email: String (optional),
  referralCode: String,
  referredBy: ObjectId,
  createdAt: Date,
  lastActive: Date,
  isActive: Boolean
}
\`\`\`

### Stake Collection
\`\`\`javascript
{
  _id: ObjectId,
  userId: ObjectId,
  contractStakeId: Number,
  amount: Number,
  lockPeriod: Number, // days
  apy: Number,
  startDate: Date,
  endDate: Date,
  status: String, // active, completed, withdrawn
  rewardsClaimed: Number,
  createdAt: Date
}
\`\`\`

### Referral Collection
\`\`\`javascript
{
  _id: ObjectId,
  referrerId: ObjectId,
  referredUserId: ObjectId,
  level: Number, // 1, 2, or 3
  commissionRate: Number,
  totalEarned: Number,
  createdAt: Date
}
\`\`\`

### Claims Collection
\`\`\`javascript
{
  _id: ObjectId,
  userId: ObjectId,
  type: String, // stake_reward, referral_reward
  amount: Number,
  status: String, // pending, approved, rejected
  submittedAt: Date,
  processedAt: Date,
  processedBy: ObjectId, // admin user
  notes: String
}
\`\`\`

## API Architecture

### Authentication Endpoints
- `POST /api/auth/connect` - Wallet connection
- `POST /api/auth/login` - User login
- `GET /api/auth/profile` - User profile
- `POST /api/auth/logout` - User logout

### Staking Endpoints
- `GET /api/staking/stats` - User staking statistics
- `POST /api/staking/stake` - Create new stake
- `POST /api/staking/unstake` - Unstake tokens
- `GET /api/staking/history` - Staking history
- `GET /api/staking/rewards` - Reward calculations

### Referral Endpoints
- `GET /api/referral/stats` - Referral statistics
- `GET /api/referral/tree` - Referral tree structure
- `POST /api/referral/claim` - Claim referral rewards
- `GET /api/referral/history` - Referral history

### Admin Endpoints
- `GET /api/admin/users` - All users management
- `GET /api/admin/stakes` - All stakes overview
- `PUT /api/admin/apy` - Update APY rates
- `GET /api/admin/claims` - Claims management
- `PUT /api/admin/claims/:id` - Process claims

## Security Architecture

### Smart Contract Security
- **Reentrancy Protection:** OpenZeppelin ReentrancyGuard
- **Access Control:** Role-based permissions
- **Integer Safety:** SafeMath library usage
- **Emergency Controls:** Pause functionality

### Backend Security
- **Authentication:** JWT with refresh tokens
- **Rate Limiting:** Express rate limiter
- **Input Validation:** Joi validation library
- **CORS:** Configured for specific origins
- **Helmet:** Security headers middleware

### Frontend Security
- **Wallet Security:** TronLink integration best practices
- **XSS Protection:** Input sanitization
- **HTTPS Only:** Secure communication
- **Environment Variables:** Sensitive data protection

## Scalability Considerations

### Database Optimization
- **Indexing:** Strategic database indexes
- **Connection Pooling:** MongoDB connection management
- **Caching:** Redis for frequently accessed data
- **Pagination:** Large dataset handling

### API Performance
- **Response Caching:** Cache frequently requested data
- **Compression:** Gzip compression for responses
- **Load Balancing:** Horizontal scaling preparation
- **Monitoring:** Performance metrics tracking

### Smart Contract Efficiency
- **Gas Optimization:** Efficient Solidity patterns
- **Batch Operations:** Multiple operations in single transaction
- **State Management:** Minimal on-chain storage
- **Event Logging:** Efficient event emission

## Monitoring and Analytics

### System Monitoring
- **API Performance:** Response times and error rates
- **Database Performance:** Query performance and connections
- **Smart Contract:** Transaction success rates and gas usage
- **User Activity:** Active users and engagement metrics

### Business Analytics
- **Staking Metrics:** Total value locked, active stakes
- **Reward Distribution:** Total rewards paid, APY performance
- **Referral Performance:** Conversion rates, commission payouts
- **User Growth:** Registration trends, retention rates

## Deployment Architecture

### Development Environment
- **Local Development:** Docker containers for consistency
- **Testing:** Automated test suites for all components
- **Code Quality:** ESLint, Prettier for code standards

### Staging Environment
- **Testnet Deployment:** TRON Shasta testnet
- **API Testing:** Comprehensive endpoint testing
- **Integration Testing:** Full system integration tests

### Production Environment
- **Mainnet Deployment:** TRON mainnet
- **Load Balancing:** Multiple server instances
- **Database Clustering:** MongoDB replica sets
- **CDN:** Static asset delivery optimization
- **SSL/TLS:** End-to-end encryption

## Integration Points

### External Services
- **TRON Network:** Smart contract deployment and interaction
- **SunSwap:** Price feed integration for reward calculations
- **TronLink:** Wallet connection and transaction signing
- **MongoDB Atlas:** Cloud database hosting (optional)

### Internal Integrations
- **Frontend ↔ Backend:** RESTful API communication
- **Backend ↔ Smart Contract:** TronWeb integration
- **Admin Panel ↔ Backend:** Administrative API access
- **Database ↔ All Components:** Centralized data storage

This architecture provides a robust, scalable, and secure foundation for the staking platform while maintaining clear separation of concerns and enabling independent development and deployment of each component.
