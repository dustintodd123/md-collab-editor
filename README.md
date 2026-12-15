# mdeditor

**The world's simplest collaborative Markdown editor.**

Open the app, get a fresh document, share the link, and everyone with the link edits the same Markdown in real time with a live preview beside it. There are no accounts, no sign-up, and no setup for the people you share with.

The whole app is one small Node.js server (`server.js`) and one HTML page (`public/index.html`).

## Features

- **Rooms by link.** Visiting the app without a `?room=` parameter creates a new room with a random ID and redirects you to it. Anyone who opens that URL joins the same document.
- **Real-time sync.** Edits are sent over WebSockets and appear for everyone in the room almost instantly. A presence counter shows how many people are online.
- **Live preview.** GitHub-flavored Markdown (tables, task lists, strikethrough, fenced code) is rendered side by side with the editor. The preview pane can be collapsed, and the choice is remembered in your browser.
- **Formatting toolbar.** Buttons for headings, bold, italic, strikethrough, inline code, code blocks, links, images, bullet, numbered and task lists, blockquotes, horizontal rules, and tables, plus a button to copy the whole document.
- **Keyboard shortcuts.** `Ctrl/Cmd+B` bold, `Ctrl/Cmd+I` italic, `Ctrl/Cmd+K` link, ``Ctrl/Cmd+` `` inline code, and `Tab` indents by two spaces.
- **Autosave.** Changed documents are saved every 30 seconds, when the last person leaves a room, and when the server shuts down. A save indicator shows Saved or Unsaved, and clicking it while unsaved saves immediately.
- **Version history.** A checkpoint is kept at most every 10 minutes while a document is being edited. The History menu lists checkpoints from the last 24 hours and can restore any of them (the current text is checkpointed first, so a restore can be undone).
- **Import.** Load a `.md`, `.markdown`, or `.txt` file into the current room.
- **New Room and Copy Link** buttons in the header.
- **Mobile friendly.** On narrow screens the editor and preview become tabs, and the toolbar scrolls horizontally.
- **Reconnects automatically.** If the connection drops, a banner appears and the client retries with backoff.

## How it works

```
Browser (public/index.html)                Server (server.js)
  textarea + marked preview   <── WebSocket ──>  in-memory rooms
                              ── REST (save, versions, revert) ──>   │
                                                                     ▼
                                                     Turso (libSQL)  or  ./data files
```

- Each open room is held in memory on the server. When a client types, it sends the **full document** to the server (debounced by 30 ms), and the server broadcasts it to everyone else in the room.
- Rooms that changed are written to storage every 30 seconds. When the last client disconnects, the room is saved and dropped from memory.
- Checkpoints older than 24 hours are purged every hour.

### Storage

Storage is picked at startup:

| Condition | Backend | Where data lives |
|---|---|---|
| `TURSO_URL` **and** `TURSO_AUTH_TOKEN` are set | [Turso](https://turso.tech) (libSQL) | `rooms` and `versions` tables, created automatically |
| Either is missing | Local files | `data/<room>.md` and `data/versions/<room>/<timestamp>.md` |

File storage is fine for local development, but most hosts (including Render's free tier) have ephemeral disks, so use Turso for any real deployment or documents will be lost on restart.

## Running locally

Requires Node.js 18 or newer.

```bash
git clone https://github.com/dustintodd123/md-collab-editor.git
cd md-collab-editor
npm install
npm start
```

Then open http://localhost:3000. You'll be redirected to a new room. Open the same URL in a second window to see live collaboration.

To use Turso locally instead of files:

```bash
TURSO_URL=libsql://your-db.turso.io TURSO_AUTH_TOKEN=your-token npm start
```

## Configuration

| Variable | Required | Description |
|---|---|---|
| `PORT` | No | Port to listen on. Defaults to `3000`. |
| `TURSO_URL` | No | Turso database URL (starts with `libsql://`). |
| `TURSO_AUTH_TOKEN` | No | Turso auth token. Both Turso variables must be set to enable Turso. |

## Deploying

### Render

The repo includes a `render.yaml` blueprint. Create a new Blueprint (or Web Service) from this repo on Render, then set `TURSO_URL` and `TURSO_AUTH_TOKEN` in the service's environment. Render runs `npm install` and `node server.js`.

### Railway

A `railway.json` is also included. It builds with Nixpacks, starts with `npm start`, and restarts on failure. Add the Turso variables in the Railway service settings.

### Anywhere else

Any host that runs Node.js and supports WebSockets will work. Run `npm install` and `npm start`, and set the environment variables above.

## HTTP and WebSocket API

The frontend uses these endpoints, which you can also call directly.

| Method | Path | Description |
|---|---|---|
| `GET` | `/?room=<id>` | The editor for a room. |
| `POST` | `/api/rooms/:roomId/save` | Save the room's in-memory content now. |
| `GET` | `/api/rooms/:roomId/versions` | List checkpoints as `{ timestamp, date }`, newest first. |
| `POST` | `/api/rooms/:roomId/revert/:timestamp` | Restore a checkpoint and push it to everyone in the room. |

WebSocket: connect to `ws(s)://<host>/?room=<id>`. Messages are JSON:

- Server to client: `init` (`content`), `edit` (`content`), `presence` (`count`), `saved`.
- Client to server: `edit` (`content`).

## Limitations

This is intentionally minimal, so a few things are worth knowing:

- **Last write wins.** Each edit sends the whole document, with no merging (no OT or CRDT). If two people type at the same moment, one person's latest keystrokes can be overwritten. It works best when collaborators aren't typing in the same instant.
- **No access control.** Anyone with a room link can read and edit that document. Room IDs are random UUIDs, so treat the link like a secret.
- **Rendered HTML is not sanitized.** The preview renders raw HTML in Markdown, so only share rooms with people you trust.
- **Single server instance.** Rooms live in one process's memory, so the app can't be scaled horizontally as is.
- **History is short.** Checkpoints are kept for 24 hours.

## Project layout

```
server.js           Express + WebSocket server, storage backends, autosave and history
public/index.html   The entire frontend (HTML, CSS, JS); loads marked and highlight.js from CDNs
render.yaml         Render blueprint
railway.json        Railway config
```
