## 📚 Development Guide Sections

- [🔧 Environment Setup](./setup.md) - Complete development environment setup
- [🏗️ Build Process](./build.md) - Build system configuration and optimization
- [🧪 Testing](./testing.md) - Comprehensive testing strategies and frameworks
- [🔄 Development Workflow](./workflow.md) - Git workflow, code review, and collaboration

## Development Overview Development Overview

> Complete guide for setting up, building, testing, and contributing to the SubWallet Services SDK development environment.

📖 **Navigation**
- [← Design Patterns](../architecture/design-patterns.md)
- [Environment Setup →](./setup.md)
- [Back to Main](../README.md)

---

## Table of Contents
- [Development Environment](#development-environment)
- [Prerequisites](#prerequisites)
- [Quick Start](#quick-start)
- [Project Structure](#project-structure)
- [Development Tools](#development-tools)
- [Code Standards](#code-standards)
- [Development Workflow](#development-workflow)

## Development Environment

The SubWallet Services SDK is developed within an Nx monorepo environment, providing powerful tooling for development, testing, and building.

### Technology Stack
- **Language**: TypeScript 5.x
- **Build System**: Nx Workspace
- **Package Manager**: npm/yarn/pnpm
- **Testing**: Jest
- **Linting**: ESLint
- **Type Checking**: TypeScript Compiler

### Monorepo Structure
```
subwallet-monorepos/
├── libs/
│   └── subwallet-services-sdk/      # This SDK
│       ├── src/                     # Source code
│       ├── docs/                    # Documentation
│       ├── package.json             # Package configuration
│       ├── project.json             # Nx project configuration
│       ├── tsconfig.json            # TypeScript configuration
│       └── jest.config.ts           # Jest test configuration
├── apps/                            # Applications using the SDK
├── nx.json                          # Nx workspace configuration
├── package.json                     # Root package.json
└── tsconfig.base.json              # Base TypeScript configuration
```

## Prerequisites

### System Requirements
- **Node.js**: 18.0.0 or higher
- **npm**: 8.0.0 or higher (or yarn 3.x, pnpm 7.x)
- **Git**: 2.30.0 or higher

### Development Tools
- **IDE**: VS Code (recommended) or WebStorm
- **Extensions** (VS Code):
  - TypeScript and JavaScript Language Features
  - ESLint
  - Prettier
  - Nx Console

### Global Dependencies
```bash
# Install Nx CLI globally (optional but recommended)
npm install -g @nx/cli

# Verify installation
nx --version
```

## Quick Start

### 1. Clone the Repository
```bash
git clone https://github.com/SubWallet/subwallet-monorepos.git
cd subwallet-monorepos
```

### 2. Install Dependencies
```bash
# Install all dependencies
npm install

# Or using yarn
yarn install

# Or using pnpm
pnpm install
```

### 3. Build the SDK
```bash
# Build the subwallet-services-sdk library
nx build subwallet-services-sdk

# Or using the npm script
npm run build:sdk
```

### 4. Run Tests
```bash
# Run tests for the SDK
nx test subwallet-services-sdk

# Run tests in watch mode
nx test subwallet-services-sdk --watch

# Run tests with coverage
nx test subwallet-services-sdk --coverage
```

### 5. Development Mode
```bash
# Watch mode for development
nx build subwallet-services-sdk --watch

# Type checking in watch mode
nx type-check subwallet-services-sdk --watch
```

## Project Structure

### Source Code Organization
```
src/
├── index.ts                    # Main entry point
├── constants.ts               # SDK constants and defaults
├── lib/
│   ├── subwallet-services-sdk.ts    # Main SDK class
│   └── subwallet-services-sdk.spec.ts # SDK tests
├── core/
│   ├── index.ts               # BaseApi and core types
│   └── error.ts               # Error handling
└── services/
    ├── index.ts               # Service exports
    ├── balance-detection.ts   # Balance detection service
    ├── balance-detection.spec.ts
    ├── price-history.ts       # Price history service
    ├── price-history.spec.ts
    ├── swap.ts                # Swap service
    ├── swap.spec.ts
    ├── xcm.ts                 # XCM service
    ├── xcm.spec.ts
    ├── cardano.ts             # Cardano service
    └── cardano.spec.ts
```

### Configuration Files
```
project.json                   # Nx project configuration
package.json                   # Package metadata and dependencies
tsconfig.json                  # TypeScript configuration
tsconfig.lib.json             # Library-specific TypeScript config
tsconfig.spec.json            # Test-specific TypeScript config
jest.config.ts                # Jest testing configuration
eslint.config.cjs             # ESLint configuration
vite.config.ts                # Vite build configuration
```

## Development Tools

### Nx Commands
```bash
# Show project information
nx show project subwallet-services-sdk

# View project graph
nx graph

# Run specific target
nx [target] subwallet-services-sdk

# Available targets:
# - build: Build the library
# - test: Run tests
# - lint: Run ESLint
# - type-check: Type checking only
```

### Build System
The SDK uses Vite as the build system through Nx:

```typescript
// vite.config.ts
import { defineConfig } from 'vite';
import { nxViteTsPaths } from '@nx/vite/plugins/nx-tsconfig-paths.plugin';

export default defineConfig({
  root: __dirname,
  cacheDir: '../../node_modules/.vite/libs/subwallet-services-sdk',
  plugins: [nxViteTsPaths()],
  build: {
    outDir: '../../dist/libs/subwallet-services-sdk',
    reportCompressedSize: true,
    commonjsOptions: {
      transformMixedEsModules: true,
    },
    lib: {
      entry: 'src/index.ts',
      name: 'subwallet-services-sdk',
      fileName: 'index',
      formats: ['es', 'cjs'],
    },
    rollupOptions: {
      external: [],
    },
  },
});
```

### Testing Configuration
```typescript
// jest.config.ts
export default {
  displayName: 'subwallet-services-sdk',
  preset: '../../jest.preset.cjs',
  testEnvironment: 'node',
  transform: {
    '^.+\\.[tj]s$': ['ts-jest', { tsconfig: '<rootDir>/tsconfig.spec.json' }],
  },
  moduleFileExtensions: ['ts', 'js', 'html'],
  coverageDirectory: '../../coverage/libs/subwallet-services-sdk',
  collectCoverageFrom: [
    'src/**/*.ts',
    '!src/**/*.spec.ts',
    '!src/**/index.ts',
  ],
  coverageThresholds: {
    global: {
      branches: 80,
      functions: 80,
      lines: 80,
      statements: 80,
    },
  },
};
```

## Code Standards

### TypeScript Configuration
```json
{
  "extends": "../../tsconfig.base.json",
  "files": [],
  "include": [],
  "references": [
    {
      "path": "./tsconfig.lib.json"
    },
    {
      "path": "./tsconfig.spec.json"
    }
  ],
  "compilerOptions": {
    "strict": true,
    "noImplicitAny": true,
    "strictNullChecks": true,
    "strictFunctionTypes": true,
    "noImplicitReturns": true,
    "noImplicitThis": true,
    "noUncheckedIndexedAccess": true
  }
}
```

### ESLint Configuration
```javascript
// eslint.config.cjs
const baseConfig = require('../../eslint.config.cjs');

module.exports = [
  ...baseConfig,
  {
    files: ['**/*.ts', '**/*.tsx', '**/*.js', '**/*.jsx'],
    rules: {
      '@typescript-eslint/no-explicit-any': 'warn',
      '@typescript-eslint/no-unused-vars': 'error',
      '@typescript-eslint/prefer-const': 'error',
      'prefer-const': 'error',
      'no-var': 'error',
    },
  },
  {
    files: ['**/*.spec.ts', '**/*.test.ts'],
    rules: {
      '@typescript-eslint/no-explicit-any': 'off',
    },
  },
];
```

### Code Style Guidelines
1. **Naming Conventions**:
   - Classes: PascalCase (`SubWalletServiceSDK`)
   - Functions/Variables: camelCase (`getPriceHistory`)
   - Constants: UPPER_SNAKE_CASE (`DEFAULT_BASE_URL`)
   - Interfaces: PascalCase with descriptive names (`ApiConfig`)

2. **File Organization**:
   - One main export per file
   - Related types and interfaces in the same file
   - Separate test files with `.spec.ts` extension

3. **Documentation**:
   - JSDoc comments for public APIs
   - README files for complex modules
   - Type definitions as documentation

## Development Workflow

### Feature Development
1. **Create Feature Branch**:
   ```bash
   git checkout -b feature/new-service-api
   ```

2. **Implement Changes**:
   - Add new service class in `src/services/`
   - Update exports in `src/services/index.ts`
   - Add service to main SDK class
   - Write comprehensive tests

3. **Run Quality Checks**:
   ```bash
   # Type checking
   nx type-check subwallet-services-sdk
   
   # Linting
   nx lint subwallet-services-sdk
   
   # Testing
   nx test subwallet-services-sdk
   
   # Build verification
   nx build subwallet-services-sdk
   ```

4. **Documentation**:
   - Update API documentation
   - Add usage examples
   - Update changelog

### Code Review Process
1. **Self Review**:
   - Run all quality checks
   - Verify tests pass
   - Check documentation completeness

2. **Peer Review**:
   - Create pull request
   - Address review feedback
   - Ensure CI/CD passes

3. **Integration**:
   - Merge to main branch
   - Verify integration tests
   - Update version if needed

### Release Process
1. **Version Bump**:
   ```bash
   npm version patch|minor|major
   ```

2. **Build Release**:
   ```bash
   nx build subwallet-services-sdk --prod
   ```

3. **Publish**:
   ```bash
   npm publish
   ```

---

🔗 **Related Documentation**
- [Environment Setup](./setup.md)
- [Build Instructions](./build.md)
- [Testing Guide](./testing.md)
- [Development Workflow](./workflow.md)
