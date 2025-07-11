# Usage Overview

> Complete guide to using the SubWallet Services SDK across different platforms and scenarios.

📖 **Navigation**
- [← Back to Main](../README.md)
- [Installation Guide →](./installation.md)
- [Configuration →](./configuration.md)

---

## Table of Contents
- [Getting Started](#getting-started)
- [Core Concepts](#core-concepts)
- [Service Overview](#service-overview)
- [Platform Integration](#platform-integration)
- [Best Practices](#best-practices)
- [Common Patterns](#common-patterns)

## Getting Started

The SubWallet Services SDK provides a unified interface for interacting with blockchain services across the Polkadot ecosystem and beyond. Whether you're building a wallet, DeFi application, or portfolio tracker, the SDK simplifies complex blockchain interactions into intuitive API calls.

### Installation
```bash
npm install @subwallet-monorepos/subwallet-services-sdk
```

### Basic Usage
```typescript
import subwalletApiSdk from '@subwallet-monorepos/subwallet-services-sdk';

// Configure for your platform
subwalletApiSdk.updateConfig({
  platform: 'webapp' // 'extension' | 'mobile' | 'webapp'
});

// Use any service
const prices = await subwalletApiSdk.priceHistoryApi.getPriceHistory('DOT', '1W');
```

## Core Concepts

### Singleton Pattern
The SDK uses a singleton pattern to ensure consistent configuration and optimal resource usage:

```typescript
// Always returns the same instance
const sdk1 = SubWalletServiceSDK.getInstance();
const sdk2 = SubWalletServiceSDK.getInstance();
console.log(sdk1 === sdk2); // true
```

### Service-Oriented Architecture
Each blockchain service is encapsulated in its own API class:

- **PriceHistoryApi**: Historical and real-time price data
- **BalanceDetectionApi**: Token balance detection across chains
- **SwapApi**: Token swapping and DEX operations
- **XcmApi**: Cross-chain transfers in Polkadot ecosystem
- **CardanoApi**: Cardano-specific operations

### Configuration Management
Dynamic configuration updates affect all services:

```typescript
// Initial configuration
subwalletApiSdk.updateConfig({ platform: 'extension' });

// Later update
subwalletApiSdk.updateConfig({ 
  baseUrl: 'https://staging-api.subwallet.app' 
});
```

## Service Overview

### Price History Service
Track token prices across multiple timeframes for portfolio management and analytics.

```typescript
// Get price data for different periods
const daily = await subwalletApiSdk.priceHistoryApi.getPriceHistory('DOT', '1D');
const weekly = await subwalletApiSdk.priceHistoryApi.getPriceHistory('DOT', '1W');
const monthly = await subwalletApiSdk.priceHistoryApi.getPriceHistory('DOT', '1M');

// Calculate price changes
const latestPrice = daily.history[daily.history.length - 1].value;
const previousPrice = daily.history[0].value;
const change = ((latestPrice - previousPrice) / previousPrice) * 100;
```

### Balance Detection Service
Automatically detect tokens held in wallet addresses.

```typescript
// Detect tokens in an EVM address
const address = '0x742d35Cc6565C0532F3E4db7c5F804E5D5eDeF94';
const tokenSlugs = await subwalletApiSdk.balanceDetectionApi.getEvmTokenBalanceSlug(address);

console.log(`Found ${tokenSlugs.length} tokens in wallet`);
```

### XCM Service
Enable cross-chain transfers within the Polkadot ecosystem.

```typescript
// Build a cross-chain transfer
const xcmTransfer = await subwalletApiSdk.xcmApi.fetchXcmData({
  address: '5GrwvaEF5zXb26Fz9rcQpDWS57CtERHpNehXCPcNoHGKutQY',
  from: 'polkadot',
  to: 'acala',
  recipient: '5FHneW46xGXgs5mUiveU4sbTyGBzmstUspZC92UhjJM694ty',
  value: '10000000000000' // 10 DOT
});
```

### Cardano Service
Build transactions for the Cardano blockchain.

```typescript
// Build a Cardano transaction
const cardanoTx = await subwalletApiSdk.cardanoApi.fetchUnsignedPayload({
  sender: 'addr1...',
  receiver: 'addr1...',
  unit: 'lovelace',
  quantity: '2000000' // 2 ADA
});
```

## Platform Integration

### Browser Extensions
Optimized for browser extension environments with appropriate security headers.

```typescript
// Extension configuration
subwalletApiSdk.updateConfig({
  platform: 'extension'
});

// Use in background script
chrome.runtime.onMessage.addListener(async (request, sender, sendResponse) => {
  const prices = await subwalletApiSdk.priceHistoryApi.getPriceHistory(
    request.token, 
    request.timeframe
  );
  sendResponse({ data: prices });
});
```

### Mobile Applications
Enhanced for mobile environments with longer timeouts and offline considerations.

```typescript
// Mobile configuration
subwalletApiSdk.updateConfig({
  platform: 'mobile'
});

// React Native usage
useEffect(() => {
  const fetchData = async () => {
    try {
      const data = await subwalletApiSdk.priceHistoryApi.getPriceHistory('DOT', '1D');
      setPrice(data.history[data.history.length - 1].value);
    } catch (error) {
      console.error('Price fetch failed:', error);
    }
  };
  
  fetchData();
}, []);
```

### Web Applications
Standard web application configuration with CORS and performance optimizations.

```typescript
// Web app configuration
subwalletApiSdk.updateConfig({
  platform: 'webapp'
});

// Next.js API route
export default async function handler(req, res) {
  try {
    const { token, timeframe } = req.query;
    const data = await subwalletApiSdk.priceHistoryApi.getPriceHistory(token, timeframe);
    res.status(200).json(data);
  } catch (error) {
    res.status(500).json({ error: error.message });
  }
}
```

## Best Practices

### Error Handling
Always implement comprehensive error handling for network requests.

```typescript
async function safePriceFetch(token: string, timeframe: string) {
  try {
    return await subwalletApiSdk.priceHistoryApi.getPriceHistory(token, timeframe);
  } catch (error) {
    console.error(`Failed to fetch price for ${token}:`, error);
    
    // Return fallback data or handle gracefully
    return { history: [] };
  }
}
```

### Configuration Validation
Validate configuration before applying updates.

```typescript
function validateAndUpdateConfig(config: Partial<SDKOption>) {
  // Validate platform
  const validPlatforms = ['extension', 'mobile', 'webapp'];
  if (config.platform && !validPlatforms.includes(config.platform)) {
    throw new Error(`Invalid platform: ${config.platform}`);
  }
  
  // Validate URL if provided
  if (config.baseUrl) {
    try {
      new URL(config.baseUrl);
    } catch {
      throw new Error(`Invalid URL: ${config.baseUrl}`);
    }
  }
  
  subwalletApiSdk.updateConfig(config);
}
```

### Caching Strategy
Implement caching for frequently requested data.

```typescript
const cache = new Map();
const CACHE_TTL = 60000; // 1 minute

async function getCachedPrice(token: string, timeframe: string) {
  const key = `${token}-${timeframe}`;
  const cached = cache.get(key);
  
  if (cached && Date.now() - cached.timestamp < CACHE_TTL) {
    return cached.data;
  }
  
  const data = await subwalletApiSdk.priceHistoryApi.getPriceHistory(token, timeframe);
  cache.set(key, { data, timestamp: Date.now() });
  
  return data;
}
```

### Rate Limiting
Implement rate limiting for high-frequency requests.

```typescript
class RateLimiter {
  private requests: number[] = [];
  
  async limit(fn: () => Promise<any>, maxRequests = 10, window = 60000) {
    const now = Date.now();
    this.requests = this.requests.filter(time => now - time < window);
    
    if (this.requests.length >= maxRequests) {
      const waitTime = this.requests[0] + window - now;
      await new Promise(resolve => setTimeout(resolve, waitTime));
    }
    
    this.requests.push(now);
    return fn();
  }
}

const rateLimiter = new RateLimiter();

// Usage
const data = await rateLimiter.limit(() =>
  subwalletApiSdk.priceHistoryApi.getPriceHistory('DOT', '1D')
);
```

## Common Patterns

### Batch Operations
Process multiple requests efficiently.

```typescript
async function batchPriceRequests(tokens: string[], timeframe: string) {
  const promises = tokens.map(token =>
    subwalletApiSdk.priceHistoryApi.getPriceHistory(token, timeframe)
      .catch(error => ({ error: error.message, token }))
  );
  
  const results = await Promise.allSettled(promises);
  
  return results.map((result, index) => ({
    token: tokens[index],
    success: result.status === 'fulfilled',
    data: result.status === 'fulfilled' ? result.value : null,
    error: result.status === 'rejected' ? result.reason : null
  }));
}
```

### Retry Logic
Implement exponential backoff for failed requests.

```typescript
async function retryWithBackoff<T>(
  fn: () => Promise<T>,
  maxRetries = 3,
  baseDelay = 1000
): Promise<T> {
  for (let attempt = 1; attempt <= maxRetries; attempt++) {
    try {
      return await fn();
    } catch (error) {
      if (attempt === maxRetries) throw error;
      
      const delay = baseDelay * Math.pow(2, attempt - 1);
      await new Promise(resolve => setTimeout(resolve, delay));
    }
  }
  throw new Error('Unexpected error in retry logic');
}

// Usage
const data = await retryWithBackoff(() =>
  subwalletApiSdk.priceHistoryApi.getPriceHistory('DOT', '1W')
);
```

### Environment-Based Configuration
Configure based on environment detection.

```typescript
function configureForEnvironment() {
  const isProduction = process.env.NODE_ENV === 'production';
  const isExtension = typeof chrome !== 'undefined' && chrome.runtime;
  const isMobile = /Mobi|Android/i.test(navigator.userAgent);
  
  let platform: 'extension' | 'mobile' | 'webapp' = 'webapp';
  if (isExtension) platform = 'extension';
  else if (isMobile) platform = 'mobile';
  
  subwalletApiSdk.updateConfig({
    platform,
    baseUrl: isProduction 
      ? 'https://sw-services.subwallet.app'
      : 'https://dev-api.subwallet.app'
  });
}
```

### Health Monitoring
Monitor SDK health and connectivity.

```typescript
async function healthCheck() {
  try {
    // Test basic connectivity
    const testResponse = await subwalletApiSdk.priceHistoryApi.getPriceHistory('DOT', '1D');
    
    return {
      status: 'healthy',
      version: subwalletApiSdk.version,
      connectivity: true,
      dataPoints: testResponse.history.length,
      timestamp: new Date().toISOString()
    };
  } catch (error) {
    return {
      status: 'unhealthy',
      version: subwalletApiSdk.version,
      connectivity: false,
      error: error.message,
      timestamp: new Date().toISOString()
    };
  }
}

// Periodic health checks
setInterval(async () => {
  const health = await healthCheck();
  console.log('SDK Health:', health);
}, 300000); // Every 5 minutes
```

---

🔗 **Related Documentation**
- [Installation Guide](./installation.md)
- [Configuration Guide](./configuration.md)
- [Usage Examples](./examples.md)
- [API Reference](./api-reference.md)
