# 📺 SyncBeat: The Ultimate YouTube Watch Party

SyncBeat is a "TV-first" collaborative music video player. Open it on a big screen, scan the QR code with your phone, and start a democratic (or host-dictated) jam session.

This monorepo will contain multiple implementations of the same specification to facilitate learning across different tech stacks.

For detailed technical requirements and specifications, see [REQUIREMENTS.md](REQUIREMENTS.md).

## 📂 Monorepo Structure

```
.
├── backend/
│   ├── api-spec/
│   │   ├── asyncapi.yaml
│   │   └── openapi.yaml
│   ├── bun/
│   ├── go-gin/
│   ├── java-quarkus/
│   ├── java-spring/
│   │   └── IMPLEMENTATION_SUGGESTION_SPRING_BOOT.md
│   ├── node/
│   ├── python-django/
│   └── python-flask/
├── e2e-testing/
├── frontend/
│   ├── angular/
│   ├── react/
│   └── vue/
├── infrastructure/
│   ├── ansible/
│   ├── aws/
│   ├── helm/
│   └── vm-debian/
├── LICENSE
├── README.md
├── REQUIREMENTS.md
```

## 🚀 Core Features

### 1. The TV Experience
- **Invitation System**: On launch, a huge QR code sits in the center. Once the first user joins, it shrinks to the bottom-left.
- **Real-time Notifications**: When a track is added, a popup slides in at the top-right showing the title and who added it.
- **Smart Playback**: Auto-plays the first video. Once finished, it cycles through the shared playlist automatically.

### 2. The Remote (Mobile) Control
- **Guest Access**: Zero-friction joining. Scan and get a "Reddit-style" random nickname (e.g., JazzyJaguar77) and pfp.
- **Paste & Play**: A prominent "Paste Link" button that grabs YouTube URLs from the clipboard or manual input.
- **Logged-in Guests**: Users can log in to keep their profile/stats without being the room host.

### 3. Session Governance
- **Host Handover**:
  - If the "Guest Host" leaves, the next user in line becomes the host.
  - If a Logged-in Host is present, they own the room permanently.
- **Queue Control**: Only the Host can reorder tracks or clear the playlist.

## 🛠 Technical Requirements

### Backend Logic
- **Persistence Toggle**:
  - `PERSISTENCE_ENABLED=false`: Everything lives in RAM. If everyone leaves, the data is wiped.
  - `PERSISTENCE_ENABLED=true`: Requires Host login. Data is saved to the DB.
- **Migration**: Backends must implement a method to "flush" in-memory data to the DB if a host logs in mid-session.
- **Concurrency**: Use a message queue or locking mechanism to handle race conditions when multiple guests paste links simultaneously.
- **Multi-Tenancy**: Support `MAX_PARTIES` (from env) concurrent rooms.

### Communication (WebSockets)
To avoid polling, the following must be handled via WSS:
- `JOIN_ROOM` / `USER_UPDATE`
- `ADD_TO_PLAYLIST` (Race-condition protected)
- `REORDER_PLAYLIST` (Host only)
- `SYNC_VIDEO_STATE` (Play/Pause/Seek)

## 🔒 Security Standards
- **Protocol**: Strictly HTTPS/WSS.
- **Auth**: 10+ character passwords (mixed case/symbols) + Email confirmation.
- **Validation**: Strict input sanitization for YouTube URLs and user-generated text.

## 📦 Deployment & Testing

### Containerization
Every implementation folder must contain a `Containerfile`.

```bash
# Example build
docker build -t syncbeat-backend-java ./backend/java-spring/
```

### Environment Configuration (Java Spring)
The `.env.*` files are git-ignored, so create your local one from the example:

```bash
cd backend/java-spring
cp .env.example .env.dev
```

`docker-compose.yml` reads `.env.dev`, and running locally with the `dev` profile (`./mvnw spring-boot:run`) imports it too. Real environment variables always override the file.

### E2E Testing (The 'Adios' Standard)
All backend versions must pass the Node.js/Adios test suite located in `/e2e-testing/`. This ensures parity across languages.

## 📡 API & Payload Schemas (Standard)

### POST /api/auth/register
```json
{
  "email": "user@example.com",
  "password": "StrongPassword123!",
  "display_name": "MusicLover"
}
```

### WS ADD_VIDEO
```json
{
  "event": "playlist_add",
  "payload": {
    "url": "https://www.youtube.com/watch?v=dQw4w9WgXcQ",
    "user_id": "guest_123",
    "nickname": "FunkyFerret"
  }
}
```