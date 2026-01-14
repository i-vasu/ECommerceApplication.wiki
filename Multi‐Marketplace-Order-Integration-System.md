
## 🎯 Overview
A comprehensive multi-marketplace integration platform that centralizes order processing from multiple e-commerce channels and forwards them to ERPNext ERP system.
## 🏗️ Architecture
### Supported Marketplaces
- **Amazon** - MWS/SP-API Integration
- **Flipkart** - Seller API Integration
- **Nykaa** - API Integration
- **Myntra** - Seller Portal API
- **Ajio** - Merchant API
- **ONDC** - Open Network Integration
- **Custom Website** - Direct Integration
### Consolidated Microservices Architecture (3 Services)
**Design Philosophy**: Right-sized for low traffic (10 req/min) with 4.5GB memory constraint, while maintaining modularity for future scaling.
```
┌───────────────────────────────────────────────────────────┐
│          API Gateway + Service Registry (Eureka)          │
│              Port 8080 (Gateway) | 8761 (Eureka)          │
│                        450MB Memory                        │
└────────────────────────┬──────────────────────────────────┘
                         │
            ┌────────────┴────────────┐
            │                         │
┌───────────▼────────────┐  ┌─────────▼─────────────┐
│  Marketplace           │  │  Core Business        │
│  Integration Service   │  │  Service              │
│  Port 8081             │  │  Port 8082            │
│  900MB Memory          │  │  750MB Memory         │
│                        │  │                       │
│  • All marketplace     │  │  • Order Processing   │
│    adapters (Amazon,   │  │  • ERPNext Integration│
│    Flipkart, etc.)     │  │  • Inventory Mgmt     │
│  • Webhook receivers   │  │  • Pricing Mgmt       │
│  • Order normalization │  │  • Background Sync    │
└────────────────────────┘  └───────────────────────┘
            │                         │
            └────────────┬────────────┘
                         │
         ┌───────────────▼──────────────────┐
         │   Shared Infrastructure          │
         │   (Running in Separate Service)  │
         │                                   │
         │   • PostgreSQL                    │
         │   • Redis                         │
         │   • RabbitMQ (optional)           │
         │   • Apache Skywalking             │
         └───────────────────────────────────┘
```
**Total Application Memory**: 2.1GB (API Gateway 450MB + Marketplace 900MB + Core 750MB)
## 💾 Memory Optimization & Extensibility
Designed to run within **4.5GB Docker RAM** limit while remaining **extensible for future flows**:
- **Modular Architecture**: Plugin-based marketplace adapters allow adding new marketplaces without core changes
- **Backward Compatibility**: New flows are added alongside existing ones, never replacing them
- **Feature Flags**: Every integration can be toggled independently
- JVM optimization with `-Xms` and `-Xmx` flags
- Connection pool tuning
- Lazy loading and caching strategies
- Memory limits per service
## 🚀 Technology Stack
- **Backend**: Java 21, Spring Boot 3.x, Spring Cloud
- **Service Discovery**: Netflix Eureka
- **API Gateway**: Spring Cloud Gateway
- **Database**: PostgreSQL
- **Message Queue**: RabbitMQ (for async order processing)
- **Caching**: Redis
- **Observability**: Apache Skywalking (APM, distributed tracing, metrics, logs)
- **ERP**: ERPNext
## 📁 Project Structure
```
hidden-omega/
├── common/                          # Shared libraries & DTOs
│   └── src/main/java/com/marketplace/common/
│       └── dto/                     # OrderDTO, CustomerDTO, etc.
│
├── api-gateway/                     # API Gateway + Embedded Eureka
│   ├── src/main/java/com/marketplace/gateway/
│   └── src/main/resources/
│       └── application.yml
│
├── marketplace-integration-service/ # All marketplace integrations
│   ├── src/main/java/com/marketplace/integration/
│   │   ├── adapters/
│   │   │   ├── amazon/             # Amazon SP-API adapter
│   │   │   ├── flipkart/           # Flipkart adapter
│   │   │   ├── nykaa/              # Nykaa adapter
│   │   │   ├── myntra/             # Myntra adapter
│   │   │   ├── ajio/               # Ajio adapter
│   │   │   ├── ondc/               # ONDC adapter
│   │   │   └── website/            # Custom website adapter
│   │   ├── webhook/                # Webhook receivers
│   │   └── normalization/          # Order normalization
│   └── src/main/resources/
│       └── application.yml
│
├── core-business-service/           # Order processing + ERPNext + Sync
│   ├── src/main/java/com/marketplace/core/
│   │   ├── order/                  # Order processing logic
│   │   ├── erpnext/                # ERPNext integration
│   │   ├── inventory/              # Inventory management
│   │   ├── pricing/                # Pricing management
│   │   └── scheduler/              # Background sync jobs
│   └── src/main/resources/
│       └── application.yml
│
├── config/                          # Shared configuration
│   └── shared-infrastructure-config.yml
│
├── docs/                            # Documentation
│   ├── ARCHITECTURE.md
│   ├── API.md
│   ├── MARKETPLACE_INTEGRATION.md
│   └── TROUBLESHOOTING.md
│
├── docker-compose.yml               # Application services only
├── .env.example                     # Environment variables template
├── pom.xml                          # Parent POM
├── README.md                        # This file
├── IMPLEMENTATION_PLAN.md           # Detailed implementation plan
└── EXTENSIBILITY.md                 # Future-proofing guide
Note: Infrastructure (PostgreSQL, Redis, RabbitMQ, Skywalking) 
      runs separately and is shared across multiple services
```
## 🛡️ Safety Features
- **Feature Flags**: Toggle marketplace integrations individually
- **Circuit Breakers**: Prevent cascade failures
- **Retry Mechanisms**: Handle temporary marketplace API failures
- **Rate Limiting**: Respect marketplace API limits
- **Fallback Strategies**: Queue orders if ERPNext is unavailable
- **Comprehensive Logging**: Trace orders across entire flow
## 🎯 Key Features
### Order Flow
1. **Webhook/Poll** → Receive orders from marketplaces
2. **Normalize** → Convert to standard order format
3. **Validate** → Basic validation and deduplication
4. **Enrich** → Add additional data (inventory, pricing)
5. **Transform** → Convert to ERPNext format
6. **Forward** → Send to ERPNext
7. **Confirm** → Update marketplace with ERPNext order ID
### Inventory Synchronization
- Real-time sync from ERPNext to all marketplaces
- Configurable sync intervals
- Batch updates for efficiency
### Pricing Management
- Centralized pricing from ERPNext
- Marketplace-specific pricing rules
- Dynamic pricing support
## 📊 Memory Allocation
### Application Services (This Project Only)
| Service                       | Memory Limit | Allocation |
|-------------------------------|--------------|------------|
| API Gateway + Service Registry| 450MB        | 21%        |
| Marketplace Integration       | 900MB        | 43%        |
| Core Business Service         | 750MB        | 36%        |
| **APPLICATION TOTAL**         | **2.1GB**    | **100%**   |
### Shared Infrastructure (Already Running Elsewhere)
These services are **NOT included** in this project's memory footprint:
| Service            | Typical Memory | Status |
|--------------------|----------------|--------|
| PostgreSQL         | ~400MB         | ✅ Shared |
| Redis              | ~200MB         | ✅ Shared |
| RabbitMQ           | ~300MB         | ✅ Shared (optional) |
| Skywalking OAP     | ~250MB         | ✅ Shared |
| Skywalking UI      | ~150MB         | ✅ Shared |
**Total Project Memory: 2.1GB** (Only application services)  
**Infrastructure Memory: 0GB** (Uses existing shared infrastructure)  
**Total System Impact: 2.1GB** 🎉
## 🚦 Getting Started
### Prerequisites
- Docker Desktop with 4.5GB+ RAM allocated
- Java 21+
- Maven 3.9+
- Existing infrastructure: PostgreSQL, Redis, Apache Skywalking
### Configuration
Each marketplace requires API credentials in `application.yml`:
```yaml
marketplace:
  amazon:
    enabled: ${AMAZON_ENABLED:false}
    credentials:
      seller-id: ${AMAZON_SELLER_ID}
      mws-auth-token: ${AMAZON_MWS_TOKEN}
      
  flipkart:
    enabled: ${FLIPKART_ENABLED:false}
    credentials:
      app-id: ${FLIPKART_APP_ID}
      app-secret: ${FLIPKART_APP_SECRET}
```
## 📈 Monitoring & Observability
- **Apache Skywalking UI**: http://localhost:8080 (APM Dashboard, Traces, Metrics, Logs)
- **Skywalking OAP**: http://localhost:11800 (Backend)
- **Service Registry**: http://localhost:8761
## 🔐 Security
- API Gateway authentication
- Marketplace webhook signature validation
- ERPNext API key management
- Secrets management via environment variables
## 📝 Development Workflow
### Adding New Marketplace
1. Create adapter in `marketplace-integration-service/adapters/`
2. Implement `MarketplaceAdapter` interface
3. Add configuration in `application.yml`
4. Deploy with feature flag disabled
5. Test in isolation
6. Enable feature flag
## 📚 Documentation
- [Architecture Details](docs/ARCHITECTURE.md)
- [API Documentation](docs/API.md)
- [Marketplace Integration Guide](docs/MARKETPLACE_INTEGRATION.md)
- [Deployment Guide](docs/DEPLOYMENT.md)
- [Troubleshooting](docs/TROUBLESHOOTING.md)
## 🤝 Contributing
See [CONTRIBUTING.md](CONTRIBUTING.md) for development guidelines.
## 📄 License
Proprietary - All rights reserved
