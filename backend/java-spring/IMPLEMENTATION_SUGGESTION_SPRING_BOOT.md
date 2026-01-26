# SyncBeat Implementation Suggestion for Spring Boot

This document outlines a phased implementation plan for the SyncBeat application using Spring Boot. The implementation is divided into two main phases: **Non-Persistent** (in-memory) and **Persistent** (with database). Each phase includes sequential steps and suggestions for parallel tasks to allow multiple developers to work simultaneously.

## Phase 1: Non-Persistent Implementation (In-Memory)

In this phase, all data (sessions, playlists, users) is stored in memory. This allows for rapid prototyping and testing of core features without database complexity. Persistence can be toggled via `PERSISTENCE_ENABLED=false`.

### Suggested Steps

1. **Project Setup and Basic Structure**
   - Initialize a Spring Boot project with dependencies: Spring Web, Spring WebSocket, Spring Security, SpringDoc OpenAPI (for automatic Swagger generation), Lombok, and Jackson for JSON handling.
   - Set up basic project structure: controllers, services, models, config.
   - Configure environment variables and .env file support (e.g., using `spring.config.import=file:.env`).
   - Create a multi-stage Dockerfile for containerization.

2. **Core Models and DTOs**
   - Define models: `User` (with roles: Anonymous Guest, Logged-in Guest, etc.), `Session` (watch party), `Song` (YouTube link), `Playlist`.
   - Create DTOs for API requests/responses (e.g., `AddSongRequest`, `UserJoinResponse`).

3. **Authentication and User Management**
   - Implement basic auth with Spring Security: email/password registration, confirmation (mock for now), login.
   - Handle guest users with temporary identities (random nicknames/PFPs).
   - Add role-based permissions (Host vs. Guest).

4. **Session Management**
   - Create in-memory storage for sessions (e.g., using `ConcurrentHashMap`).
   - Implement session creation, joining via QR code (generate QR with session ID).
   - Handle host handover logic (automatic assignment on disconnect).

5. **WebSocket Integration**
   - Set up Spring WebSocket for real-time communication using STOMP protocol as specified in the AsyncAPI spec (`backend/api-spec/asyncapi.yaml`).
   - Implement events: `SONG_ADDED`, `QUEUE_REORDERED`, `USER_JOINED/LEFT`, `PLAYBACK_STATE` with the exact message payloads and channels defined in the AsyncAPI specification.
   - Ensure race condition handling for adding songs (use synchronized blocks or message queues).

6. **API Endpoints**
   - REST endpoints for joining sessions, adding songs, reordering playlist (host-only).
   - Scrape YouTube page HTML for video titles (free alternative to API).
   - Add endpoints for user actions (change nickname/PFP).

7. **Basic UI Integration (Mock)**
   - Create simple REST endpoints that can be consumed by frontend (React/Vue/Angular).
   - Simulate TV display notifications and mobile remote interface.

8. **Testing and Validation**
   - Write unit tests for services and controllers.
   - Set up basic E2E tests using the provided suite in `backend/e2e-tests`.

### Parallel Tasks for Developers

- **Developer 1: Backend Core (Models, Services, APIs)** - Focus on steps 1-4: Set up project, models, auth, session management.
- **Developer 2: Real-Time Features (WebSockets)** - Work on step 5: Implement WebSocket events and race condition handling.
- **Developer 3: API and Integration** - Handle steps 6-7: Build endpoints, YouTube integration, and mock UI.
- **Developer 4: Testing and DevOps** - Parallel to others: Set up tests, Dockerfile, and ensure HTTPS configuration.

## Phase 2: Persistent Implementation (With Database)

Once the non-persistent version is stable, add database persistence. Enable via `PERSISTENCE_ENABLED=true`. Use JPA/Hibernate for ORM.

### Suggested Steps

1. **Database Setup**
   - Add Spring Data JPA and a database (e.g., PostgreSQL or H2 for dev).
   - Create entities mirroring in-memory models: `UserEntity`, `SessionEntity`, `SongEntity`.
   - Set up database migrations (Flyway or Liquibase).

2. **Persistence Layer**
   - Implement repositories for CRUD operations.
   - Add the "Flush" feature: Migrate in-memory data to DB when host logs in.
   - Handle session expiration and cleanup.

3. **Enhanced Auth and Security**
   - Integrate proper email confirmation (use services like SendGrid).
   - Strengthen password policies and add JWT for session persistence.

4. **Multi-Instance Support**
   - Implement distributed session management (e.g., using Redis for shared state).
   - Ensure WebSocket scaling with STOMP brokers.

5. **Performance and Security**
   - Add caching (e.g., Redis) for frequent queries.
   - Implement rate limiting and HTTPS enforcement.
   - Handle race conditions with database locks or optimistic locking.

6. **Full E2E and Load Testing**
   - Run comprehensive E2E tests.
   - Test multi-instance scenarios and load balancing.

### Parallel Tasks for Developers

- **Developer 1: Data Layer** - Focus on steps 1-2: DB setup, entities, repositories, flush feature.
- **Developer 2: Auth Enhancements** - Work on step 3: Email confirmation, JWT, security.
- **Developer 3: Scalability** - Handle steps 4-5: Multi-instance, caching, performance.
- **Developer 4: Testing and Deployment** - Parallel: Full E2E tests, container optimization, CI/CD setup.

## General Recommendations

- Use Spring Boot 3.x with Java 17+.
- Follow TDD: Write tests before implementation.
- Document REST APIs with OpenAPI/Swagger (automatically generated via SpringDoc OpenAPI and accessible at `/swagger-ui.html`).
- Document WebSocket events with AsyncAPI as defined in `backend/api-spec/asyncapi.yaml` (use tools like AsyncAPI Studio for visualization).
- Ensure all implementations pass the E2E test suite.
- For frontend integration, coordinate with frontend teams (React/Vue/Angular) for seamless API consumption.

## User Stories

### Phase 1: Non-Persistent Implementation (In-Memory)

#### Project Setup and Basic Structure
- **Story 1:** As a developer, I want a Spring Boot project initialized with essential dependencies (Spring Web, WebSocket, Security, OpenAPI, Lombok, Jackson) so that I can start building the backend efficiently.  
  **Acceptance Criteria:**  
  - Spring Boot project created with specified dependencies.  
  - Basic project structure (controllers, services, models, config) established.  
  - Environment variables and .env file support configured.  
  - Multi-stage Dockerfile created for containerization.  
  **Related Requirements:** [REQUIREMENTS.md#5-backend-infrastructure](../../REQUIREMENTS.md#5-backend-infrastructure)

#### Core Models and DTOs
- **Story 2:** As a developer, I want core models (User, Session, Song, Playlist) and DTOs defined so that data structures are properly modeled for the application.  
  **Acceptance Criteria:**  
  - User model with roles (Anonymous Guest, Logged-in Guest, Guest Host, Logged-in Host).  
  - Session model for watch parties.  
  - Song model for YouTube links.  
  - Playlist model for queue management.  
  - DTOs created for API requests/responses (e.g., AddSongRequest, UserJoinResponse).  
  **Related Requirements:** [REQUIREMENTS.md#2-user-roles--permissions](../../REQUIREMENTS.md#2-user-roles--permissions), [REQUIREMENTS.md#1-core-concept--flow](../../REQUIREMENTS.md#1-core-concept--flow)

#### Authentication and User Management
- **Story 3:** As a logged-in user, I want to register with email and password so that I can create a permanent profile for the watch party.  
  **Acceptance Criteria:**  
  - Registration endpoint implemented with email/password.  
  - Mock email confirmation process.  
  - Password validation (10+ characters, mixed case, numbers, symbols).  
  **Related Requirements:** [REQUIREMENTS.md#4-3-api--security](../../REQUIREMENTS.md#4-3-api--security), [REQUIREMENTS.md#2-user-roles--permissions](../../REQUIREMENTS.md#2-user-roles--permissions)

- **Story 4:** As a logged-in user, I want to log in securely so that I can access my profile and join sessions.  
  **Acceptance Criteria:**  
  - Login endpoint with authentication.  
  - Session persistence for logged-in users.  
  **Related Requirements:** [REQUIREMENTS.md#4-3-api--security](../../REQUIREMENTS.md#4-3-api--security), [REQUIREMENTS.md#2-user-roles--permissions](../../REQUIREMENTS.md#2-user-roles--permissions)

- **Story 5:** As an anonymous guest, I want to join without registration so that I can participate in the watch party quickly.  
  **Acceptance Criteria:**  
  - Guest user creation with random nickname and profile picture.  
  - Temporary identity assigned on join.  
  **Related Requirements:** [REQUIREMENTS.md#2-user-roles--permissions](../../REQUIREMENTS.md#2-user-roles--permissions), [REQUIREMENTS.md#1-core-concept--flow](../../REQUIREMENTS.md#1-core-concept--flow)

- **Story 6:** As a user, I want role-based permissions enforced so that hosts have control over the session while guests have limited actions.  
  **Acceptance Criteria:**  
  - Roles implemented (Guest, Host).  
  - Permissions checked for actions like adding/removing songs.  
  **Related Requirements:** [REQUIREMENTS.md#2-user-roles--permissions](../../REQUIREMENTS.md#2-user-roles--permissions)

#### Session Management
- **Story 7:** As a host, I want to create a new watch party session so that others can join via a QR code.  
  **Acceptance Criteria:**  
  - Session creation endpoint.  
  - QR code generation with session ID.  
  - In-memory storage for sessions using ConcurrentHashMap.  
  **Related Requirements:** [REQUIREMENTS.md#1-core-concept--flow](../../REQUIREMENTS.md#1-core-concept--flow), [REQUIREMENTS.md#3-2-tv-display-main-screen](../../REQUIREMENTS.md#3-2-tv-display-main-screen)

- **Story 8:** As a guest, I want to join an existing session by scanning the QR code so that I can enter the watch party.  
  **Acceptance Criteria:**  
  - Join session endpoint accepting QR/session ID.  
  - User added to session guest list.  
  **Related Requirements:** [REQUIREMENTS.md#1-core-concept--flow](../../REQUIREMENTS.md#1-core-concept--flow), [REQUIREMENTS.md#3-2-tv-display-main-screen](../../REQUIREMENTS.md#3-2-tv-display-main-screen)

- **Story 9:** As the system, I want automatic host handover when the current host leaves so that the watch party continues uninterrupted.  
  **Acceptance Criteria:**  
  - Logic to assign host role to next user in queue on disconnect.  
  - Handling for logged-in hosts (wait for reconnection or expire session).  
  **Related Requirements:** [REQUIREMENTS.md#2-user-roles--permissions](../../REQUIREMENTS.md#2-user-roles--permissions)

#### WebSocket Integration
- **Story 10:** As a user, I want real-time notifications when a song is added to the playlist so that the queue updates instantly across all devices.  
  **Acceptance Criteria:**  
  - WebSocket event SONG_ADDED implemented with STOMP.  
  - Message payload matches AsyncAPI spec.  
  - Real-time sync of playlist.  
  **Related Requirements:** [REQUIREMENTS.md#4-2-websocket-communication](../../REQUIREMENTS.md#4-2-websocket-communication), [REQUIREMENTS.md#3-2-tv-display-main-screen](../../REQUIREMENTS.md#3-2-tv-display-main-screen)

- **Story 11:** As a host, I want to reorder the playlist and see changes reflected in real-time so that I can manage playback effectively.  
  **Acceptance Criteria:**  
  - WebSocket event QUEUE_REORDERED implemented.  
  - Drag-and-drop reordering supported via API.  
  **Related Requirements:** [REQUIREMENTS.md#4-2-websocket-communication](../../REQUIREMENTS.md#4-2-websocket-communication), [REQUIREMENTS.md#3-1-mobile-remote-interface](../../REQUIREMENTS.md#3-1-mobile-remote-interface)

- **Story 12:** As a user, I want real-time updates when users join or leave the session so that I know the current participants.  
  **Acceptance Criteria:**  
  - WebSocket events USER_JOINED and USER_LEFT implemented.  
  - Guest list updates dynamically.  
  **Related Requirements:** [REQUIREMENTS.md#4-2-websocket-communication](../../REQUIREMENTS.md#4-2-websocket-communication)

- **Story 13:** As a user, I want playback state (play/pause/seek) synced in real-time so that all connected devices stay in sync.  
  **Acceptance Criteria:**  
  - WebSocket event PLAYBACK_STATE implemented.  
  - Seek-time and status broadcasted.  
  **Related Requirements:** [REQUIREMENTS.md#4-2-websocket-communication](../../REQUIREMENTS.md#4-2-websocket-communication)

- **Story 14:** As the system, I want race conditions prevented when multiple users add songs simultaneously so that duplicate entries are avoided.  
  **Acceptance Criteria:**  
  - Synchronized handling or message broker for add song action.  
  - No duplicate song IDs in queue.  
  **Related Requirements:** [REQUIREMENTS.md#4-3-api--security](../../REQUIREMENTS.md#4-3-api--security)

#### API Endpoints
- **Story 15:** As a guest, I want to add YouTube songs to the playlist so that I can contribute to the shared queue.  
  **Acceptance Criteria:**  
  - Add song REST endpoint.  
  - YouTube link validation and title scraping from HTML.  
  **Related Requirements:** [REQUIREMENTS.md#1-core-concept--flow](../../REQUIREMENTS.md#1-core-concept--flow), [REQUIREMENTS.md#3-1-mobile-remote-interface](../../REQUIREMENTS.md#3-1-mobile-remote-interface)

- **Story 16:** As a host, I want to reorder, remove, or clear songs from the playlist so that I have full control over the queue.  
  **Acceptance Criteria:**  
  - Reorder/remove/clear endpoints, host-only access.  
  - Playlist updates persisted in memory.  
  **Related Requirements:** [REQUIREMENTS.md#2-user-roles--permissions](../../REQUIREMENTS.md#2-user-roles--permissions), [REQUIREMENTS.md#3-1-mobile-remote-interface](../../REQUIREMENTS.md#3-1-mobile-remote-interface)

- **Story 17:** As a user, I want to change my nickname and profile picture so that I can customize my identity in the session.  
  **Acceptance Criteria:**  
  - Update nickname/PFP endpoint.  
  - Changes reflected in real-time via WebSocket.  
  **Related Requirements:** [REQUIREMENTS.md#2-user-roles--permissions](../../REQUIREMENTS.md#2-user-roles--permissions), [REQUIREMENTS.md#3-1-mobile-remote-interface](../../REQUIREMENTS.md#3-1-mobile-remote-interface)

#### Basic UI Integration (Mock)
- **Story 18:** As a frontend developer, I want REST endpoints available for UI consumption so that I can integrate the mobile remote and TV display interfaces.  
  **Acceptance Criteria:**  
  - Endpoints for joining, adding songs, reordering.  
  - Simple responses for frontend integration.  
  **Related Requirements:** [REQUIREMENTS.md#3-ui--frontend-requirements](../../REQUIREMENTS.md#3-ui--frontend-requirements)

- **Story 19:** As a TV user, I want toast notifications for added songs so that I see updates on the main screen.  
  **Acceptance Criteria:**  
  - Notification logic for song additions (title and user info).  
  - Mock implementation for TV display.  
  **Related Requirements:** [REQUIREMENTS.md#3-2-tv-display-main-screen](../../REQUIREMENTS.md#3-2-tv-display-main-screen)

#### Testing and Validation
- **Story 20:** As a developer, I want unit tests for services and controllers so that code reliability is ensured.  
  **Acceptance Criteria:**  
  - Unit tests written for key services.  
  - Tests pass on build.  
  **Related Requirements:** [REQUIREMENTS.md#5-backend-infrastructure](../../REQUIREMENTS.md#5-backend-infrastructure)

- **Story 21:** As a team, I want the E2E test suite to pass so that the application works end-to-end.  
  **Acceptance Criteria:**  
  - E2E tests from backend/e2e-tests run successfully.  
  - Basic validation of core flows.  
  **Related Requirements:** [REQUIREMENTS.md#5-backend-infrastructure](../../REQUIREMENTS.md#5-backend-infrastructure)

### Phase 2: Persistent Implementation (With Database)

#### Database Setup
- **Story 22:** As a developer, I want a database configured with JPA/Hibernate so that data can be persisted across sessions.  
  **Acceptance Criteria:**  
  - Spring Data JPA added.  
  - Database (e.g., PostgreSQL) set up.  
  - Entities created mirroring in-memory models.  
  **Related Requirements:** [REQUIREMENTS.md#4-1-persistence--memory-management](../../REQUIREMENTS.md#4-1-persistence--memory-management)

- **Story 23:** As a developer, I want database migrations set up so that schema changes are managed properly.  
  **Acceptance Criteria:**  
  - Flyway or Liquibase configured.  
  - Initial schema migration scripts.  
  **Related Requirements:** [REQUIREMENTS.md#4-1-persistence--memory-management](../../REQUIREMENTS.md#4-1-persistence--memory-management)

#### Persistence Layer
- **Story 24:** As a developer, I want repositories for CRUD operations so that data is stored and retrieved from the database.  
  **Acceptance Criteria:**  
  - Repositories implemented for User, Session, Song.  
  - Basic CRUD operations working.  
  **Related Requirements:** [REQUIREMENTS.md#4-1-persistence--memory-management](../../REQUIREMENTS.md#4-1-persistence--memory-management)

- **Story 25:** As a host, I want to "flush" in-memory data to the database when I log in so that the current session can be saved.  
  **Acceptance Criteria:**  
  - Flush feature migrates playlist and guests to DB.  
  - Triggered on host login.  
  **Related Requirements:** [REQUIREMENTS.md#4-1-persistence--memory-management](../../REQUIREMENTS.md#4-1-persistence--memory-management)

- **Story 26:** As the system, I want session expiration and cleanup so that old data is removed to manage resources.  
  **Acceptance Criteria:**  
  - Automatic cleanup for expired sessions.  
  - Persistence settings configurable.  
  **Related Requirements:** [REQUIREMENTS.md#4-1-persistence--memory-management](../../REQUIREMENTS.md#4-1-persistence--memory-management)

#### Enhanced Auth and Security
- **Story 27:** As a logged-in user, I want proper email confirmation so that my account is verified securely.  
  **Acceptance Criteria:**  
  - Email confirmation integrated (e.g., SendGrid).  
  - Confirmation required for account activation.  
  **Related Requirements:** [REQUIREMENTS.md#4-3-api--security](../../REQUIREMENTS.md#4-3-api--security)

- **Story 28:** As a user, I want JWT-based authentication for session persistence so that I stay logged in across browser closes.  
  **Acceptance Criteria:**  
  - JWT tokens implemented.  
  - Secure token handling.  
  **Related Requirements:** [REQUIREMENTS.md#4-3-api--security](../../REQUIREMENTS.md#4-3-api--security), [REQUIREMENTS.md#3-1-mobile-remote-interface](../../REQUIREMENTS.md#3-1-mobile-remote-interface)

- **Story 29:** As the system, I want strengthened security measures so that the application is protected against threats.  
  **Acceptance Criteria:**  
  - Password policies enforced.  
  - HTTPS mandatory.  
  - Rate limiting added.  
  **Related Requirements:** [REQUIREMENTS.md#4-3-api--security](../../REQUIREMENTS.md#4-3-api--security)

#### Multi-Instance Support
- **Story 30:** As the system, I want distributed session management so that multiple backend instances can handle watch parties.  
  **Acceptance Criteria:**  
  - Redis for shared session state.  
  - Support for MAX_PARTIES variable.  
  **Related Requirements:** [REQUIREMENTS.md#5-backend-infrastructure](../../REQUIREMENTS.md#5-backend-infrastructure)

- **Story 31:** As the system, I want WebSocket scaling with STOMP brokers so that real-time features work across instances.  
  **Acceptance Criteria:**  
  - STOMP broker configured for scaling.  
  - Events broadcasted across instances.  
  **Related Requirements:** [REQUIREMENTS.md#4-2-websocket-communication](../../REQUIREMENTS.md#4-2-websocket-communication), [REQUIREMENTS.md#5-backend-infrastructure](../../REQUIREMENTS.md#5-backend-infrastructure)

#### Performance and Security
- **Story 32:** As the system, I want caching for frequent queries so that performance is improved under load.  
  **Acceptance Criteria:**  
  - Redis caching implemented.  
  - Cached data for playlists and users.  
  **Related Requirements:** [REQUIREMENTS.md#4-3-api--security](../../REQUIREMENTS.md#4-3-api--security)

- **Story 33:** As the system, I want race conditions handled with database locks so that concurrent operations are safe.  
  **Acceptance Criteria:**  
  - Optimistic locking or DB locks for add/reorder.  
  - No data corruption on concurrent access.  
  **Related Requirements:** [REQUIREMENTS.md#4-3-api--security](../../REQUIREMENTS.md#4-3-api--security)

#### Full E2E and Load Testing
- **Story 34:** As a team, I want comprehensive E2E tests passing so that all features work in integration.  
  **Acceptance Criteria:**  
  - Full E2E suite runs successfully.  
  - Covers all user flows.  
  **Related Requirements:** [REQUIREMENTS.md#5-backend-infrastructure](../../REQUIREMENTS.md#5-backend-infrastructure)

- **Story 35:** As the system, I want load testing for multi-instance scenarios so that scalability is validated.  
  **Acceptance Criteria:**  
  - Load tests performed.  
  - Performance metrics meet requirements.  
  - CI/CD pipeline includes tests.  
  **Related Requirements:** [REQUIREMENTS.md#5-backend-infrastructure](../../REQUIREMENTS.md#5-backend-infrastructure)