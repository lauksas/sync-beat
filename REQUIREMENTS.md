# SyncBeat – Multi-Language YouTube Watch Party

SyncBeat is a collaborative, music-focused YouTube watch party application designed for a TV-browser experience with remote mobile control.

## 1. Core Concept & Flow

The "Big Screen": A browser opens on a TV/Monitor. It displays a large QR Code for joining.

Joining: Users scan the QR code with their phones.

Guest System: Users enter as temporary guests (randomly assigned identity) or log in to use their permanent profile.

The Playlist: A shared queue where any guest can add YouTube links via a dedicated paste interface.

## 2. User Roles & Permissions

| Role              | Status        | Permissions                                      | Persistence                          |
|-------------------|---------------|--------------------------------------------------|--------------------------------------|
| Anonymous Guest   | Temporary    | Add songs, change temp nickname/pfp.             | Identity lost on disconnect.         |
| Logged-in Guest   | Authenticated| Add songs, use permanent nickname/pfp.           | Identity saved across sessions.      |
| Guest Host        | Temporary    | Same as Guest + Remove/Reorder/Clear songs.      | Becomes Host if first to join or previous host leaves. |
| Logged-in Host    | Authenticated| Full Room Control + Persistence settings.        | Always retains Host status.          |

### Host Handover Logic

If the current Host is a Guest Host and leaves, the role is automatically assigned to the next user in the connection queue.

If a Logged-in Host is present, they cannot be demoted. If they disconnect, the room waits for their reconnection or remains "Hostless" for song management until they return, unless the session expires.

## 3. UI & Frontend Requirements

### 3.1 Mobile Remote Interface

The "Quick-Add" Action: A prominent, dedicated "Paste YouTube Link" button.

Upon clicking, the app should attempt to read the clipboard (if permitted) or open a focused input field to immediately ingest the link.

Identity Toggle: Options to change nickname/pfp (for guests) or view profile stats (for logged-in users).

Playback Control: Host-only view for reordering the playlist via drag-and-drop.

Session Persistence: The user session should persist even if the browser is closed and reopened.

Leave Queue: Users must have a clear way to leave the queue or disconnect from the session.

### 3.2 TV Display (Main Screen)

QR Code Dynamics:
- Empty Room: Large QR code centered in the middle of the screen.
- Active Room: QR code shrinks to the bottom-left once the first user joins.

Notifications: A popup toast at the top-right whenever a song is added, displaying:
- The YouTube Video Title.
- The name/pfp of the user who added it.

Playlist View: A vertical list on the right side of the screen showing "Up Next."

## 4. Technical Specifications

### 4.1 Persistence & Memory Management

Memory Mode: If PERSISTENCE_ENABLED=false, all session data exists in a volatile state.

The "Flush" Feature: The backend must provide an internal mechanism to migrate "In-Memory" session data (current playlist/guest list) into the database if a Host decides to log in and save the session mid-party.

### 4.2 WebSocket Communication

To ensure real-time responsiveness without polling, WebSockets must handle:

- SONG_ADDED: Real-time queue updates and TV notifications.
- QUEUE_REORDERED: Instant sync of the playlist order across all connected remotes.
- USER_JOINED/LEFT: Dynamic updates to the guest list and host handover.
- PLAYBACK_STATE: Syncing the seek-time and play/pause status.

### 4.3 API & Security

HTTPS Only: Mandatory for all environments.

Auth Standards:
- Email confirmation for all registered accounts (Hosts and Logged-in Guests).
- Password: 10+ characters, mixed case, numbers, and symbols.

Race Conditions: The backend must handle the "Add to Queue" action through a message broker or a synchronized lock to prevent duplicate entry IDs when multiple users paste links at the same time.

API Documentation: Automatically generated Swagger/OpenAPI specification must be accessible via the API server.

## 5. Backend Infrastructure

Multi-Instance Support: The backend must support $N$ number of watch parties, limited only by the MAX_PARTIES variable in the .env file.

Containerization: Every language implementation (Go, Rust, Node, etc.) must include a multi-stage Containerfile that builds and run the application with production ready code.

Environment Variables: The .env file must be substituted by environment variables. The API should use the .env file for easy configuration, but environment variables always override it.

E2E Testing: All implementations must pass the suite in backend/e2e-tests powered by adios.