## 🚦Rate limiting APIs using Token Bucket Algorithm

#### A production-ready proof of concept demonstrating how to implement rate limiting on private API endpoints using the Token Bucket Algorithm with [Bucket4j](https://github.com/bucket4j/bucket4j), Redis, and Spring Security.

#### This project showcases how user-based rate limiting can be enforced dynamically based on subscription plans while maintaining high performance using Redis caching.
## 🧩 Key Components

- **Redis Configuration**
    - `RedisConfiguration.java` – Redis client and cache setup

- **Rate Limiting Engine**
    - `RateLimitingService.java` – Core logic for creating and managing token buckets
    - `RateLimitFilter.java` – Enforces rate limits on each private API request

- **Security Annotations**
    - `@BypassRateLimit` – Skips rate limit checks for selected endpoints
    - `@PublicEndpoint` – Exposes endpoints without authentication

- **Database Migrations**
    - Flyway scripts for schema creation and plan data seeding

---

## 🔁 Application Flow

1. **Database Initialization**
    - On application startup, database tables are created using Flyway.
    - The `plans` table is pre-populated with default rate limit plans:

   | Plan Name    | Limit Per Hour |
   |--------------|----------------|
   | FREE         | 20             |
   | PROFESSIONAL | 40             |
   | ENTERPRISE   | 100            |

2. **User Registration**
    - Each user is associated with a selected plan during account creation.

3. **Authentication**
    - Users authenticate using JWT to access private endpoints.

4. **Rate Limit Enforcement**
    - Requests are intercepted by `RateLimitFilter`.
    - Rate limits are enforced using cached token buckets.

5. **Rate Limit Exhaustion**
    - When limits are exceeded, users receive:


## ✅ Testing

This project uses **Testcontainers** to reliably validate the core rate-limiting behavior in a real containerized environment (MySQL + Redis). This ensures that the application behaves exactly as it would in production-like conditions.

The following integration tests demonstrate the key functionality of the system:

- **RateLimitingServiceIT** – Verifies token bucket creation, refill logic, and rate exhaustion behavior.
- **JokeControllerIT** – Validates API request throttling using actual HTTP calls.

### Run Tests

To execute all unit tests:
```bash
mvn test
```
```bash
mvn integration-test
```

---
### Local Setup
The below given commands can be executed in the project's base directory to build an image and start required container(s). Docker compose will initiate a MySQL and Redis container as well, with the backend swagger-ui accessible at `http://localhost:8080/swagger-ui.html`
```bash
sudo docker-compose build
```
```bash
sudo docker-compose up -d
```

---




