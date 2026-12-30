# Uber Project

A Java 17 / Spring Boot ride-booking project organized into seven Gradle components. They share data models and communicate through HTTP, Eureka service discovery, Kafka, Redis, and WebSockets.

## Services

| Service | Directory | Port | Responsibility |
| --- | --- | ---: | --- |
| Entity Service | `uberproject-entityservice` | — | Shared JPA models and database migrations; publishes a local Gradle artifact used by Auth, Booking, and Socket Server. It is a support module, not an HTTP service. |
| Auth Service | `UberProject-AuthService` | 7475 | Passenger signup, signin, and JWT cookie authentication. |
| Booking Service | `Uber-Booking-service` | 7779 | Creates and updates bookings; requests nearby drivers and ride notifications. |
| Location Service | `UberProject---Location-Service` | 7776 | Stores driver locations in Redis and searches for nearby drivers. |
| Review Service | `UberProject-ReviewService/UberProject-ReviewService` | 8081 | Creates, lists, updates, and deletes ride reviews. |
| Service Discovery | `UberProject-ServiceDiscovery-EurekaServer` | 8761 | Eureka registry used by the discovery-enabled services. |
| Socket Server | `SocketServer` | 8080 | Sends ride requests to connected clients over WebSockets and uses Kafka. |

## Requirements

- Java 17
- MySQL, with a database named `Uber_Db_Local`
- Redis on `localhost:6379` for Location Service
- Kafka on `localhost:9092` for Booking Service and Socket Server

The MySQL-backed services use the `Uber_Db_Local` database. Set the following variables in PowerShell before starting each MySQL-backed service:

```powershell
$env:DB_USERNAME = "<your-mysql-user>"
$env:DB_PASSWORD = "<your-local-password>"
```

Because each app runs in a separate terminal, set the variables in every terminal where you start a MySQL-backed service. Set `JWT_SECRET` in the Auth Service terminal:

```powershell
$env:JWT_SECRET = "<a-random-key-at-least-32-bytes-long>"
```

Entity Service and Review Service also use Flyway and read its credentials from `DB_USERNAME` and `DB_PASSWORD`. Auth Service also requires `JWT_SECRET`, a signing key of at least 32 bytes. Set these secrets locally; never add real values to this README, source control, or screenshots.

**Before pushing to GitHub:** review the checked-in service configuration files and remove/replace any hard-coded database, Flyway, or JWT secrets. If any were already pushed, rotate them.

Redis and Kafka currently use local defaults (`localhost:6379` and `localhost:9092`); some connection settings are defined directly in service configuration/code.

## Build and run

Build and publish the shared Entity Service artifact to your local Maven repository before building Auth Service, Booking Service, or Socket Server:

```powershell
cd .\uberproject-entityservice
.\gradlew.bat clean build publishToMavenLocal
```

Start MySQL, Redis, and Kafka. Then start each application in its own terminal. Start Service Discovery before the services that register with Eureka:

```powershell
cd .\UberProject-ServiceDiscovery-EurekaServer
.\gradlew.bat bootRun
```

```powershell
cd .\UberProject-AuthService
.\gradlew.bat bootRun
```

```powershell
cd .\UberProject---Location-Service
.\gradlew.bat bootRun
```

```powershell
cd .\Uber-Booking-service
.\gradlew.bat bootRun
```

```powershell
cd .\SocketServer
.\gradlew.bat bootRun
```

```powershell
cd .\UberProject-ReviewService\UberProject-ReviewService
.\gradlew.bat bootRun
```

Entity Service is built and published with the first command above; it does not need to be started as a web server. Each project includes a Gradle wrapper; on macOS/Linux, use `./gradlew` instead of `.\gradlew.bat`.

## HTTP and WebSocket endpoints

| Service | Method | Path | Description |
| --- | --- | --- | --- |
| Auth Service | `POST` | `/api/v1/auth/signup/passenger` | Register a passenger. |
| Auth Service | `POST` | `/api/v1/auth/signin/passenger` | Sign in; returns a JWT cookie on success. |
| Auth Service | `GET` | `/api/v1/auth/validate` | Checks the JWT cookie; requires a valid signin cookie. |
| Booking Service | `POST` | `/api/v1/booking` | Create a booking. |
| Booking Service | `POST` | `/api/v1/booking/{bookingId}` | Update a booking. |
| Location Service | `POST` | `/api/location/drivers` | Save a driver's location. |
| Location Service | `POST` | `/api/location/nearby/drivers` | Find nearby drivers. |
| Review Service | `POST` | `/api/v1/reviews` | Publish a review. |
| Review Service | `GET` | `/api/v1/reviews` | List reviews. |
| Review Service | `GET` | `/api/v1/reviews/{reviewId}` | Get a review. |
| Review Service | `PUT` | `/api/v1/reviews/{reviewId}` | Update a review. |
| Review Service | `DELETE` | `/api/v1/reviews/{reviewId}` | Delete a review. |
| Socket Server | `POST` | `/api/socket/newride` | Broadcast a ride request to connected clients. |
| Socket Server | WebSocket (SockJS) | `/ws` | WebSocket/STOMP connection endpoint. |

The Eureka dashboard is available at `http://localhost:8761` after starting Service Discovery.

## Example request bodies

Send JSON with `Content-Type: application/json` to the corresponding endpoint:

Passenger signup (`POST /api/v1/auth/signup/passenger`):

```json
{
  "email": "rider@example.com",
  "password": "<choose-a-local-password>",
  "phoneNumber": "5550100",
  "name": "Sample Rider"
}
```

Save a driver's location (`POST /api/location/drivers`):

```json
{
  "driverId": "42",
  "latitude": 37.77,
  "longitude": -122.42
}
```

Publish a review (`POST /api/v1/reviews`):

```json
{
  "content": "Sample review",
  "rating": 5,
  "bookingId": 123
}
```

## Ride request flow

1. Booking Service creates a booking and asks Location Service for nearby drivers.
2. Booking Service asks Socket Server to broadcast a ride request.
3. A WebSocket/STOMP client connects to `/ws` and subscribes to `/topic/rideRequest`.
4. A driver response is sent to `/app/rideResponse/{userId}` with a `bookingId` and `response`; Socket Server updates the booking through Booking Service.

The current Socket Server broadcasts to connected clients generally; it does not yet filter the broadcast to only the nearby drivers returned by Location Service.

## Tests

Run tests from an individual service directory:

```powershell
.\gradlew.bat test
```

The Review Service has a test-specific configuration that uses an in-memory H2 database.
