# Staking Platform - Wireframes & UI Specifications

## Overview
This document contains detailed wireframes and UI specifications for all components of the staking platform, completed as part of Week 1 deliverables.

## Frontend Application Wireframes

### 1. Landing Page
**Purpose:** First impression and platform introduction

**Layout Structure:**
\`\`\`
┌─────────────────────────────────────────────────────────┐
│ Header: Logo | Navigation | Connect Wallet Button       │
├─────────────────────────────────────────────────────────┤
│ Hero Section:                                           │
│ ┌─────────────────┐ ┌─────────────────────────────────┐ │
│ │ Headline Text   │ │ Key Metrics Cards:              │ │
│ │ Subheading      │ │ • Total Value Locked            │ │
│ │ CTA Buttons     │ │ • Active Stakers                │ │
│ └─────────────────┘ │ • Average APY                   │ │
│                     │ • Total Rewards Distributed     │ │
│                     └─────────────────────────────────┘ │
├─────────────────────────────────────────────────────────┤
│ APY Tiers Section:                                      │
│ ┌─────┐ ┌─────┐ ┌─────┐ ┌─────┐                       │
│ │30d  │ │90d  │ │180d │ │365d │                       │
│ │8%   │ │12%  │ │15%  │ │20%  │                       │
│ │APY  │ │APY  │ │APY  │ │APY  │                       │
│ └─────┘ └─────┘ └─────┘ └─────┘                       │
├─────────────────────────────────────────────────────────┤
│ How It Works Section (3-step process)                   │
├─────────────────────────────────────────────────────────┤
│ Footer: Links | Social | Legal                          │
└─────────────────────────────────────────────────────────┘
\`\`\`

**Key Elements:**
- Prominent "Connect Wallet" button
- Real-time platform statistics
- Clear APY tier visualization
- Simple 3-step process explanation
- Trust indicators and security badges

### 2. Dashboard (Post-Login)
**Purpose:** User's main control center

**Layout Structure:**
\`\`\`
┌─────────────────────────────────────────────────────────┐
│ Header: Logo | Dashboard | Referrals | Profile | Logout │
├─────────────────────────────────────────────────────────┤
│ Welcome Section:                                        │
│ "Welcome back, 0x1234...5678" | Total Portfolio Value  │
├─────────────────────────────────────────────────────────┤
│ Quick Stats Cards:                                      │
│ ┌─────────────┐ ┌─────────────┐ ┌─────────────┐       │
│ │Total Staked │ │Total Rewards│ │Active Stakes│       │
│ │$1,250.50    │ │$187.25      │ │3 positions  │       │
│ └─────────────┘ └─────────────┘ └─────────────┘       │
├─────────────────────────────────────────────────────────┤
│ Active Stakes Table:                                    │
│ ┌─────────────────────────────────────────────────────┐ │
│ │Amount│Lock Period│APY │Start Date│Rewards│Actions  │ │
│ │$500  │90 days    │12% │Sep 1     │$45.25 │[Claim] │ │
│ │$750  │180 days   │15% │Aug 15    │$92.50 │[Claim] │ │
│ └─────────────────────────────────────────────────────┘ │
├─────────────────────────────────────────────────────────┤
│ Quick Actions:                                          │
│ [New Stake] [Claim All Rewards] [View History]         │
└─────────────────────────────────────────────────────────┘
\`\`\`

**Key Features:**
- Portfolio overview at a glance
- Active stakes management
- Quick action buttons
- Real-time reward calculations
- Transaction history access

### 3. Staking Interface
**Purpose:** Create new staking positions

**Layout Structure:**
\`\`\`
┌─────────────────────────────────────────────────────────┐
│ Header Navigation                                       │
├─────────────────────────────────────────────────────────┤
│ Staking Form:                                          │
│ ┌─────────────────────────────────────────────────────┐ │
│ │ Amount to Stake:                                    │ │
│ │ ┌─────────────────┐ [Max] [25%] [50%] [75%]        │ │
│ │ │ 0.00 TRX        │                                 │ │
│ │ └─────────────────┘                                 │ │
│ │                                                     │ │
│ │ Lock Period Selection:                              │ │
│ │ ○ 30 days (8% APY)   ○ 90 days (12% APY)          │ │
│ │ ○ 180 days (15% APY) ○ 365 days (20% APY)         │ │
│ │                                                     │ │
│ │ Referral Code (Optional):                          │ │
│ │ ┌─────────────────┐                                 │ │
│ │ │ Enter code      │                                 │ │
│ │ └─────────────────┘                                 │ │
│ └─────────────────────────────────────────────────────┘ │
├─────────────────────────────────────────────────────────┤
│ Calculation Preview:                                    │
│ ┌─────────────────────────────────────────────────────┐ │
│ │ Stake Amount:     500.00 TRX                        │ │
│ │ Lock Period:      90 days                           │ │
│ │ APY Rate:         12%                               │ │
│ │ Estimated Rewards: 14.79 TRX                        │ │
│ │ Maturity Date:    Dec 7, 2025                       │ │
│ │ Total Return:     514.79 TRX                        │ │
│ └─────────────────────────────────────────────────────┘ │
├─────────────────────────────────────────────────────────┤
│ [Cancel] [Confirm Stake]                               │
└─────────────────────────────────────────────────────────┘
\`\`\`

**Key Features:**
- Amount input with quick percentage buttons
- Visual APY tier selection
- Real-time calculation preview
- Referral code integration
- Clear confirmation flow

### 4. Referral Dashboard
**Purpose:** Manage referral program and earnings

**Layout Structure:**
\`\`\`
┌─────────────────────────────────────────────────────────┐
│ Header Navigation                                       │
├─────────────────────────────────────────────────────────┤
│ Referral Overview:                                      │
│ ┌─────────────────────────────────────────────────────┐ │
│ │ Your Referral Code: REF123456                       │ │
│ │ [Copy Link] [Share] [QR Code]                       │ │
│ └─────────────────────────────────────────────────────┘ │
├─────────────────────────────────────────────────────────┤
│ Earnings Summary:                                       │
│ ┌─────────────┐ ┌─────────────┐ ┌─────────────┐       │
│ │Total Earned │ │Pending      │ │Total Refs   │       │
│ │125.50 TRX   │ │25.00 TRX    │ │15 people    │       │
│ └─────────────┘ └─────────────┘ └─────────────┘       │
├─────────────────────────────────────────────────────────┤
│ Commission Breakdown:                                   │
│ ┌─────────────────────────────────────────────────────┐ │
│ │ Level 1 (5%): 8 referrals → 75.50 TRX              │ │
│ │ Level 2 (3%): 5 referrals → 35.00 TRX              │ │
│ │ Level 3 (1%): 2 referrals → 15.00 TRX              │ │
│ └─────────────────────────────────────────────────────┘ │
├─────────────────────────────────────────────────────────┤
│ Referral Tree Visualization:                           │
│ ┌─────────────────────────────────────────────────────┐ │
│ │        You                                          │ │
│ │    ┌─────┴─────┐                                    │ │
│ │   L1₁        L1₂                                    │ │
│ │  ┌─┴─┐      ┌─┴─┐                                  │ │
│ │ L2₁ L2₂    L2₃ L2₄                                 │ │
│ └─────────────────────────────────────────────────────┘ │
├─────────────────────────────────────────────────────────┤
│ [Claim Pending Rewards] [View Detailed History]        │
└─────────────────────────────────────────────────────────┘
\`\`\`

**Key Features:**
- Easy referral code sharing
- Multi-level commission tracking
- Visual referral tree
- Earnings breakdown by level
- Claim functionality

### 5. Claims Interface
**Purpose:** Submit and track reward claims

**Layout Structure:**
\`\`\`
┌─────────────────────────────────────────────────────────┐
│ Header Navigation                                       │
├─────────────────────────────────────────────────────────┤
│ Claims Overview:                                        │
│ ┌─────────────┐ ┌─────────────┐ ┌─────────────┐       │
│ │Pending      │ │Approved     │ │Total Claimed│       │
│ │2 claims     │ │15 claims    │ │1,250.50 TRX │       │
│ └─────────────┘ └─────────────┘ └─────────────┘       │
├─────────────────────────────────────────────────────────┤
│ New Claim Form:                                         │
│ ┌─────────────────────────────────────────────────────┐ │
│ │ Claim Type:                                         │ │
│ │ ○ Staking Rewards  ○ Referral Rewards              │ │
│ │                                                     │ │
│ │ Amount: ┌─────────────┐ TRX                         │ │
│ │         │ 0.00        │                             │ │
│ │         └─────────────┘                             │ │
│ │                                                     │ │
│ │ Description:                                        │ │
│ │ ┌─────────────────────────────────────────────────┐ │ │
│ │ │ Describe your claim...                          │ │ │
│ │ └─────────────────────────────────────────────────┘ │ │
│ │                                                     │ │
│ │ Supporting Documents:                               │ │
│ │ [Upload Files] [Add Screenshot]                     │ │
│ └─────────────────────────────────────────────────────┘ │
├─────────────────────────────────────────────────────────┤
│ Claims History:                                         │
│ ┌─────────────────────────────────────────────────────┐ │
│ │Type    │Amount │Status   │Date      │Actions        │ │
│ │Staking │50 TRX │Approved │Sep 5     │[View Details] │ │
│ │Referral│25 TRX │Pending  │Sep 8     │[View Details] │ │
│ └─────────────────────────────────────────────────────┘ │
├─────────────────────────────────────────────────────────┤
│ [Submit New Claim] [Download History]                   │
└─────────────────────────────────────────────────────────┘
\`\`\`

**Key Features:**
- Claim type selection
- File upload capability
- Status tracking
- Historical claims view
- Detailed claim information

## Admin Panel Wireframes

### 1. Admin Dashboard
**Purpose:** High-level platform overview for administrators

**Layout Structure:**
\`\`\`
┌─────────────────────────────────────────────────────────┐
│ Admin Header: Logo | Dashboard | Users | Stakes | Claims│
├─────────────────────────────────────────────────────────┤
│ Key Metrics Row:                                        │
│ ┌─────────────┐ ┌─────────────┐ ┌─────────────┐       │
│ │Total TVL    │ │Active Users │ │Pending Claims│       │
│ │$1.5M        │ │2,500        │ │25           │       │
│ └─────────────┘ └─────────────┘ └─────────────┘       │
├─────────────────────────────────────────────────────────┤
│ Platform Performance Charts:                           │
│ ┌─────────────────────────────────────────────────────┐ │
│ │ TVL Growth Over Time                                │ │
│ │ ┌─────────────────────────────────────────────────┐ │ │
│ │ │     📈 Line Chart                               │ │ │
│ │ └─────────────────────────────────────────────────┘ │ │
│ └─────────────────────────────────────────────────────┘ │
├─────────────────────────────────────────────────────────┤
│ Recent Activity Feed:                                   │
│ ┌─────────────────────────────────────────────────────┐ │
│ │ • New stake: 500 TRX by 0x1234...5678              │ │
│ │ • Claim approved: 25 TRX for user 0x9876...4321    │ │
│ │ • APY updated: 90-day tier increased to 13%        │ │
│ │ • New user registered: 0x5555...1111               │ │
│ └─────────────────────────────────────────────────────┘ │
├─────────────────────────────────────────────────────────┤
│ Quick Actions:                                          │
│ [Update APY Rates] [Review Claims] [Export Reports]     │
└─────────────────────────────────────────────────────────┘
\`\`\`

### 2. APY Configuration Panel
**Purpose:** Manage reward rates and platform parameters

**Layout Structure:**
\`\`\`
┌─────────────────────────────────────────────────────────┐
│ Admin Navigation                                        │
├─────────────────────────────────────────────────────────┤
│ Current APY Rates:                                      │
│ ┌─────────────────────────────────────────────────────┐ │
│ │ Lock Period │ Current APY │ Min Stake │ Last Updated │ │
│ │ 30 days     │ 8.0%        │ 100 TRX   │ Sep 1, 2025  │ │
│ │ 90 days     │ 12.0%       │ 100 TRX   │ Sep 1, 2025  │ │
│ │ 180 days    │ 15.0%       │ 100 TRX   │ Sep 1, 2025  │ │
│ │ 365 days    │ 20.0%       │ 100 TRX   │ Sep 1, 2025  │ │
│ └─────────────────────────────────────────────────────┘ │
├─────────────────────────────────────────────────────────┤
│ Update APY Rates:                                       │
│ ┌─────────────────────────────────────────────────────┐ │
│ │ 30 days:  ┌─────┐ %  Min Stake: ┌─────┐ TRX        │ │
│ │           │ 8.5 │                │ 100 │             │ │
│ │           └─────┘                └─────┘             │ │
│ │                                                     │ │
│ │ 90 days:  ┌─────┐ %  Min Stake: ┌─────┐ TRX        │ │
│ │           │12.5 │                │ 100 │             │ │
│ │           └─────┘                └─────┘             │ │
│ │                                                     │ │
│ │ Effective Date: ┌─────────────┐                     │ │
│ │                 │ Sep 10, 2025│                     │ │
│ │                 └─────────────┘                     │ │
│ └─────────────────────────────────────────────────────┘ │
├─────────────────────────────────────────────────────────┤
│ Platform Settings:                                      │
│ ┌─────────────────────────────────────────────────────┐ │
│ │ Platform Fee: ┌─────┐ %                             │ │
│ │               │ 2.5 │                               │ │
│ │               └─────┘                               │ │
│ │                                                     │ │
│ │ Referral Rates:                                     │ │
│ │ Level 1: ┌─────┐ %  Level 2: ┌─────┐ %            │ │
│ │          │ 5.0 │             │ 3.0 │               │ │
│ │          └─────┘             └─────┘               │ │
│ │                                                     │ │
│ │ Level 3: ┌─────┐ %                                 │ │
│ │          │ 1.0 │                                   │ │
│ │          └─────┘                                   │ │
│ └─────────────────────────────────────────────────────┘ │
├─────────────────────────────────────────────────────────┤
│ [Preview Changes] [Apply Updates] [Schedule Update]     │
└─────────────────────────────────────────────────────────┘
\`\`\`

### 3. User Management Interface
**Purpose:** Monitor and manage user accounts

**Layout Structure:**
\`\`\`
┌─────────────────────────────────────────────────────────┐
│ Admin Navigation                                        │
├─────────────────────────────────────────────────────────┤
│ User Search & Filters:                                  │
│ ┌─────────────────────────────────────────────────────┐ │
│ │ Search: ┌─────────────────┐ [Search]                 │ │
│ │         │ Wallet address  │                          │ │
│ │         └─────────────────┘                          │ │
│ │                                                     │ │
│ │ Filters: [Active] [Inactive] [High Value] [Recent]  │ │
│ └─────────────────────────────────────────────────────┘ │
├─────────────────────────────────────────────────────────┤
│ Users Table:                                            │
│ ┌─────────────────────────────────────────────────────┐ │
│ │Wallet Address │Stakes│Rewards│Referrals│Status│Actions│ │
│ │0x1234...5678  │3     │150 TRX│5        │Active│[View] │ │
│ │0x9876...4321  │1     │25 TRX │0        │Active│[View] │ │
│ │0x5555...1111  │0     │0 TRX  │2        │New   │[View] │ │
│ └─────────────────────────────────────────────────────┘ │
├─────────────────────────────────────────────────────────┤
│ User Details Panel (when selected):                    │
│ ┌─────────────────────────────────────────────────────┐ │
│ │ User: 0x1234...5678                                 │ │
│ │ Joined: Sep 1, 2025                                 │ │
│ │ Last Active: Sep 8, 2025                            │ │
│ │                                                     │ │
│ │ Staking Summary:                                    │ │
│ │ • Total Staked: 1,500 TRX                          │ │
│ │ • Active Stakes: 3                                  │ │
│ │ • Total Rewards: 150 TRX                           │ │
│ │                                                     │ │
│ │ Referral Summary:                                   │ │
│ │ • Direct Referrals: 5                              │ │
│ │ • Total Network: 12                                │ │
│ │ • Commission Earned: 75 TRX                        │ │
│ │                                                     │ │
│ │ [View Full History] [Send Message] [Flag Account]   │ │
│ └─────────────────────────────────────────────────────┘ │
└─────────────────────────────────────────────────────────┘
\`\`\`

### 4. Claims Management Interface
**Purpose:** Review and process user claims

**Layout Structure:**
\`\`\`
┌─────────────────────────────────────────────────────────┐
│ Admin Navigation                                        │
├─────────────────────────────────────────────────────────┤
│ Claims Queue Overview:                                  │
│ ┌─────────────┐ ┌─────────────┐ ┌─────────────┐       │
│ │Pending      │ │Approved     │ │Rejected     │       │
│ │25 claims    │ │150 claims   │ │5 claims     │       │
│ └─────────────┘ └─────────────┘ └─────────────┘       │
├─────────────────────────────────────────────────────────┤
│ Claims Filter & Sort:                                   │
│ ┌─────────────────────────────────────────────────────┐ │
│ │ Status: [All] [Pending] [Approved] [Rejected]       │ │
│ │ Type: [All] [Staking] [Referral]                    │ │
│ │ Sort: [Date] [Amount] [Priority]                    │ │
│ └─────────────────────────────────────────────────────┘ │
├─────────────────────────────────────────────────────────┤
│ Claims List:                                            │
│ ┌─────────────────────────────────────────────────────┐ │
│ │ID   │User      │Type    │Amount│Date │Status │Actions│ │
│ │C001 │0x12...78 │Staking │50 TRX│Sep 8│Pending│[Review]│ │
│ │C002 │0x98...21 │Referral│25 TRX│Sep 7│Pending│[Review]│ │
│ │C003 │0x55...11 │Staking │75 TRX│Sep 6│Pending│[Review]│ │
│ └─────────────────────────────────────────────────────┘ │
├─────────────────────────────────────────────────────────┤
│ Claim Review Panel (when selected):                    │
│ ┌─────────────────────────────────────────────────────┐ │
│ │ Claim ID: C001                                      │ │
│ │ User: 0x1234...5678                                 │ │
│ │ Type: Staking Rewards                               │ │
│ │ Amount: 50.00 TRX                                   │ │
│ │ Submitted: Sep 8, 2025 10:30 AM                     │ │
│ │                                                     │ │
│ │ Description:                                        │ │
│ │ "Claiming rewards for 90-day stake completed..."    │ │
│ │                                                     │ │
│ │ Supporting Documents:                               │ │
│ │ 📎 transaction_proof.png                           │ │
│ │ 📎 stake_screenshot.jpg                            │ │
│ │                                                     │ │
│ │ Admin Notes:                                        │ │
│ │ ┌─────────────────────────────────────────────────┐ │ │
│ │ │ Add review notes...                             │ │ │
│ │ └─────────────────────────────────────────────────┘ │ │
│ │                                                     │ │
│ │ [Approve] [Reject] [Request More Info]              │ │
│ └─────────────────────────────────────────────────────┘ │
└─────────────────────────────────────────────────────────┘
\`\`\`

### 5. System Monitoring Interface
**Purpose:** Monitor platform health and performance

**Layout Structure:**
\`\`\`
┌─────────────────────────────────────────────────────────┐
│ Admin Navigation                                        │
├─────────────────────────────────────────────────────────┤
│ System Health Status:                                   │
│ ┌─────────────┐ ┌─────────────┐ ┌─────────────┐       │
│ │API Status   │ │Database     │ │Smart Contract│       │
│ │🟢 Online    │ │🟢 Healthy   │ │🟢 Active     │       │
│ └─────────────┘ └─────────────┘ └─────────────┘       │
├─────────────────────────────────────────────────────────┤
│ Performance Metrics:                                    │
│ ┌─────────────────────────────────────────────────────┐ │
│ │ API Response Time: 245ms (avg last 24h)             │ │
│ │ Database Queries: 1,250/min (avg)                   │ │
│ │ Active Connections: 45/100                          │ │
│ │ Error Rate: 0.02% (last 24h)                        │ │
│ └─────────────────────────────────────────────────────┘ │
├─────────────────────────────────────────────────────────┤
│ Real-time Activity Monitor:                            │
│ ┌─────────────────────────────────────────────────────┐ │
│ │ 🔵 10:45:23 - New stake: 500 TRX                   │ │
│ │ 🟢 10:44:15 - Reward claimed: 25 TRX               │ │
│ │ 🟡 10:43:02 - New user registration                │ │
│ │ 🔵 10:42:18 - Unstake request: 750 TRX             │ │
│ │ 🟢 10:41:55 - Referral commission: 15 TRX          │ │
│ └─────────────────────────────────────────────────────┘ │
├─────────────────────────────────────────────────────────┤
│ Alert Configuration:                                    │
│ ┌─────────────────────────────────────────────────────┐ │
│ │ ☑ High error rate (>1%)                            │ │
│ │ ☑ Slow response time (>500ms)                      │ │
│ │ ☑ Large stake transactions (>10,000 TRX)           │ │
│ │ ☑ Unusual user activity                            │ │
│ │ ☑ Smart contract failures                          │ │
│ └─────────────────────────────────────────────────────┘ │
├─────────────────────────────────────────────────────────┤
│ [Export Logs] [Generate Report] [Emergency Pause]       │
└─────────────────────────────────────────────────────────┘
\`\`\`

## Mobile Responsive Considerations

### Key Breakpoints:
- **Mobile:** 320px - 768px
- **Tablet:** 768px - 1024px  
- **Desktop:** 1024px+

### Mobile-First Adaptations:
1. **Navigation:** Hamburger menu for mobile
2. **Cards:** Stack vertically on small screens
3. **Tables:** Horizontal scroll or card layout
4. **Forms:** Full-width inputs with larger touch targets
5. **Charts:** Simplified mobile versions

## Design System Elements

### Color Palette:
- **Primary:** #2563EB (Blue)
- **Secondary:** #10B981 (Green)
- **Accent:** #F59E0B (Amber)
- **Neutral:** #6B7280 (Gray)
- **Background:** #F9FAFB (Light Gray)

### Typography:
- **Headings:** Inter, Bold (24px, 20px, 18px)
- **Body:** Inter, Regular (16px, 14px)
- **Captions:** Inter, Medium (12px)

### Component Specifications:
- **Buttons:** 44px height minimum (touch-friendly)
- **Input Fields:** 48px height with 16px padding
- **Cards:** 8px border radius, subtle shadow
- **Spacing:** 8px, 16px, 24px, 32px grid system

This comprehensive wireframe documentation provides the foundation for implementing all user interfaces across the staking platform, ensuring consistent user experience and efficient development workflow.
