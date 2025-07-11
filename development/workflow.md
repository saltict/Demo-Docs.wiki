# Development Workflow

This document outlines the development workflow, Git practices, code review process, and collaboration guidelines for the SubWallet Services SDK.

## Quick Navigation

- [📋 Overview](#overview)
- [🔄 Git Workflow](#git-workflow)
- [👨‍💻 Development Process](#development-process)
- [🔍 Code Review](#code-review)
- [🚀 Release Process](#release-process)
- [🛠️ Tools & Automation](#tools--automation)

## Overview

The SubWallet Services SDK follows a structured development workflow designed to ensure code quality, maintainability, and collaborative efficiency. Our workflow integrates modern development practices with automated quality checks and clear contribution guidelines.

## Git Workflow

### Branching Strategy

We use a **Git Flow** inspired branching model with the following branch types:

```mermaid
%%{init: {'theme':'dark'}}%%
gitgraph
    commit id: "Initial"
    
    branch develop
    checkout develop
    commit id: "Setup"
    
    branch feature/price-service
    checkout feature/price-service
    commit id: "Add price API"
    commit id: "Add tests"
    
    checkout develop
    merge feature/price-service
    commit id: "Merge feature"
    
    branch release/v0.1.4
    checkout release/v0.1.4
    commit id: "Prepare release"
    commit id: "Update version"
    
    checkout main
    merge release/v0.1.4
    commit id: "Release v0.1.4"
    
    checkout develop
    merge main
    
    branch hotfix/security-fix
    checkout hotfix/security-fix
    commit id: "Security patch"
    
    checkout main
    merge hotfix/security-fix
    commit id: "Hotfix v0.1.5"
```

### Branch Types

| Branch Type | Purpose | Naming Convention | Lifetime |
|-------------|---------|-------------------|----------|
| **main** | Production-ready code | `main` | Permanent |
| **develop** | Integration branch | `develop` | Permanent |
| **feature** | New features | `feature/description` | Temporary |
| **release** | Release preparation | `release/vX.Y.Z` | Temporary |
| **hotfix** | Critical fixes | `hotfix/description` | Temporary |
| **bugfix** | Bug fixes | `bugfix/description` | Temporary |

### Branch Naming Conventions

```bash
# Feature branches
feature/add-cardano-service
feature/improve-error-handling
feature/xcm-bridge-integration

# Bug fix branches
bugfix/price-calculation-error
bugfix/memory-leak-in-client

# Release branches
release/v0.1.4-beta.1
release/v1.0.0-rc.1

# Hotfix branches
hotfix/security-vulnerability
hotfix/critical-balance-bug
```

### Commit Message Format

We follow the [Conventional Commits](https://www.conventionalcommits.org/) specification:

```
<type>[optional scope]: <description>

[optional body]

[optional footer(s)]
```

#### Commit Types

| Type | Description | Example |
|------|-------------|---------|
| **feat** | New feature | `feat(price): add historical price API` |
| **fix** | Bug fix | `fix(balance): resolve calculation precision` |
| **docs** | Documentation | `docs: update API reference` |
| **style** | Code formatting | `style: fix ESLint warnings` |
| **refactor** | Code restructuring | `refactor(core): simplify HTTP client` |
| **test** | Testing | `test(xcm): add integration tests` |
| **chore** | Maintenance | `chore: update dependencies` |
| **perf** | Performance | `perf(cache): optimize memory usage` |
| **ci** | CI/CD changes | `ci: add automated testing` |

#### Examples

```bash
# Feature addition
git commit -m "feat(swap): implement DEX aggregation service

- Add support for multiple DEX protocols
- Implement price comparison logic
- Add slippage protection

Closes #123"

# Bug fix
git commit -m "fix(balance): handle edge case in multi-chain detection

- Fix null pointer exception for empty responses
- Add validation for chain-specific addresses
- Improve error messaging

Fixes #456"

# Breaking change
git commit -m "feat(api): redesign service configuration interface

BREAKING CHANGE: Service configuration now requires explicit chain specification.
Migration guide available in docs/migration.md

Co-authored-by: Developer Name <dev@email.com>"
```

## Development Process

### 1. Issue Creation & Planning

#### Issue Templates

**Feature Request Template:**
```markdown
## Feature Description
Brief description of the feature

## Use Case
Why is this feature needed?

## Acceptance Criteria
- [ ] Criterion 1
- [ ] Criterion 2
- [ ] Criterion 3

## Technical Requirements
- API endpoints needed
- Dependencies
- Performance requirements

## Definition of Done
- [ ] Code implemented
- [ ] Tests written
- [ ] Documentation updated
- [ ] Code reviewed
```

**Bug Report Template:**
```markdown
## Bug Description
Clear description of the issue

## Steps to Reproduce
1. Step 1
2. Step 2
3. Step 3

## Expected Behavior
What should happen

## Actual Behavior
What actually happens

## Environment
- SDK Version: x.y.z
- Node.js Version: x.y.z
- OS: [Windows/macOS/Linux]

## Additional Context
Screenshots, logs, etc.
```

### 2. Development Setup

```bash
# Clone repository
git clone https://github.com/Koniverse/SubWallet-Extension.git
cd SubWallet-Extension

# Install dependencies
yarn install

# Set up development environment
cp .env.example .env
vim .env  # Configure environment variables

# Start development mode
yarn dev:sdk
```

### 3. Feature Development

#### Step-by-Step Process

```bash
# 1. Create feature branch from develop
git checkout develop
git pull origin develop
git checkout -b feature/new-awesome-feature

# 2. Implement feature with TDD approach
# Write tests first
vim libs/subwallet-services-sdk/src/services/__tests__/new-service.test.ts

# Run tests (should fail initially)
nx test subwallet-services-sdk

# Implement feature
vim libs/subwallet-services-sdk/src/services/new-service.ts

# Run tests again (should pass)
nx test subwallet-services-sdk

# 3. Ensure code quality
nx lint subwallet-services-sdk
nx build subwallet-services-sdk

# 4. Update documentation
vim libs/subwallet-services-sdk/docs/usage/api-reference.md

# 5. Commit changes
git add .
git commit -m "feat(services): add new awesome service

- Implement core functionality
- Add comprehensive tests
- Update API documentation

Closes #123"

# 6. Push and create PR
git push origin feature/new-awesome-feature
```

### 4. Testing During Development

```typescript
// File: libs/subwallet-services-sdk/src/services/__tests__/development.test.ts
describe('Development Testing', () => {
  describe('during feature development', () => {
    it('should test incrementally as feature grows', () => {
      // Start with minimal test
      expect(true).toBe(true);
    });

    it('should validate edge cases early', () => {
      // Add edge case tests as feature develops
      expect(() => service.validateInput(null)).toThrow();
    });

    it('should test integration points', () => {
      // Test how new feature integrates with existing code
      const result = service.integrate(existingService);
      expect(result).toBeDefined();
    });
  });
});
```

## Code Review

### Pull Request Process

#### PR Template

```markdown
## Description
Brief description of changes

## Type of Change
- [ ] Bug fix (non-breaking change that fixes an issue)
- [ ] New feature (non-breaking change that adds functionality)
- [ ] Breaking change (fix or feature that would cause existing functionality to not work as expected)
- [ ] Documentation update

## Testing
- [ ] Unit tests pass
- [ ] Integration tests pass
- [ ] Manual testing completed

## Checklist
- [ ] Code follows style guidelines
- [ ] Self-review completed
- [ ] Documentation updated
- [ ] No breaking changes (or documented)

## Related Issues
Closes #123
Fixes #456

## Screenshots/Recordings
[If applicable]
```

#### Review Checklist

**For Authors:**
- [ ] Code is self-documenting with clear variable names
- [ ] Functions are small and focused
- [ ] Error handling is comprehensive
- [ ] Tests cover happy path and edge cases
- [ ] Documentation is updated
- [ ] No console.log statements left in code
- [ ] Dependencies are justified and minimal

**For Reviewers:**
- [ ] Code solves the stated problem
- [ ] Implementation follows established patterns
- [ ] Performance implications considered
- [ ] Security vulnerabilities checked
- [ ] Test coverage is adequate
- [ ] API design is intuitive
- [ ] Breaking changes are documented

### Review Guidelines

#### Code Quality Standards

```typescript
// ✅ Good: Clear, self-documenting code
export async function calculatePortfolioValue(
  balances: TokenBalance[],
  prices: PriceData[]
): Promise<PortfolioValue> {
  const totalValue = balances.reduce((sum, balance) => {
    const price = prices.find(p => p.symbol === balance.symbol);
    if (!price) {
      throw new PriceNotFoundError(`Price not found for ${balance.symbol}`);
    }
    return sum + (balance.amount * price.usdPrice);
  }, 0);

  return {
    totalValue,
    currency: 'USD',
    timestamp: new Date()
  };
}

// ❌ Poor: Unclear names, no error handling
export async function calc(b: any[], p: any[]): Promise<any> {
  let t = 0;
  for (let i = 0; i < b.length; i++) {
    let pr = p.find(x => x.s === b[i].s);
    t += b[i].a * pr.u;
  }
  return { t };
}
```

#### Performance Review Points

```typescript
// ✅ Efficient: Use appropriate data structures
const priceMap = new Map(prices.map(p => [p.symbol, p.usdPrice]));
const totalValue = balances.reduce((sum, balance) => {
  const price = priceMap.get(balance.symbol);
  return price ? sum + (balance.amount * price) : sum;
}, 0);

// ❌ Inefficient: Nested loops
let totalValue = 0;
for (const balance of balances) {
  for (const price of prices) {
    if (price.symbol === balance.symbol) {
      totalValue += balance.amount * price.usdPrice;
      break;
    }
  }
}
```

### Automated Checks

```yaml
# File: .github/workflows/pr-checks.yml
name: PR Checks

on:
  pull_request:
    branches: [develop, main]

jobs:
  quality-checks:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      
      - name: Setup Node.js
        uses: actions/setup-node@v3
        with:
          node-version: '18'
          cache: 'yarn'
      
      - name: Install dependencies
        run: yarn install --frozen-lockfile
      
      - name: Lint check
        run: nx lint subwallet-services-sdk
      
      - name: Type check
        run: nx build subwallet-services-sdk --dry-run
      
      - name: Run tests
        run: nx test subwallet-services-sdk --coverage
      
      - name: Build check
        run: nx build subwallet-services-sdk
      
      - name: Check bundle size
        run: yarn bundlesize
```

## Release Process

### Version Management

```bash
# 1. Create release branch
git checkout develop
git pull origin develop
git checkout -b release/v0.1.4-beta.1

# 2. Update version across all packages
node scripts/bump-version.js 0.1.4-beta.1

# 3. Update changelog
vim CHANGELOG.md

# 4. Commit version changes
git add .
git commit -m "chore(release): bump version to 0.1.4-beta.1

- Update package versions
- Generate changelog
- Prepare for release"

# 5. Push release branch
git push origin release/v0.1.4-beta.1

# 6. Create release PR to main
# 7. After approval, merge to main and tag
git checkout main
git merge release/v0.1.4-beta.1
git tag v0.1.4-beta.1
git push origin main --tags

# 8. Merge back to develop
git checkout develop
git merge main
git push origin develop
```

### Release Notes Generation

```typescript
// File: scripts/generate-release-notes.ts
export async function generateReleaseNotes(
  fromTag: string,
  toTag: string
): Promise<string> {
  const commits = await getCommitsBetweenTags(fromTag, toTag);
  
  const categorized = {
    features: commits.filter(c => c.type === 'feat'),
    fixes: commits.filter(c => c.type === 'fix'),
    breaking: commits.filter(c => c.breaking),
    other: commits.filter(c => !['feat', 'fix'].includes(c.type))
  };

  return `
## What's New in ${toTag}

### 🎉 New Features
${categorized.features.map(c => `- ${c.description}`).join('\n')}

### 🐛 Bug Fixes
${categorized.fixes.map(c => `- ${c.description}`).join('\n')}

### ⚠️ Breaking Changes
${categorized.breaking.map(c => `- ${c.description}`).join('\n')}

### 📝 Full Changelog
${commits.map(c => `- ${c.hash.slice(0, 7)} ${c.description}`).join('\n')}
  `.trim();
}
```

## Tools & Automation

### Development Tools

#### VS Code Configuration

**File:** `.vscode/settings.json`

```json
{
  "typescript.preferences.importModuleSpecifier": "relative",
  "editor.codeActionsOnSave": {
    "source.fixAll.eslint": true,
    "source.organizeImports": true
  },
  "editor.formatOnSave": true,
  "editor.defaultFormatter": "esbenp.prettier-vscode",
  "jest.jestCommandLine": "nx test",
  "files.exclude": {
    "**/node_modules": true,
    "**/dist": true,
    "**/.nx": true
  }
}
```

**File:** `.vscode/extensions.json`

```json
{
  "recommendations": [
    "nrwl.angular-console",
    "esbenp.prettier-vscode",
    "dbaeumer.vscode-eslint",
    "bradlc.vscode-tailwindcss",
    "ms-vscode.vscode-typescript-next"
  ]
}
```

#### Git Hooks

**File:** `.husky/pre-commit`

```bash
#!/usr/bin/env sh
. "$(dirname -- "$0")/_/husky.sh"

# Run linting and tests before commit
nx run-many --target=lint --affected
nx run-many --target=test --affected --skip-nx-cache
```

**File:** `.husky/commit-msg`

```bash
#!/usr/bin/env sh
. "$(dirname -- "$0")/_/husky.sh"

# Validate commit message format
npx commitlint --edit $1
```

### Automation Scripts

#### Development Helper Scripts

```typescript
// File: scripts/dev-helpers.ts
export class DevHelpers {
  static async createFeatureBranch(featureName: string): Promise<void> {
    const branchName = `feature/${featureName.toLowerCase().replace(/\s+/g, '-')}`;
    
    await execCommand('git checkout develop');
    await execCommand('git pull origin develop');
    await execCommand(`git checkout -b ${branchName}`);
    
    console.log(`✅ Created feature branch: ${branchName}`);
  }

  static async runFullCheck(): Promise<void> {
    console.log('🔍 Running full quality check...');
    
    await execCommand('nx run-many --target=lint --all');
    await execCommand('nx run-many --target=test --all');
    await execCommand('nx run-many --target=build --all');
    
    console.log('✅ All checks passed!');
  }

  static async cleanWorkspace(): Promise<void> {
    console.log('🧹 Cleaning workspace...');
    
    await execCommand('rm -rf node_modules/.cache');
    await execCommand('rm -rf dist');
    await execCommand('nx reset');
    
    console.log('✅ Workspace cleaned!');
  }
}

async function execCommand(command: string): Promise<void> {
  const { exec } = await import('child_process');
  return new Promise((resolve, reject) => {
    exec(command, (error, stdout, stderr) => {
      if (error) {
        reject(error);
      } else {
        console.log(stdout);
        resolve();
      }
    });
  });
}
```

### Workflow Optimization

#### Package Scripts

```json
{
  "scripts": {
    "dev": "nx serve subwallet-services-sdk",
    "dev:sdk": "nx build subwallet-services-sdk --watch",
    "test": "nx test subwallet-services-sdk",
    "test:watch": "nx test subwallet-services-sdk --watch",
    "test:coverage": "nx test subwallet-services-sdk --coverage",
    "lint": "nx lint subwallet-services-sdk",
    "lint:fix": "nx lint subwallet-services-sdk --fix",
    "build": "nx build subwallet-services-sdk",
    "build:prod": "NODE_ENV=production nx build subwallet-services-sdk",
    "check": "npm run lint && npm run test && npm run build",
    "clean": "rm -rf dist node_modules/.cache",
    "feature": "node scripts/create-feature.js",
    "release": "node scripts/prepare-release.js"
  }
}
```

## Best Practices Summary

### Development Guidelines

1. **Write Tests First**: Follow TDD approach for new features
2. **Small Commits**: Make atomic commits with clear messages
3. **Code Reviews**: All code must be reviewed before merging
4. **Documentation**: Update docs alongside code changes
5. **Performance**: Consider performance implications of changes
6. **Security**: Follow security best practices
7. **Backward Compatibility**: Avoid breaking changes when possible

### Quality Standards

- **Code Coverage**: Minimum 80% line coverage
- **Lint Compliance**: Zero ESLint errors/warnings
- **Type Safety**: Strict TypeScript configuration
- **Performance**: No significant performance regressions
- **Documentation**: All public APIs documented
- **Testing**: Unit, integration, and E2E tests

---

**Next Steps:**
- Review [Build Process](./build.md)
- Set up [Testing Environment](./testing.md)
- Configure [Deployment Pipeline](../deployment/README.md)

---
**Navigation:** [← Testing](./testing.md) | [Development Overview](./README.md) | [Deployment →](../deployment/README.md)
