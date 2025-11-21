# RoboMint

Industrial automation protocol for minting synthetic assets that track robotics deployment, AI labor integration, and workforce automation trends on the Stacks blockchain.

## Overview

RoboMint is a Clarity smart contract that enables the creation of synthetic assets representing various aspects of industrial automation. The protocol mints fungible tokens (ROBO) backed by verifiable metrics from robotics deployments, AI workforce integration, and automation trend data. This creates a tokenized representation of the industrial automation economy.

## Features

- **Multi-Asset Type Minting**: Create synthetic assets for three distinct automation categories
  - Robotics Deployment Assets
  - AI Labor Integration Assets
  - Workforce Automation Trend Assets

- **Fungible Token System**: ROBO token standard with 6 decimals
  - Transfer and burn capabilities
  - Full balance and supply tracking
  - SIP-010 compatible functions

- **Granular Metrics Tracking**: Each asset type captures specific performance indicators
  - Robot deployment statistics and operational metrics
  - AI worker efficiency and cost reduction data
  - Automation trend analysis with temporal tracking

- **Access Control**: Authorized minter system for quality assurance
  - Owner-controlled minter authorization
  - Protocol activation toggle
  - Secure mint restrictions

- **Comprehensive Data Storage**: Separate data maps for each asset category with detailed metadata

## Technical Specifications

- **Blockchain**: Stacks
- **Language**: Clarity 3
- **Token Standard**: SIP-010 Fungible Token
- **Token Symbol**: ROBO
- **Token Decimals**: 6
- **Contract Version**: 1.0.0

### Asset Types

| Type ID | Category | Description |
|---------|----------|-------------|
| 1 | Robotics | Physical robot deployments and operational metrics |
| 2 | AI Labor | Artificial intelligence workforce integration |
| 3 | Automation | Workforce automation trends and impact analysis |

### Error Codes

| Code | Constant | Description |
|------|----------|-------------|
| u100 | err-owner-only | Operation restricted to contract owner |
| u101 | err-not-authorized | Unauthorized access attempt |
| u102 | err-invalid-amount | Invalid token amount specified |
| u103 | err-insufficient-balance | Insufficient token balance |
| u104 | err-asset-not-found | Requested asset does not exist |
| u105 | err-asset-already-exists | Asset ID collision |
| u106 | err-invalid-metrics | Invalid metric parameters |

## Installation

### Prerequisites

- [Clarinet](https://github.com/hirosystems/clarinet) v2.0 or higher
- [Node.js](https://nodejs.org/) v16 or higher (for testing)
- Stacks wallet for deployment

### Setup

1. Clone the repository:
```bash
git clone <repository-url>
cd RoboMint
```

2. Install dependencies:
```bash
cd RoboMint_contract
npm install
```

3. Verify contract syntax:
```bash
clarinet check
```

4. Run tests:
```bash
clarinet test
```

## Usage Examples

### Initialize Protocol

```clarity
;; Initialize the protocol (owner only)
(contract-call? .RoboMint initialize)
```

### Add Authorized Minter

```clarity
;; Add a new authorized minter (owner only)
(contract-call? .RoboMint add-authorized-minter 'SP2J6ZY48GV1EZ5V2V5RB9MP66SW86PYKKNRV9EJ7)
```

### Mint Robotics Asset

```clarity
;; Mint a synthetic asset for robotics deployment
(contract-call? .RoboMint mint-robotics-asset
    u50        ;; robot-count: 50 robots
    u720       ;; operational-hours: 720 hours
    u85        ;; productivity-index: 85%
    "Factory-A" ;; location
    u1000000   ;; value: 1 ROBO token
)
```

### Mint AI Labor Asset

```clarity
;; Mint a synthetic asset for AI labor integration
(contract-call? .RoboMint mint-ai-labor-asset
    u25        ;; ai-workers: 25 AI workers
    u150       ;; tasks-automated: 150 tasks
    u30        ;; efficiency-gain: 30%
    u200000    ;; cost-reduction: $200k equivalent
    u500000    ;; value: 0.5 ROBO token
)
```

### Mint Automation Trend Asset

```clarity
;; Mint a synthetic asset for automation trends
(contract-call? .RoboMint mint-automation-asset
    u45        ;; automation-percentage: 45%
    u75        ;; workforce-impact: 75 score
    "increasing" ;; trend-direction
    u750000    ;; value: 0.75 ROBO token
)
```

### Transfer Tokens

```clarity
;; Transfer ROBO tokens to another user
(contract-call? .RoboMint transfer
    u100000    ;; amount: 0.1 ROBO
    tx-sender  ;; sender
    'SP2J6ZY48GV1EZ5V2V5RB9MP66SW86PYKKNRV9EJ7 ;; recipient
    none       ;; optional memo
)
```

### Query Asset Data

```clarity
;; Get synthetic asset details
(contract-call? .RoboMint get-asset u1)

;; Get robotics deployment details
(contract-call? .RoboMint get-robotics-deployment u1)

;; Get AI labor metrics
(contract-call? .RoboMint get-ai-labor-metrics u2)

;; Get automation trends
(contract-call? .RoboMint get-automation-trends u3)

;; Get token balance
(contract-call? .RoboMint get-balance 'SP2J6ZY48GV1EZ5V2V5RB9MP66SW86PYKKNRV9EJ7)

;; Get total supply
(contract-call? .RoboMint get-total-supply)
```

## Contract Functions Documentation

### Public Functions

#### Administrative Functions

**initialize()**
- Initializes the protocol and sets the deployer as an authorized minter
- Access: Contract owner only
- Returns: `(response bool uint)`

**add-authorized-minter(minter: principal)**
- Adds a new principal to the authorized minters list
- Access: Contract owner only
- Parameters:
  - `minter`: Principal address to authorize
- Returns: `(response bool uint)`

**remove-authorized-minter(minter: principal)**
- Removes a principal from the authorized minters list
- Access: Contract owner only
- Parameters:
  - `minter`: Principal address to remove
- Returns: `(response bool uint)`

**set-protocol-active(active: bool)**
- Toggles the protocol active status
- Access: Contract owner only
- Parameters:
  - `active`: Boolean value for protocol status
- Returns: `(response bool uint)`

#### Minting Functions

**mint-robotics-asset(robot-count, operational-hours, productivity-index, location, value)**
- Mints a synthetic asset representing robotics deployment
- Access: Authorized minters only
- Parameters:
  - `robot-count`: Number of robots deployed (must be > 0)
  - `operational-hours`: Total operational hours
  - `productivity-index`: Productivity score (must be > 0)
  - `location`: Deployment location string (max 50 chars)
  - `value`: Token amount to mint (must be > 0)
- Returns: `(response uint uint)` - Asset ID on success

**mint-ai-labor-asset(ai-workers, tasks-automated, efficiency-gain, cost-reduction, value)**
- Mints a synthetic asset representing AI labor integration
- Access: Authorized minters only
- Parameters:
  - `ai-workers`: Number of AI workers (must be > 0)
  - `tasks-automated`: Number of automated tasks (must be > 0)
  - `efficiency-gain`: Efficiency improvement percentage
  - `cost-reduction`: Cost savings amount
  - `value`: Token amount to mint (must be > 0)
- Returns: `(response uint uint)` - Asset ID on success

**mint-automation-asset(automation-percentage, workforce-impact, trend-direction, value)**
- Mints a synthetic asset representing automation trends
- Access: Authorized minters only
- Parameters:
  - `automation-percentage`: Automation level 0-100 (must be <= 100)
  - `workforce-impact`: Impact score on workforce
  - `trend-direction`: Trend direction string (max 20 chars)
  - `value`: Token amount to mint (must be > 0)
- Returns: `(response uint uint)` - Asset ID on success

#### Token Functions

**transfer(amount, sender, recipient, memo)**
- Transfers ROBO tokens between principals
- Access: Sender only
- Parameters:
  - `amount`: Token amount to transfer (must be > 0)
  - `sender`: Sending principal (must be tx-sender)
  - `recipient`: Receiving principal
  - `memo`: Optional buffer for transaction memo
- Returns: `(response bool uint)`

**burn(amount)**
- Burns ROBO tokens from the caller's balance
- Access: Token holder
- Parameters:
  - `amount`: Token amount to burn (must be > 0)
- Returns: `(response bool uint)`

### Read-Only Functions

**get-name()**
- Returns: `(response string uint)` - "RoboMint Token"

**get-symbol()**
- Returns: `(response string uint)` - "ROBO"

**get-decimals()**
- Returns: `(response uint uint)` - u6

**get-balance(account: principal)**
- Returns: `(response uint uint)` - Account token balance

**get-total-supply()**
- Returns: `(response uint uint)` - Total token supply

**get-token-uri()**
- Returns: `(response (optional string) uint)` - Token metadata URI

**get-asset(asset-id: uint)**
- Returns: `(response (optional tuple) uint)` - Synthetic asset details

**get-robotics-deployment(asset-id: uint)**
- Returns: `(response (optional tuple) uint)` - Robotics deployment data

**get-ai-labor-metrics(asset-id: uint)**
- Returns: `(response (optional tuple) uint)` - AI labor metrics

**get-automation-trends(asset-id: uint)**
- Returns: `(response (optional tuple) uint)` - Automation trend data

**get-total-assets-minted()**
- Returns: `(response uint uint)` - Total number of assets created

**get-user-asset-count(user: principal)**
- Returns: `(response uint uint)` - Number of assets minted by user

**is-protocol-active()**
- Returns: `(response bool uint)` - Protocol active status

**is-authorized-minter(user: principal)**
- Returns: `bool` - Whether user is authorized to mint

**get-contract-owner()**
- Returns: `(response principal uint)` - Contract owner address

## Deployment Guide

### Testnet Deployment

1. Configure your testnet wallet in Clarinet:
```bash
clarinet integrate
```

2. Deploy to testnet:
```bash
clarinet deployment generate --testnet
clarinet deployment apply -p deployments/testnet-plan.yaml
```

3. Initialize the protocol:
```bash
clarinet console --testnet
```
```clarity
(contract-call? .RoboMint initialize)
```

### Mainnet Deployment

1. Review and audit the contract thoroughly
2. Configure mainnet deployment:
```bash
clarinet deployment generate --mainnet
```

3. Review the deployment plan in `deployments/mainnet-plan.yaml`

4. Deploy with sufficient STX for transaction fees:
```bash
clarinet deployment apply -p deployments/mainnet-plan.yaml
```

5. Verify deployment on Stacks explorer

6. Initialize the protocol and configure authorized minters

### Post-Deployment Checklist

- [ ] Initialize protocol by calling `initialize()`
- [ ] Add authorized minters using `add-authorized-minter()`
- [ ] Verify protocol is active with `is-protocol-active()`
- [ ] Test minting functionality with small amounts
- [ ] Document contract address and transaction IDs
- [ ] Set up monitoring for contract events
- [ ] Configure frontend/backend integration

## Security Notes

### Access Control

- **Owner Privileges**: The contract owner has exclusive rights to:
  - Add/remove authorized minters
  - Toggle protocol active status
  - Initial protocol initialization

- **Authorized Minters**: Only principals explicitly authorized can mint synthetic assets

- **User Controls**: Token holders can freely transfer and burn their tokens

### Best Practices

1. **Minter Management**:
   - Carefully vet all authorized minters
   - Remove minters when no longer needed
   - Regularly audit the minter list

2. **Metric Validation**:
   - All metrics are validated on-chain
   - Invalid metrics will cause transaction failure
   - Ensure data quality before minting

3. **Protocol Status**:
   - Use `set-protocol-active(false)` to pause minting in emergencies
   - Token transfers remain functional even when protocol is paused
   - Only affects new asset creation

4. **Value Assignment**:
   - Token values should correlate with real-world automation metrics
   - Implement off-chain validation before on-chain minting
   - Consider oracle integration for automated metric verification

### Known Limitations

- No built-in asset burning or redemption mechanism
- Asset metadata is immutable once created
- No automatic value adjustment based on metric changes
- Limited to ASCII strings for location and trend direction fields
- No built-in oracle integration for external data verification

### Audit Recommendations

Before production use, consider professional security audit focusing on:
- Access control mechanisms
- Token economics and minting logic
- Data validation and bounds checking
- Reentrancy and race condition analysis
- Integration security with external systems

## Contributing

Contributions are welcome! Please follow these guidelines:

1. Fork the repository
2. Create a feature branch
3. Write tests for new functionality
4. Ensure all tests pass with `clarinet test`
5. Submit a pull request with detailed description

## License

This project is licensed under the terms specified in the repository.

## Support

For questions, issues, or feature requests:
- Open an issue on GitHub
- Review existing documentation
- Check Clarity language references

## References

- [Stacks Documentation](https://docs.stacks.co/)
- [Clarity Language Reference](https://docs.stacks.co/clarity/overview)
- [Clarinet Documentation](https://github.com/hirosystems/clarinet)
- [SIP-010 Fungible Token Standard](https://github.com/stacksgov/sips/blob/main/sips/sip-010/sip-010-fungible-token-standard.md)
