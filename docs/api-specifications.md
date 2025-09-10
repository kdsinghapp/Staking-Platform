# API Specifications - Staking Platform

## Base Configuration

**Base URL:** `https://api.stakingplatform.com/api/v1`  
**Authentication:** JWT Bearer Token  
**Content-Type:** `application/json`  
**Rate Limiting:** 100 requests per minute per IP

## Authentication Endpoints

### POST /auth/connect
Connect wallet and create/login user account.

**Request Body:**
\`\`\`json
{
  "walletAddress": "TRX_WALLET_ADDRESS",
  "signature": "SIGNED_MESSAGE",
  "message": "LOGIN_MESSAGE_WITH_TIMESTAMP"
}
\`\`\`

**Response (200):**
\`\`\`json
{
  "success": true,
  "data": {
    "token": "JWT_TOKEN",
    "refreshToken": "REFRESH_TOKEN",
    "user": {
      "id": "USER_ID",
      "walletAddress": "TRX_WALLET_ADDRESS",
      "referralCode": "REF_CODE",
      "createdAt": "2025-09-08T00:00:00Z"
    }
  }
}
\`\`\`

### POST /auth/refresh
Refresh JWT token using refresh token.

**Request Body:**
\`\`\`json
{
  "refreshToken": "REFRESH_TOKEN"
}
\`\`\`

**Response (200):**
\`\`\`json
{
  "success": true,
  "data": {
    "token": "NEW_JWT_TOKEN",
    "refreshToken": "NEW_REFRESH_TOKEN"
  }
}
\`\`\`

### GET /auth/profile
Get current user profile information.

**Headers:** `Authorization: Bearer JWT_TOKEN`

**Response (200):**
\`\`\`json
{
  "success": true,
  "data": {
    "id": "USER_ID",
    "walletAddress": "TRX_WALLET_ADDRESS",
    "referralCode": "REF_CODE",
    "referredBy": "REFERRER_CODE",
    "totalStaked": 1000.50,
    "totalRewards": 150.25,
    "activeStakes": 3,
    "createdAt": "2025-09-08T00:00:00Z"
  }
}
\`\`\`

## Staking Endpoints

### GET /staking/stats
Get user's staking statistics and overview.

**Headers:** `Authorization: Bearer JWT_TOKEN`

**Response (200):**
\`\`\`json
{
  "success": true,
  "data": {
    "totalStaked": 1000.50,
    "totalRewards": 150.25,
    "activeStakes": 3,
    "completedStakes": 2,
    "averageAPY": 12.5,
    "nextRewardDate": "2025-09-15T00:00:00Z",
    "stakes": [
      {
        "id": "STAKE_ID",
        "amount": 500.00,
        "lockPeriod": 90,
        "apy": 15.0,
        "startDate": "2025-09-01T00:00:00Z",
        "endDate": "2025-11-30T00:00:00Z",
        "status": "active",
        "rewardsEarned": 75.25,
        "canUnstake": false
      }
    ]
  }
}
\`\`\`

### POST /staking/stake
Create a new staking position.

**Headers:** `Authorization: Bearer JWT_TOKEN`

**Request Body:**
\`\`\`json
{
  "amount": 500.00,
  "lockPeriod": 90,
  "referralCode": "REF_CODE_OPTIONAL",
  "transactionHash": "TRON_TX_HASH"
}
\`\`\`

**Response (201):**
\`\`\`json
{
  "success": true,
  "data": {
    "stakeId": "STAKE_ID",
    "amount": 500.00,
    "lockPeriod": 90,
    "apy": 15.0,
    "startDate": "2025-09-08T00:00:00Z",
    "endDate": "2025-12-07T00:00:00Z",
    "estimatedRewards": 75.00,
    "contractStakeId": 123
  }
}
\`\`\`

### POST /staking/unstake
Unstake tokens from a staking position.

**Headers:** `Authorization: Bearer JWT_TOKEN`

**Request Body:**
\`\`\`json
{
  "stakeId": "STAKE_ID",
  "transactionHash": "TRON_TX_HASH"
}
\`\`\`

**Response (200):**
\`\`\`json
{
  "success": true,
  "data": {
    "stakeId": "STAKE_ID",
    "amountUnstaked": 500.00,
    "rewardsEarned": 75.25,
    "penalty": 0.00,
    "netAmount": 575.25,
    "unstakedAt": "2025-09-08T00:00:00Z"
  }
}
\`\`\`

### GET /staking/rewards
Get detailed reward calculations for user's stakes.

**Headers:** `Authorization: Bearer JWT_TOKEN`

**Query Parameters:**
- `stakeId` (optional): Specific stake ID
- `period` (optional): `daily`, `weekly`, `monthly`

**Response (200):**
\`\`\`json
{
  "success": true,
  "data": {
    "totalPendingRewards": 25.50,
    "totalClaimedRewards": 150.25,
    "rewardsByStake": [
      {
        "stakeId": "STAKE_ID",
        "pendingRewards": 15.25,
        "claimedRewards": 75.25,
        "nextRewardDate": "2025-09-09T00:00:00Z",
        "dailyReward": 2.05
      }
    ]
  }
}
\`\`\`

### POST /staking/claim-rewards
Claim pending rewards for specific stakes.

**Headers:** `Authorization: Bearer JWT_TOKEN`

**Request Body:**
\`\`\`json
{
  "stakeIds": ["STAKE_ID_1", "STAKE_ID_2"],
  "transactionHash": "TRON_TX_HASH"
}
\`\`\`

**Response (200):**
\`\`\`json
{
  "success": true,
  "data": {
    "totalClaimed": 40.75,
    "claimedByStake": [
      {
        "stakeId": "STAKE_ID_1",
        "amount": 25.50
      },
      {
        "stakeId": "STAKE_ID_2",
        "amount": 15.25
      }
    ],
    "claimedAt": "2025-09-08T00:00:00Z"
  }
}
\`\`\`

## Referral Endpoints

### GET /referral/stats
Get user's referral statistics and earnings.

**Headers:** `Authorization: Bearer JWT_TOKEN`

**Response (200):**
\`\`\`json
{
  "success": true,
  "data": {
    "referralCode": "REF_CODE",
    "totalReferrals": 15,
    "totalEarnings": 125.50,
    "pendingEarnings": 25.00,
    "referralsByLevel": {
      "level1": 8,
      "level2": 5,
      "level3": 2
    },
    "earningsByLevel": {
      "level1": 75.50,
      "level2": 35.00,
      "level3": 15.00
    }
  }
}
\`\`\`

### GET /referral/tree
Get referral tree structure for the user.

**Headers:** `Authorization: Bearer JWT_TOKEN`

**Query Parameters:**
- `depth` (optional): Maximum depth (default: 3)
- `limit` (optional): Results per level (default: 50)

**Response (200):**
\`\`\`json
{
  "success": true,
  "data": {
    "referralCode": "REF_CODE",
    "tree": [
      {
        "level": 1,
        "referrals": [
          {
            "walletAddress": "TRX_ADDRESS_MASKED",
            "joinDate": "2025-09-01T00:00:00Z",
            "totalStaked": 1000.00,
            "commissionEarned": 50.00,
            "isActive": true
          }
        ]
      }
    ]
  }
}
\`\`\`

### POST /referral/claim
Claim pending referral rewards.

**Headers:** `Authorization: Bearer JWT_TOKEN`

**Request Body:**
\`\`\`json
{
  "amount": 25.00,
  "transactionHash": "TRON_TX_HASH"
}
\`\`\`

**Response (200):**
\`\`\`json
{
  "success": true,
  "data": {
    "amountClaimed": 25.00,
    "remainingPending": 0.00,
    "claimedAt": "2025-09-08T00:00:00Z",
    "transactionHash": "TRON_TX_HASH"
  }
}
\`\`\`

## Platform Endpoints

### GET /platform/stats
Get platform-wide statistics (public endpoint).

**Response (200):**
\`\`\`json
{
  "success": true,
  "data": {
    "totalValueLocked": 1500000.00,
    "totalStakers": 2500,
    "totalRewardsDistributed": 125000.00,
    "averageAPY": 14.5,
    "activeStakes": 3200,
    "platformFee": 2.5
  }
}
\`\`\`

### GET /platform/apy-rates
Get current APY rates for different lock periods (public endpoint).

**Response (200):**
\`\`\`json
{
  "success": true,
  "data": {
    "rates": [
      {
        "lockPeriod": 30,
        "apy": 8.0,
        "minimumStake": 100.00
      },
      {
        "lockPeriod": 90,
        "apy": 12.0,
        "minimumStake": 100.00
      },
      {
        "lockPeriod": 180,
        "apy": 15.0,
        "minimumStake": 100.00
      },
      {
        "lockPeriod": 365,
        "apy": 20.0,
        "minimumStake": 100.00
      }
    ],
    "lastUpdated": "2025-09-08T00:00:00Z"
  }
}
\`\`\`

## Admin Endpoints

### GET /admin/users
Get all users with pagination and filtering.

**Headers:** `Authorization: Bearer ADMIN_JWT_TOKEN`

**Query Parameters:**
- `page` (optional): Page number (default: 1)
- `limit` (optional): Results per page (default: 50)
- `search` (optional): Search by wallet address
- `status` (optional): `active`, `inactive`

**Response (200):**
\`\`\`json
{
  "success": true,
  "data": {
    "users": [
      {
        "id": "USER_ID",
        "walletAddress": "TRX_ADDRESS",
        "totalStaked": 1000.00,
        "totalRewards": 150.00,
        "referralCount": 5,
        "isActive": true,
        "createdAt": "2025-09-01T00:00:00Z",
        "lastActive": "2025-09-08T00:00:00Z"
      }
    ],
    "pagination": {
      "currentPage": 1,
      "totalPages": 50,
      "totalUsers": 2500,
      "hasNext": true,
      "hasPrev": false
    }
  }
}
\`\`\`

### GET /admin/stakes
Get all stakes with filtering and analytics.

**Headers:** `Authorization: Bearer ADMIN_JWT_TOKEN`

**Query Parameters:**
- `page`, `limit`: Pagination
- `status`: `active`, `completed`, `withdrawn`
- `lockPeriod`: Filter by lock period
- `dateFrom`, `dateTo`: Date range filter

**Response (200):**
\`\`\`json
{
  "success": true,
  "data": {
    "stakes": [
      {
        "id": "STAKE_ID",
        "userId": "USER_ID",
        "walletAddress": "TRX_ADDRESS",
        "amount": 500.00,
        "lockPeriod": 90,
        "apy": 15.0,
        "status": "active",
        "rewardsEarned": 75.25,
        "startDate": "2025-09-01T00:00:00Z",
        "endDate": "2025-11-30T00:00:00Z"
      }
    ],
    "analytics": {
      "totalStakes": 3200,
      "totalValue": 1500000.00,
      "averageStakeSize": 468.75,
      "distributionByPeriod": {
        "30": 800,
        "90": 1200,
        "180": 800,
        "365": 400
      }
    }
  }
}
\`\`\`

### PUT /admin/apy-rates
Update APY rates for different lock periods.

**Headers:** `Authorization: Bearer ADMIN_JWT_TOKEN`

**Request Body:**
\`\`\`json
{
  "rates": [
    {
      "lockPeriod": 30,
      "apy": 9.0
    },
    {
      "lockPeriod": 90,
      "apy": 13.0
    }
  ],
  "effectiveDate": "2025-09-10T00:00:00Z"
}
\`\`\`

**Response (200):**
\`\`\`json
{
  "success": true,
  "data": {
    "updatedRates": [
      {
        "lockPeriod": 30,
        "oldAPY": 8.0,
        "newAPY": 9.0
      },
      {
        "lockPeriod": 90,
        "oldAPY": 12.0,
        "newAPY": 13.0
      }
    ],
    "effectiveDate": "2025-09-10T00:00:00Z",
    "updatedBy": "ADMIN_ID",
    "updatedAt": "2025-09-08T00:00:00Z"
  }
}
\`\`\`

### GET /admin/claims
Get all claims for review and processing.

**Headers:** `Authorization: Bearer ADMIN_JWT_TOKEN`

**Query Parameters:**
- `status`: `pending`, `approved`, `rejected`
- `type`: `stake_reward`, `referral_reward`
- `page`, `limit`: Pagination

**Response (200):**
\`\`\`json
{
  "success": true,
  "data": {
    "claims": [
      {
        "id": "CLAIM_ID",
        "userId": "USER_ID",
        "walletAddress": "TRX_ADDRESS",
        "type": "stake_reward",
        "amount": 50.00,
        "status": "pending",
        "submittedAt": "2025-09-08T00:00:00Z",
        "supportingDocs": ["DOC_URL_1", "DOC_URL_2"]
      }
    ],
    "summary": {
      "pending": 25,
      "approved": 150,
      "rejected": 5,
      "totalAmount": 12500.00
    }
  }
}
\`\`\`

### PUT /admin/claims/:claimId
Process a specific claim (approve/reject).

**Headers:** `Authorization: Bearer ADMIN_JWT_TOKEN`

**Request Body:**
\`\`\`json
{
  "action": "approve",
  "notes": "Claim verified and approved",
  "transactionHash": "TRON_TX_HASH"
}
\`\`\`

**Response (200):**
\`\`\`json
{
  "success": true,
  "data": {
    "claimId": "CLAIM_ID",
    "status": "approved",
    "processedBy": "ADMIN_ID",
    "processedAt": "2025-09-08T00:00:00Z",
    "notes": "Claim verified and approved",
    "transactionHash": "TRON_TX_HASH"
  }
}
\`\`\`

## Error Responses

### Standard Error Format
\`\`\`json
{
  "success": false,
  "error": {
    "code": "ERROR_CODE",
    "message": "Human readable error message",
    "details": "Additional error details if available"
  }
}
\`\`\`

### Common Error Codes
- `AUTH_REQUIRED` (401): Authentication required
- `INVALID_TOKEN` (401): Invalid or expired JWT token
- `INSUFFICIENT_PERMISSIONS` (403): Admin access required
- `VALIDATION_ERROR` (400): Request validation failed
- `RESOURCE_NOT_FOUND` (404): Requested resource not found
- `RATE_LIMIT_EXCEEDED` (429): Too many requests
- `INTERNAL_ERROR` (500): Server internal error
- `BLOCKCHAIN_ERROR` (502): Smart contract interaction failed

## Rate Limiting

**Standard Limits:**
- Public endpoints: 60 requests per minute
- Authenticated endpoints: 100 requests per minute
- Admin endpoints: 200 requests per minute

**Headers Returned:**
- `X-RateLimit-Limit`: Request limit per window
- `X-RateLimit-Remaining`: Remaining requests in window
- `X-RateLimit-Reset`: Window reset time (Unix timestamp)

## Webhook Endpoints (Future Implementation)

### POST /webhooks/stake-completed
Webhook for completed staking transactions.

### POST /webhooks/reward-distributed
Webhook for reward distribution events.

### POST /webhooks/referral-earned
Webhook for referral commission events.

This API specification provides a comprehensive foundation for the staking platform's backend services, ensuring clear communication between frontend, admin panel, and smart contract components.
