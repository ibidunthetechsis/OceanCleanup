# Ocean Cleanup Rewards Smart Contract

## Overview

Ocean Cleanup Rewards is a blockchain-based incentive system built on the Stacks blockchain using Clarity smart contracts. The platform enables volunteers to register their ocean cleanup activities, complete missions targeting specific ocean zones, and earn eco-tokens as rewards for their environmental contributions.

By leveraging blockchain technology, the system provides transparent, immutable records of conservation efforts while creating a gamified experience that encourages sustained participation in marine preservation initiatives.

## Features

- **Volunteer Registration**: Simple onboarding process for new ocean cleanup volunteers
- **Mission Creation**: Set plastic collection targets for specific ocean zones
- **Progress Tracking**: Real-time logging of cleanup activities and plastic collected
- **Eco-Token Rewards**: Automated reward distribution upon mission completion
- **Badge System**: Earn permanent achievement badges for each ocean zone cleaned
- **Reputation System**: Eco-score tracking and ocean guardian rank progression
- **Administrative Controls**: Secure fund management and ownership transfer capabilities

## Prerequisites

- [Clarinet](https://github.com/hirosystems/clarinet) - Clarity development environment
- [Stacks Wallet](https://www.hiro.so/wallet) - For interacting with the contract
- Basic understanding of Clarity smart contracts
- Node.js (v14 or higher) for testing tools

## Installation

1. Clone the repository:
```bash
git clone https://github.com/yourusername/ocean-cleanup-rewards.git
cd ocean-cleanup-rewards
```

2. Install Clarinet (if not already installed):
```bash
brew install clarinet
```

3. Initialize the project:
```bash
clarinet integrate
```

4. Run tests:
```bash
clarinet test
```

## Smart Contract Architecture

### Data Variables

- **contract-guardian** (principal): Address with administrative privileges
- **eco-fund** (uint): Total pool of eco-tokens available for rewards
- **volunteer-count** (uint): Number of registered volunteers

### Data Maps

#### ocean-volunteers
Stores comprehensive volunteer profiles:
- `eco-score` (uint): Accumulated reputation points
- `cleanup-sessions` (uint): Total number of cleanup activities
- `ocean-guardian-rank` (uint): Calculated tier level (1+)
- `last-contribution` (uint): Timestamp of last activity
- `tokens-collected` (uint): Total rewards earned
- `active-missions` (uint): Number of created missions

#### cleanup-missions
Tracks individual mission details:
- `plastic-target` (uint): Goal amount of plastic to collect
- `plastic-collected` (uint): Current progress
- `mission-expiry` (uint): Deadline timestamp
- `mission-success` (bool): Completion status
- `eco-tokens` (uint): Reward amount
- `ocean-zone` (string-ascii 20): Location identifier

#### eco-badges
Maintains achievement records:
- List of up to 10 badge titles per volunteer

## Functions

### Public Functions

#### `register-volunteer()`
Registers a new volunteer in the system.

**Returns**: `(ok true)` on success

**Errors**:
- `ERR-VOLUNTEER-REGISTERED`: Already registered

**Example**:
```clarity
(contract-call? .ocean-cleanup register-volunteer)
```

#### `launch-cleanup-mission(plastic-goal, deadline-time, zone-name)`
Creates a new cleanup mission.

**Parameters**:
- `plastic-goal` (uint): Target plastic amount
- `deadline-time` (uint): Mission deadline (future timestamp)
- `zone-name` (string-ascii 20): Ocean zone identifier

**Returns**: `(ok mission-number)`

**Example**:
```clarity
(contract-call? .ocean-cleanup launch-cleanup-mission u1000 u1735000000 "Pacific Gyre")
```

#### `report-cleanup(mission-number, plastic-amount)`
Logs cleanup progress for an active mission.

**Parameters**:
- `mission-number` (uint): Mission identifier
- `plastic-amount` (uint): Plastic collected in this session

**Returns**: `(ok {progress: uint, complete: bool, eco-score: uint})`

**Example**:
```clarity
(contract-call? .ocean-cleanup report-cleanup u1 u250)
```

#### `claim-eco-tokens(mission-number)`
Withdraws earned rewards for completed mission.

**Parameters**:
- `mission-number` (uint): Completed mission identifier

**Returns**: `(ok reward-amount)`

**Example**:
```clarity
(contract-call? .ocean-cleanup claim-eco-tokens u1)
```

### Read-Only Functions

#### `get-volunteer-info(volunteer)`
Retrieves complete volunteer profile data.

**Parameters**:
- `volunteer` (principal): Volunteer address

**Returns**: Volunteer profile or none

#### `get-mission-info(volunteer, mission-number)`
Fetches specific mission details.

**Parameters**:
- `volunteer` (principal): Volunteer address
- `mission-number` (uint): Mission identifier

**Returns**: Mission data or none

#### `get-volunteer-badges(volunteer)`
Returns list of earned badges.

**Parameters**:
- `volunteer` (principal): Volunteer address

**Returns**: List of badge titles or none

#### `get-platform-stats()`
Provides overall platform statistics.

**Returns**: `{total-volunteers: uint, eco-fund-balance: uint}`

### Administrative Functions

#### `deposit-eco-fund(token-amount)`
Adds funds to the reward pool (guardian only).

**Parameters**:
- `token-amount` (uint): Amount to deposit

**Returns**: `(ok true)`

#### `transfer-guardianship(new-guardian)`
Transfers contract ownership (guardian only).

**Parameters**:
- `new-guardian` (principal): New owner address

**Returns**: `(ok true)`

## Usage Examples

### Complete Workflow

```clarity
;; 1. Register as volunteer
(contract-call? .ocean-cleanup register-volunteer)

;; 2. Create a cleanup mission
(contract-call? .ocean-cleanup launch-cleanup-mission 
  u1000           ;; Collect 1000 units of plastic
  u1735000000     ;; Deadline timestamp
  "Mediterranean" ;; Zone name
)
;; Returns: (ok u1) - Mission ID

;; 3. Report cleanup progress (can be called multiple times)
(contract-call? .ocean-cleanup report-cleanup u1 u300)
;; Returns: (ok {progress: u300, complete: false, eco-score: u3000})

(contract-call? .ocean-cleanup report-cleanup u1 u700)
;; Returns: (ok {progress: u1000, complete: true, eco-score: u10000})

;; 4. Claim rewards after completion
(contract-call? .ocean-cleanup claim-eco-tokens u1)
;; Returns: (ok u1000) - Reward amount

;; 5. Check your profile
(contract-call? .ocean-cleanup get-volunteer-info tx-sender)

;; 6. View earned badges
(contract-call? .ocean-cleanup get-volunteer-badges tx-sender)
```

### Administrative Operations

```clarity
;; Fund the reward pool (guardian only)
(contract-call? .ocean-cleanup deposit-eco-fund u100000)

;; Transfer ownership (guardian only)
(contract-call? .ocean-cleanup transfer-guardianship 'ST1PQHQKV0RJXZFY1DGX8MNSNYVE3VGZJSRTPGZGM)
```

## Testing

Run the test suite:

```bash
clarinet test
```

Example test cases:

```clarity
;; Test volunteer registration
(define-public (test-registration)
  (let ((result (contract-call? .ocean-cleanup register-volunteer)))
    (asserts! (is-ok result) (err u1))
    (ok true)
  )
)

;; Test mission creation
(define-public (test-mission-creation)
  (begin
    (unwrap! (contract-call? .ocean-cleanup register-volunteer) (err u1))
    (let ((mission (contract-call? .ocean-cleanup launch-cleanup-mission u500 u1735000000 "Atlantic")))
      (asserts! (is-ok mission) (err u2))
      (ok true)
    )
  )
)
```

## Deployment

### Testnet Deployment

1. Configure your Clarinet.toml:
```toml
[network]
name = "testnet"
```

2. Deploy the contract:
```bash
clarinet deploy --testnet
```

### Mainnet Deployment

1. Update Clarinet.toml for mainnet
2. Deploy with verification:
```bash
clarinet deploy --mainnet
```

3. Fund the eco-fund immediately after deployment

## Error Codes

| Code | Constant | Description |
|------|----------|-------------|
| u100 | ERR-NOT-AUTHORIZED | Unauthorized administrative action |
| u101 | ERR-VOLUNTEER-REGISTERED | Volunteer already registered |
| u102 | ERR-NO-VOLUNTEER-DATA | Volunteer profile not found |
| u103 | ERR-INVALID-TARGET | Invalid mission parameters |
| u104 | ERR-POOL-EMPTY | Insufficient eco-fund balance |
| u105 | ERR-INVALID-AMOUNT | Invalid token amount |
| u106 | ERR-INVALID-CLEANUP | Invalid cleanup data |
| u107 | ERR-INVALID-MISSION | Mission not found or invalid |

## Scoring System

### Eco-Score Calculation
- Each unit of plastic collected = 10 eco-score points
- Formula: `eco-score += plastic-amount * 10`

### Ocean Guardian Rank
- Rank = 1 + (total_eco_score / 1000)
- Example ranks:
  - Rank 1: 0-999 points
  - Rank 2: 1000-1999 points
  - Rank 3: 2000-2999 points

### Reward Calculation
- Base rate: 100 tokens
- Formula: `reward = 100 * (plastic-goal / 100)`

## Integration Guide

### Frontend Integration Example

```javascript
// Connect to Stacks wallet
import { openContractCall } from '@stacks/connect';

// Register volunteer
const registerVolunteer = async () => {
  await openContractCall({
    contractAddress: 'ST1PQHQKV0RJXZFY1DGX8MNSNYVE3VGZJSRTPGZGM',
    contractName: 'ocean-cleanup',
    functionName: 'register-volunteer',
    functionArgs: [],
    network: 'testnet',
  });
};

// Launch mission
const launchMission = async (plasticGoal, deadline, zone) => {
  await openContractCall({
    contractAddress: 'ST1PQHQKV0RJXZFY1DGX8MNSNYVE3VGZJSRTPGZGM',
    contractName: 'ocean-cleanup',
    functionName: 'launch-cleanup-mission',
    functionArgs: [
      uintCV(plasticGoal),
      uintCV(deadline),
      stringAsciiCV(zone)
    ],
  });
};
```

## Use Cases

1. **Environmental NGOs**: Track volunteer impact and distribute rewards
2. **Beach Cleanup Programs**: Coordinate community cleanup efforts
3. **Corporate Sustainability**: Employee volunteer programs with incentives
4. **Educational Institutions**: Student environmental engagement tracking
5. **Eco-Tourism**: Tourist participation in conservation activities

## Security Considerations

- All administrative functions restricted to contract-guardian
- Deadline enforcement prevents late submissions
- Duplicate registration prevention
- Fund sufficiency checks before reward distribution
- Input validation on all parameters

## Roadmap

- [ ] Multi-token reward support
- [ ] Team-based missions
- [ ] Leaderboard integration
- [ ] Mobile app integration
- [ ] Satellite imagery verification
- [ ] Carbon credit integration

## Contributing

We welcome contributions! Please follow these steps:

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

