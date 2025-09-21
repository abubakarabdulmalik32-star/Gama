# Architecture Overview

This diagram provides a high-level overview of the system architecture using Mermaid syntax.

```mermaid
graph TD
    Client[Client]
    WebApp[Web Application]
    API[REST API]
    Auth[Authentication Service]
    DB[(Database)]
    Cache[Cache Layer]
    External[External Service]

    Client -->|HTTP| WebApp
    WebApp -->|API Calls| API
    API --> Auth
    API --> DB
    API --> Cache
    API --> External
    Cache <--> DB
    Auth --> DB
```

**Legend:**
- **Client:** End-user interface (browser/mobile app)
- **Web Application:** Frontend application
- **REST API:** Backend server
- **Authentication Service:** Handles user authentication
- **Database:** Persistent data storage
- **Cache Layer:** Improves performance with temporary data storage
- **External Service:** Integration with third-party providers
