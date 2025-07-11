# Architecture Overview

> The SubWallet Services SDK employs a modular, service-oriented architecture built on TypeScript, designed for scalability, maintainability, and cross-platform compatibility.

📖 **Navigation**
- [← Back to Overview](../README.md)
- [Component Architecture →](./components.md)
- [Data Flow →](./data-flow.md)

---

## Table of Contents
- [System Architecture](#system-architecture)
- [Core Design Principles](#core-design-principles)
- [Architectural Layers](#architectural-layers)
- [Service Architecture](#service-architecture)
- [Configuration Architecture](#configuration-architecture)
- [Error Handling Architecture](#error-handling-architecture)

## System Architecture

The SubWallet Services SDK follows a layered architecture pattern with clear separation of concerns:

```mermaid
%%{init: {'theme':'dark', 'themeVariables': { 
  'primaryColor': '#ff6b6b', 
  'primaryTextColor': '#fff', 
  'primaryBorderColor': '#ff6b6b', 
  'lineColor': '#ffa726', 
  'sectionBkColor': '#2d3748', 
  'altSectionBkColor': '#1a202c', 
  'gridColor': '#4a5568', 
  'secondaryColor': '#4a5568', 
  'tertiaryColor': '#2d3748'
}}}%%
graph TB
    subgraph "Application Layer"
        A[Client Applications]
        B[Extension/Mobile/Web]
    end
    
    subgraph "SDK Layer"
        C[SubWalletServiceSDK]
        D[Service APIs]
        E[Configuration Manager]
    end
    
    subgraph "Core Layer"
        F[BaseApi]
        G[HTTP Client]
        H[Error Handling]
        I[Type System]
    end
    
    subgraph "Network Layer"
        J[SubWallet Services]
        K[Blockchain Networks]
        L[External APIs]
    end
    
    A --> C
    B --> C
    C --> D
    C --> E
    D --> F
    F --> G
    F --> H
    F --> I
    G --> J
    J --> K
    J --> L
```

## Core Design Principles

### 1. Single Responsibility Principle
Each service API has a single, well-defined responsibility:
- **BalanceDetectionApi**: Token balance detection and monitoring
- **PriceHistoryApi**: Price data retrieval and formatting
- **SwapApi**: Token swap operations and route finding
- **XcmApi**: Cross-chain transfers and messaging
- **CardanoApi**: Cardano-specific blockchain operations

### 2. Dependency Injection
Services receive their configuration through dependency injection:

```typescript
// BaseApi receives configuration in constructor
export class BaseApi {
  constructor(protected config: ApiConfig) {
    // Configuration is injected and used throughout the service
  }
}

// Services extend BaseApi and inherit configuration
export class PriceHistoryApi extends BaseApi {
  // Inherits configuration management from BaseApi
}
```

### 3. Singleton Pattern
The main SDK class implements the singleton pattern for:
- Consistent state management
- Resource optimization
- Configuration centralization

```typescript
export class SubWalletServiceSDK {
  private static instance: SubWalletServiceSDK | null = null;
  
  static getInstance(): SubWalletServiceSDK {
    if (!SubWalletServiceSDK.instance) {
      SubWalletServiceSDK.instance = new SubWalletServiceSDK();
    }
    return SubWalletServiceSDK.instance;
  }
}
```

### 4. Interface Segregation
Clear interfaces separate concerns and improve testability:
- **ApiConfig**: Configuration interface
- **RequestOptions**: HTTP request configuration
- **SWApiResponse**: Standardized response format

## Architectural Layers

### Application Layer
- **Client Applications**: Consumer applications using the SDK
- **Platform Adapters**: Platform-specific implementations

### SDK Layer
- **Main SDK Class**: Central orchestrator and singleton instance
- **Service APIs**: Domain-specific API implementations
- **Configuration Management**: Centralized configuration system

### Core Layer
- **BaseApi**: Abstract base class for all services
- **HTTP Client**: Network communication layer
- **Error Handling**: Centralized error management
- **Type System**: TypeScript type definitions

### Network Layer
- **SubWallet Services**: Backend API endpoints
- **Blockchain Networks**: Direct blockchain connections
- **External APIs**: Third-party service integrations

## Service Architecture

### Service Composition
Each service follows a consistent architectural pattern:

```mermaid
%%{init: {'theme':'dark', 'themeVariables': { 
  'primaryColor': '#ff6b6b', 
  'primaryTextColor': '#fff', 
  'primaryBorderColor': '#ff6b6b', 
  'lineColor': '#ffa726', 
  'sectionBkColor': '#2d3748', 
  'altSectionBkColor': '#1a202c', 
  'gridColor': '#4a5568', 
  'secondaryColor': '#4a5568', 
  'tertiaryColor': '#2d3748'
}}}%%
graph LR
    subgraph "Service API"
        A[Public Methods]
        B[Type Definitions]
        C[Request Builders]
        D[Response Processors]
    end
    
    subgraph "BaseApi"
        E[HTTP Client]
        F[Error Handling]
        G[Configuration]
        H[Request/Response Pipeline]
    end
    
    A --> C
    C --> E
    E --> H
    H --> F
    F --> D
    D --> B
    G --> E
```

### Service Lifecycle
1. **Initialization**: Service instantiated with configuration
2. **Request Building**: Parameters validated and formatted
3. **HTTP Communication**: Request sent through BaseApi
4. **Response Processing**: Response validated and typed
5. **Error Handling**: Errors caught and transformed
6. **Result Return**: Typed result returned to client

## Configuration Architecture

### Configuration Hierarchy
```mermaid
%%{init: {'theme':'dark', 'themeVariables': { 
  'primaryColor': '#ff6b6b', 
  'primaryTextColor': '#fff', 
  'primaryBorderColor': '#ff6b6b', 
  'lineColor': '#ffa726', 
  'sectionBkColor': '#2d3748', 
  'altSectionBkColor': '#1a202c', 
  'gridColor': '#4a5568', 
  'secondaryColor': '#4a5568', 
  'tertiaryColor': '#2d3748'
}}}%%
graph TD
    A[Default Configuration] --> B[SDK Configuration]
    B --> C[Service Configuration]
    C --> D[Request Configuration]
    
    E[Constants] --> A
    F[Environment Variables] --> B
    G[Runtime Updates] --> B
    H[Method Parameters] --> D
```

### Configuration Layers
1. **Default Constants**: Base configuration values
2. **SDK Configuration**: Instance-level settings
3. **Service Configuration**: Service-specific overrides
4. **Request Configuration**: Request-level parameters

### Dynamic Configuration Updates
```typescript
// Configuration can be updated at runtime
sdk.updateConfig({
  platform: 'mobile',
  baseUrl: 'https://staging-api.subwallet.app'
});
```

## Error Handling Architecture

### Error Hierarchy
```mermaid
%%{init: {'theme':'dark', 'themeVariables': { 
  'primaryColor': '#ff6b6b', 
  'primaryTextColor': '#fff', 
  'primaryBorderColor': '#ff6b6b', 
  'lineColor': '#ffa726', 
  'sectionBkColor': '#2d3748', 
  'altSectionBkColor': '#1a202c', 
  'gridColor': '#4a5568', 
  'secondaryColor': '#4a5568', 
  'tertiaryColor': '#2d3748'
}}}%%
graph TD
    A[Error] --> B[SdkError]
    B --> C[NetworkError]
    B --> D[ValidationError]
    B --> E[APIError]
    
    F[SwapError] --> B
    G[XcmError] --> B
    H[CardanoError] --> B
```

### Error Flow
1. **Detection**: Error detected at network or API level
2. **Classification**: Error classified by type and origin
3. **Transformation**: Raw error converted to SDK error type
4. **Enrichment**: Additional context and recovery information added
5. **Propagation**: Error propagated to client with full context

### Error Recovery
- **Automatic Retry**: Network errors with exponential backoff
- **Fallback Strategies**: Alternative endpoints and methods
- **Graceful Degradation**: Partial functionality during service issues

---

🔗 **Related Documentation**
- [Component Architecture](./components.md)
- [Data Flow](./data-flow.md)
- [Design Patterns](./design-patterns.md)
- [API Reference](../usage/api-reference.md)
