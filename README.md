# PegForge Synthetic Asset Protocol

> Revolutionary cross-chain synthetic asset platform enabling seamless Bitcoin derivative creation with autonomous risk management and elastic collateral optimization

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Clarity](https://img.shields.io/badge/Clarity-Smart%20Contract-blue)](https://clarity-lang.org/)
[![Stacks](https://img.shields.io/badge/Stacks-Blockchain-orange)](https://stacks.co/)

## 🚀 Overview

PegForge represents the next evolution in decentralized finance, transforming how users interact with Bitcoin through synthetic assets. The protocol empowers users to unlock Bitcoin's liquidity potential by minting value-pegged synthetic tokens backed by over-collateralized BTC reserves.

Whether you're seeking to maximize capital efficiency, hedge positions, or participate in yield strategies, PegForge provides institutional-grade infrastructure with retail accessibility.

## ✨ Core Innovations

- **🧠 Intelligent Collateral Management** - Self-adjusting ratios with dynamic optimization
- **🛡️ Multi-layered Liquidation Protection** - Advanced penalty optimization algorithms
- **📡 Real-time Price Oracle Integration** - Built-in staleness detection and failsafes
- **🚨 Emergency Circuit Breakers** - Black swan event protection mechanisms
- **🏛️ Transparent Governance** - Community-driven parameter updates
- **⚡ Gas-optimized Operations** - Cost-effective DeFi participation

## 🏗️ System Architecture

```mermaid
graph TB
    subgraph "User Layer"
        U[Users]
        UI[Frontend Interface]
    end
    
    subgraph "Protocol Layer"
        PC[PegForge Contract]
        PO[Price Oracle]
        LM[Liquidation Manager]
        VM[Vault Manager]
    end
    
    subgraph "Token Layer"
        VBTC[Vault-BTC Token]
        BTC[Bitcoin Collateral]
    end
    
    subgraph "Data Layer"
        UV[User Vaults Map]
        LE[Liquidation Events]
        PS[Protocol State]
    end
    
    U --> UI
    UI --> PC
    PC --> PO
    PC --> VM
    PC --> LM
    VM --> UV
    LM --> LE
    PC --> PS
    PC --> VBTC
    VM --> BTC
```

## 📋 Contract Architecture

### Core Components

#### 1. **Vault Management System**

- **Individual Vault Tracking**: Monitors collateral, debt, and stability fees per user
- **Global State Management**: Tracks total collateral locked and protocol metrics
- **Risk Assessment**: Real-time collateralization ratio calculations

#### 2. **Price Oracle Interface**

- **Real-time Price Feeds**: BTC/USD price integration with staleness detection
- **Oracle Failsafe**: Automatic error handling for price feed failures
- **24-hour Update Cycle**: Ensures price freshness within acceptable bounds

#### 3. **Liquidation Engine**

- **Automated Liquidation**: Systematic under-collateralized vault liquidation
- **Penalty Optimization**: 10% liquidation penalty for protocol stability
- **Transparency Audit Trail**: Complete liquidation event logging

#### 4. **Governance Framework**

- **Parameter Updates**: Dynamic collateral ratio adjustments (120%-300%)
- **Emergency Controls**: Protocol-wide shutdown and resume capabilities
- **Owner-only Functions**: Secure administrative access controls

## 📊 Data Flow

```mermaid
sequenceDiagram
    participant User
    participant Contract
    participant Oracle
    participant VaultBTC
    
    User->>Contract: mint-synthetic-btc(collateral, amount)
    Contract->>Oracle: get-btc-price()
    Oracle-->>Contract: Current BTC Price
    Contract->>Contract: Validate collateral ratio
    Contract->>VaultBTC: ft-mint(amount, user)
    Contract->>Contract: Update vault state
    Contract-->>User: Minted VBTC tokens
    
    Note over Contract: Liquidation Process
    Contract->>Contract: Check vault health
    Contract->>VaultBTC: ft-burn(debt-amount)
    Contract->>Contract: Seize collateral + penalty
    Contract->>Contract: Update liquidation events
```

## 🔧 Key Functions

### Vault Operations

#### `mint-synthetic-btc`

Creates or adds to existing vault and mints VBTC tokens

```clarity
(mint-synthetic-btc (collateral-amount uint) (mint-amount uint))
```

#### `redeem-synthetic-btc`

Burns VBTC and withdraws collateral

```clarity
(redeem-synthetic-btc (burn-amount uint) (withdraw-collateral uint))
```

### Liquidation System

#### `liquidate-vault`

Automated liquidation of under-collateralized vaults

```clarity
(liquidate-vault (vault-owner principal) (max-debt-to-clear uint))
```

### Analytics & Monitoring

#### `get-vault-info`

Comprehensive vault status and metrics

```clarity
(get-vault-info (vault-owner principal))
```

#### `get-protocol-stats`

Global protocol statistics and health metrics

```clarity
(get-protocol-stats)
```

## 📈 Protocol Parameters

| Parameter | Value | Description |
|-----------|--------|-------------|
| **Minimum Collateral Ratio** | 120% | Minimum required collateralization |
| **Maximum Collateral Ratio** | 300% | Maximum allowed collateralization |
| **Liquidation Penalty** | 10% | Penalty applied during liquidation |
| **Stability Fee** | 0.5% annually | Fee for maintaining synthetic position |
| **Price Update Threshold** | 24 hours | Maximum oracle staleness tolerance |

## 🛡️ Security Features

### Risk Management

- **Over-collateralization Requirements**: Minimum 120% collateral ratio
- **Dynamic Risk Assessment**: Real-time collateralization monitoring
- **Liquidation Protection**: Multi-layered safety mechanisms

### Oracle Security

- **Staleness Detection**: Automatic price feed validation
- **Failsafe Mechanisms**: Graceful degradation on oracle failures
- **24-hour Update Cycle**: Ensures price accuracy and freshness

### Emergency Protocols

- **Circuit Breakers**: Protocol-wide emergency shutdown capability
- **Owner Controls**: Secure administrative functions
- **Parameter Bounds**: Hardcoded safety limits for critical parameters

## 🚀 Getting Started

### Prerequisites

- [Clarinet](https://github.com/hirosystems/clarinet) - Stacks smart contract development tool
- [Node.js](https://nodejs.org/) - For running tests and development tools

### Installation

1. **Clone the repository**

   ```bash
   git clone https://github.com/grace-umanah/peg-forge.git
   cd peg-forge
   ```

2. **Install dependencies**

   ```bash
   npm install
   ```

3. **Run contract checks**

   ```bash
   clarinet check
   ```

4. **Execute tests**

   ```bash
   npm test
   ```

### Usage Example

```clarity
;; Mint 1000 VBTC with 0.03 BTC collateral
(contract-call? .peg-forge mint-synthetic-btc u3000000 u1000000000)

;; Check vault status
(contract-call? .peg-forge get-vault-info 'ST1PQHQKV0RJXZFY1DGX8MNSNYVE3VGZJSRTPGZGM)

;; Redeem 500 VBTC and withdraw 0.01 BTC
(contract-call? .peg-forge redeem-synthetic-btc u500000000 u1000000)
```

## 📊 Protocol Metrics

### Real-time Analytics

- **Total Collateral Locked**: Global BTC collateral amount
- **Synthetic Supply**: Total VBTC tokens in circulation
- **Global Collateral Ratio**: System-wide collateralization level
- **Liquidation Events**: Historical liquidation transparency

### Vault Analytics

- **Individual Collateralization**: Per-vault health metrics
- **Debt Positions**: Outstanding synthetic token obligations
- **Liquidation Risk**: Real-time liquidation threshold monitoring

## 🧪 Testing

The protocol includes comprehensive test coverage:

```bash
# Run all tests
npm test

# Check contract syntax and types
clarinet check

# Run specific test file
npm run test:vault-operations
```

## 🤝 Contributing

We welcome contributions! Please see our [Contributing Guidelines](CONTRIBUTING.md) for details.

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.
