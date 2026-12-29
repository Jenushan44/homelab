# Docker Deployment

## Overview

Immich runs using Docker Compose on immich-server-01. Each service runs in a separate container, allowing the application, database, machine learning service and cache to be managed together. 

## Deployment Directory 

The Docker Compose configuration is stored in: 

```bash
~/immich-app/
```

The directory contains: 

- `docker-compose.yml` - Container/Service configuration
- `.env` - Environment variables
- `postgres/` - Persistent PostgreSQL data