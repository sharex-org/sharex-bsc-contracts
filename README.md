# ShareX Protocol

A comprehensive blockchain-based ecosystem management protocol providing secure, upgradeable smart contracts for partner ecosystems, merchant onboarding, transaction processing, and NFT collections built on BNB Smart Chain (BSC) and compatible with other EVM networks.

## Technology Stack

- **Blockchain**: BNB Smart Chain + EVM-compatible chains (opBNB, Ethereum)
- **Smart Contracts**: Solidity ^0.8.24 with OpenZeppelin libraries
- **Development**: Foundry framework with LibZip compression
- **Architecture**: Upgradeable proxy pattern with role-based access control
- **Testing**: Comprehensive unit and integration tests with gas optimization

## Supported Networks

- **BNB Smart Chain Mainnet** (Chain ID: 56)
- **BNB Smart Chain Testnet** (Chain ID: 97)
- **opBNB Mainnet** (Chain ID: 204)
- **Ethereum Mainnet** (Chain ID: 1) *(compatible)*
- **Local Development** (Anvil, Chain ID: 31337)

## Contract Addresses

### BSC Mainnet (Chain ID: 56)

| Contract                               | Address                                      | Explorer                                                                          |
| -------------------------------------- | -------------------------------------------- | --------------------------------------------------------------------------------- |
| **ShareXKeysSeries (ERC1155)**         | `0x28e3889A3bc57D4421a5041E85Df8b516Ab683F8` | [BSCScan](https://bscscan.com/address/0x28e3889A3bc57D4421a5041E85Df8b516Ab683F8) |
| **ShareXKeysStaking (Implementation)** | `0x75a487bE463431F96765f2007e45b9C9bA3BED38` | [BSCScan](https://bscscan.com/address/0x75a487bE463431F96765f2007e45b9C9bA3BED38) |
| **ShareXKeysStakingProxy**             | `0xC7e54532ea427b7Bcf682dc0BEF24CD1338b3026` | [BSCScan](https://bscscan.com/address/0xC7e54532ea427b7Bcf682dc0BEF24CD1338b3026) |
| **ProxyAdmin**                         | `0x84D27c82B5191E8CdDE5772d42657A39e55333C3` | [BSCScan](https://bscscan.com/address/0x84D27c82B5191E8CdDE5772d42657A39e55333C3) |

### BSC Testnet (Chain ID: 97)

| Contract                       | Address                                      | Explorer                                                                                  |
| ------------------------------ | -------------------------------------------- | ----------------------------------------------------------------------------------------- |
| **Deshare (Implementation)**   | `0x09D3E9d08348b22AB5E03158Dc1927da4646EB79` | [BSCScan](https://testnet.bscscan.com/address/0x09D3E9d08348b22AB5E03158Dc1927da4646EB79) |
| **DeshareProxy**               | `0x23E89f8aC6e7751095fD5DbC71B89Bd1C60f23C7` | [BSCScan](https://testnet.bscscan.com/address/0x23E89f8aC6e7751095fD5DbC71B89Bd1C60f23C7) |
| **PowerPass (ERC721)**         | `0x7562F0A417a1336c20674F9FCE2b7C36ec61c02F` | [BSCScan](https://testnet.bscscan.com/address/0x7562F0A417a1336c20674F9FCE2b7C36ec61c02F) |
| **ShareXWalletManagerProxy**   | `0x16d7E6Dd9535580652579075e92953f7CdF5A9e0` | [BSCScan](https://testnet.bscscan.com/address/0x16d7E6Dd9535580652579075e92953f7CdF5A9e0) |
| **ShareXKeysSeries (ERC1155)** | `0x5F8044C7Acf488C359EB1c8afDfc4e57c8E1733a` | [BSCScan](https://testnet.bscscan.com/address/0x5F8044C7Acf488C359EB1c8afDfc4e57c8E1733a) |
| **ShareXKeysStakingProxy**     | `0xfCb95edFBEB8e47492558c6E36db7B8F6766D220` | [BSCScan](https://testnet.bscscan.com/address/0xfCb95edFBEB8e47492558c6E36db7B8F6766D220) |

### opBNB Mainnet (Chain ID: 204)

| Contract                     | Address                                      | Explorer                                                                              |
| ---------------------------- | -------------------------------------------- | ------------------------------------------------------------------------------------- |
| **Deshare (Implementation)** | `0xD81B9c15dE92D9A5e373d3E0817B648987079c37` | [opBNBScan](https://opbnbscan.com/address/0xD81B9c15dE92D9A5e373d3E0817B648987079c37) |
| **DeshareProxy**             | `0x28e3889A3bc57D4421a5041E85Df8b516Ab683F8` | [opBNBScan](https://opbnbscan.com/address/0x28e3889A3bc57D4421a5041E85Df8b516Ab683F8) |
| **ProxyAdmin**               | `0xdfd3c8bf6dad595293ecdce4c0e1b485f072119a` | [opBNBScan](https://opbnbscan.com/address/0xdfd3c8bf6dad595293ecdce4c0e1b485f072119a) |

## Features

- **Low-cost operations on BNB Smart Chain** with gas-optimized smart contracts
- **Multi-chain NFT support** including ERC721 PowerPass and ERC1155 Keys Series
- **Upgradeable proxy architecture** for secure contract evolution and feature updates
- **Comprehensive ecosystem management** with partner, merchant, and device tracking
- **Advanced staking system** with reward distribution and time-locked mechanisms
- **Data compression** using LibZip for 30%+ storage cost reduction on-chain
- **Role-based access control** with multi-tier permissions and security features
- **Batch transaction processing** for high-throughput operations and cost efficiency

## 🏗️ Architecture Overview

```
src/
├── Deshare.sol                     # Core ecosystem management contract
├── PowerPass.sol                   # ERC721 NFT for access tokens (2000 supply)
├── ShareXWallet.sol                # Individual user wallet contract
├── ShareXWalletManager.sol         # Wallet management system (upgradeable)
├── ShareXKeysSeries.sol            # ERC1155 NFT collection (ESSENTIA, MAGNA, NOVA)
├── ShareXKeysStaking.sol           # Staking system for Keys with rewards
├── interfaces/                     # Contract interfaces
│   ├── IDeshare.sol                # Ecosystem management interface
│   ├── IShareXWallet.sol           # Wallet interface
│   ├── IShareXWalletManager.sol    # Wallet manager interface
│   ├── IShareXKeysSeries.sol       # Keys series interface
│   └── IShareXKeysStaking.sol      # Staking system interface
└── libraries/                      # Shared utilities and data structures
    ├── DataTypes.sol               # Protocol data structures
    ├── Errors.sol                  # Custom error definitions
    ├── Events.sol                  # Event definitions for tracking
    └── Constants.sol               # System constants and configurations
```

### System Components

#### Core Protocol
- **Deshare Protocol**: Partner ecosystem management, merchant onboarding, device tracking, transaction processing
- **ShareX Wallet System**: Multi-token wallet management with batch operations and PowerPass integration
- **Proxy Architecture**: TransparentUpgradeableProxy pattern with role separation for secure upgrades

#### NFT Collections
- **PowerPass (ERC721)**: Limited supply access tokens with metadata support and role-based minting
- **ShareX Keys Series (ERC1155)**: Multi-tier NFT collection with whitelist functionality and batch operations
- **Staking System**: Time-locked staking with reward distribution and compound interest mechanisms

#### Infrastructure
- **Access Control**: Role-based permissions (DEFAULT_ADMIN_ROLE, OPERATOR_ROLE, MINTER_ROLE)
- **Data Compression**: LibZip integration for efficient on-chain data storage
- **Event System**: Comprehensive event emission for off-chain analytics and monitoring

## 🚀 Quick Start

### Prerequisites

```bash
# Install Foundry
curl -L https://foundry.paradigm.xyz | bash
foundryup

# Clone and setup
git clone <repository-url>
cd sharex-evm-contracts
forge install
```

### Development Commands

```bash
# Build and test
make build                    # Compile contracts
make foundry-test            # Run tests with optimization
make lint                    # Format code

# Run specific tests
forge test --match-contract ShareXKeysSeries -v
forge test --match-contract ShareXKeysStaking -v
forge test --match-test testMintPowerPass -vvv

# Generate documentation
forge doc                    # Generate docs
forge doc --serve            # Serve locally
```

### Local Deployment

```bash
# Start local node
anvil

# Deploy locally
DEPLOYMENT_CONTEXT=local forge script script/Deploy.s.sol:Deploy --ffi -vvv

# Deploy specific contracts
DEPLOYMENT_CONTEXT=local forge script script/DeployShareXKeysSeries.s.sol:DeployShareXKeysSeries --broadcast --ffi -vvv
```

## 📚 Documentation

**📖 [Auto-Generated Contract Documentation](https://sharex-org.github.io/sharex-evm-contracts/)** - Complete API documentation with NatSpec comments, function signatures, and integration examples.

**🔧 [Development Guide](CLAUDE.md)** - Comprehensive development commands, testing strategies, and deployment procedures.

## 🧪 Testing

Comprehensive test suite covering all protocol functionality:

```bash
# Run all tests
make foundry-test

# Specific contract tests
forge test --match-contract Deshare -vvv
forge test --match-contract PowerPass -v
forge test --match-contract ShareXKeysSeries -v
forge test --match-contract ShareXKeysStaking -v

# Gas reporting and coverage
forge test --gas-report
forge coverage
```

### Test Coverage

- **Unit Tests**: Individual contract function validation with edge cases
- **Integration Tests**: Multi-component workflow testing across all systems
- **Security Tests**: Access control validation and attack prevention
- **Gas Optimization**: Performance validation and cost analysis
- **Upgrade Tests**: Proxy upgrade scenarios and storage layout protection

## 🔒 Security Features

- **Role-Based Access Control**: Multi-tier permission system with admin and operator roles
- **Upgradeable Proxy Pattern**: Secure upgrade mechanism with role separation
- **Reentrancy Protection**: Comprehensive attack prevention mechanisms
- **Input Validation**: Robust parameter checking and data sanitization
- **Data Integrity**: Immutable transaction records and audit trails
- **Batch Processing Security**: Transaction validation and consistency checks

## 📊 Performance Features

- **Gas Optimization**: Efficient data structures and strategic storage patterns
- **Batch Operations**: Reduced transaction costs through bulk processing
- **Data Compression**: 30%+ storage cost reduction using LibZip compression
- **Event-Driven Architecture**: Comprehensive analytics through optimized events
- **High-Throughput Processing**: Efficient batch transaction handling

## 🛠️ Deployment

### Environment Setup

Create environment files:

```bash
# .env for BSC Testnet
PRIVATE_KEY=your_private_key
CHAIN_ID=97
RPC_URL=https://data-seed-prebsc-1-s1.binance.org:8545
ETHERSCAN_API_KEY=your_bscscan_api_key
DEPLOYMENT_CONTEXT=bsc-testnet

# .env.prod.bsc for BSC Mainnet
PRIVATE_KEY=your_private_key
CHAIN_ID=56
RPC_URL=https://bsc-dataseed.bnbchain.org
ETHERSCAN_API_KEY=your_bscscan_api_key
DEPLOYMENT_CONTEXT=bsc-mainnet
```

### Deploy to Networks

```bash
# BSC Testnet
source .env && DEPLOYMENT_CONTEXT="bsc-testnet" forge script script/DeployShareXKeysSeries.s.sol:DeployShareXKeysSeries \
  --rpc-url $RPC_URL --private-key $PRIVATE_KEY --broadcast --verify --etherscan-api-key $ETHERSCAN_API_KEY --ffi -vvv

# BSC Mainnet
source .env.prod.bsc && DEPLOYMENT_CONTEXT="bsc-mainnet" forge script script/DeployShareXKeysSeries.s.sol:DeployShareXKeysSeries \
  --rpc-url $RPC_URL --private-key $PRIVATE_KEY --broadcast --verify --etherscan-api-key $ETHERSCAN_API_KEY --ffi -vvv
```

## 🤝 Contributing

We welcome contributions! Please follow our development guidelines:

1. Fork the repository and create a feature branch
2. Write comprehensive tests for new functionality
3. Ensure all tests pass (`make foundry-test`)
4. Follow Solidity coding standards and security best practices
5. Update documentation and examples as needed
6. Submit a pull request with detailed description

### Coding Standards

- Follow Solidity 0.8.24 best practices
- Use NatSpec documentation for all public functions
- Implement proper access control and input validation
- Write comprehensive unit and integration tests
- Maintain gas efficiency and optimization

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

---

**⚠️ Disclaimer**: This software is provided as-is for ecosystem management purposes. While designed with security best practices, users should conduct thorough testing and audits before production deployment. Use at your own risk and ensure compliance with applicable regulations.