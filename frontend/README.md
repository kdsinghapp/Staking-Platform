# Staking Platform Frontend

## Overview
ReactJS-based frontend application for the staking platform with TronLink wallet integration.

## Features (Planned)
- **Wallet Connection:** TronLink integration
- **Staking Dashboard:** View staking positions and rewards
- **Referral System:** Track referral earnings
- **Claims Interface:** Submit and track claims
- **Responsive Design:** Mobile-first approach

## Project Structure

\`\`\`
frontend/
├── public/
│   ├── index.html
│   └── favicon.ico
├── src/
│   ├── components/          # Reusable UI components
│   │   ├── common/         # Common components (Header, Footer, etc.)
│   │   ├── staking/        # Staking-related components
│   │   ├── referral/       # Referral system components
│   │   └── wallet/         # Wallet connection components
│   ├── pages/              # Page components
│   │   ├── Dashboard/      # Main dashboard
│   │   ├── Staking/        # Staking interface
│   │   ├── Referral/       # Referral dashboard
│   │   └── Claims/         # Claims management
│   ├── hooks/              # Custom React hooks
│   ├── services/           # API services
│   ├── utils/              # Utility functions
│   ├── styles/             # Global styles
│   ├── App.js
│   └── index.js
├── package.json
└── README.md
\`\`\`

## Installation

\`\`\`bash
# Install dependencies
npm install

# Start development server
npm start

# Build for production
npm run build
\`\`\`

## Environment Variables
Create `.env` file in root directory:

\`\`\`
REACT_APP_API_URL=http://localhost:5000/api
REACT_APP_TRON_NETWORK=shasta
REACT_APP_CONTRACT_ADDRESS=
\`\`\`

## Development Status
- [x] Project structure setup
- [ ] Wallet integration (Week 3)
- [ ] Staking UI (Week 4-5)
- [ ] Referral system (Week 7-8)
- [ ] Claims interface (Week 8-9)

## Week 1 Deliverables
- Initial wireframes for staking dashboard
- Referral system wireframes
- Project structure setup
