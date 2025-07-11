# SubWallet Services SDK Documentation

> A comprehensive TypeScript SDK for integrating with SubWallet services, providing seamless access to balance detection, price history, swap operations, XCM transfers, and Cardano functionality.

[![Version](https://img.shields.io/badge/version-0.1.3--beta.5-blue.svg)](./deployment/versioning.md)
[![License](https://img.shields.io/badge/license-MIT-green.svg)](#)
[![TypeScript](https://img.shields.io/badge/TypeScript-5.x-blue.svg)](#)

## 🚀 Quick Start

```typescript
import subwalletApiSdk from '@subwallet-monorepos/subwallet-services-sdk';

// Get price history for a token
const priceHistory = await subwalletApiSdk.priceHistoryApi.getPriceHistory('DOT', '1W');

// Detect token balances
const balances = await subwalletApiSdk.balanceDetectionApi.getBalances({
  addresses: ['your-wallet-address'],
  chains: ['polkadot']
});
```

## 📚 Documentation Index

### 🎯 Getting Started
- [📖 Overview](./overview.md) - Detailed project overview and capabilities
- [⚡ Installation](./usage/installation.md) - Quick setup and installation guide
- [💡 Examples](./usage/examples.md) - Basic usage examples and common patterns

### 🏗️ Architecture
- [🏛️ Architecture Overview](./architecture/README.md) - High-level system design
- [🧩 Component Architecture](./architecture/components.md) - Service components and relationships
- [🔄 Data Flow](./architecture/data-flow.md) - Request/response flow and integration points
- [🎨 Design Patterns](./architecture/design-patterns.md) - Singleton pattern and API design

### 👨‍💻 Development
- [🛠️ Development Setup](./development/setup.md) - Environment setup and prerequisites
- [🔨 Build Instructions](./development/build.md) - Build process and compilation
- [🧪 Testing Guide](./development/testing.md) - Testing strategies and procedures
- [📋 Development Workflow](./development/workflow.md) - Contributing and development process

### 📖 Usage Guide
- [⚙️ Configuration](./usage/configuration.md) - SDK configuration and customization
- [📚 API Reference](./usage/api-reference.md) - Complete API documentation with examples
- [💻 Code Examples](./usage/examples.md) - Integration examples and best practices

### 🚀 Deployment
- [📦 Version Management](./deployment/versioning.md) - Semantic versioning and release strategy
- [🚢 Release Procedures](./deployment/release.md) - Release process and publishing
- [🌍 Environment Setup](./deployment/environments.md) - Environment configuration

### 🔧 Troubleshooting
- [❗ Common Issues](./troubleshooting.md) - Troubleshooting guide and FAQ

## 🌟 Key Features

### 📊 Price History API
- Real-time and historical price data
- Multiple timeframe support (1D, 1W, 1M, 3M, YTD, 1Y, ALL)
- Chart-ready data format

### 💰 Balance Detection API
- Multi-chain balance detection
- Real-time balance updates
- Support for various token standards

### 🔄 Swap API
- Cross-chain swap operations
- Route optimization
- Slippage protection

### 🌉 XCM API
- Cross-consensus message passing
- Parachain interoperability
- Asset transfers between chains

### 🃏 Cardano API
- Cardano-specific operations
- Native token support
- Staking operations

## 🛠️ Technical Specifications

- **Language**: TypeScript 5.x
- **Runtime**: Node.js 18+, Browser (ES2020+)
- **Module System**: ES Modules
- **Package Manager**: npm/yarn/pnpm
- **Build System**: Nx monorepo

## 🏃‍♂️ Quick Installation

```bash
# Using npm
npm install @subwallet-monorepos/subwallet-services-sdk

# Using yarn
yarn add @subwallet-monorepos/subwallet-services-sdk

# Using pnpm
pnpm add @subwallet-monorepos/subwallet-services-sdk
```

## 🎯 Basic Usage

```typescript
import { SubWalletServiceSDK } from '@subwallet-monorepos/subwallet-services-sdk';

// Get singleton instance
const sdk = SubWalletServiceSDK.getInstance();

// Configure for your platform
sdk.updateConfig({
  platform: 'webapp', // 'extension' | 'mobile' | 'webapp'
  baseUrl: 'https://your-custom-endpoint.com' // optional
});

// Use specific services
const prices = await sdk.priceHistoryApi.getPriceHistory('DOT', '1W');
const swapQuote = await sdk.swapApi.getQuote(/* swap params */);
```

## 🤝 Contributing

We welcome contributions! Please see our [Development Workflow](./development/workflow.md) for guidelines on:

- Setting up the development environment
- Code standards and linting
- Testing requirements
- Pull request process

## 📄 License

This project is licensed under the MIT License - see the LICENSE file for details.

## 🆘 Support

- 📖 [Documentation](./overview.md)
- 🐛 [Issue Tracker](https://github.com/subwallet/issues)
- 💬 [Community Discord](https://discord.gg/subwallet)
- 📧 [Contact Support](mailto:support@subwallet.app)

---

🔗 **Navigation**
- [Next: Overview →](./overview.md)