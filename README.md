# Training Video Library

A React video player backed by Express and MongoDB. Open a lesson, watch a few seconds, then return to the lesson to resume at its saved timestamp.

**Two playback paths** exist in this demo. [Video.js](frontend/src/components/Video.js) imports three clips directly for standalone playback. The [library](frontend/src/components/VideoList.js) reads lesson records from MongoDB. Only the library detail page saves progress through the API.

## Playback sequence

```mermaid
sequenceDiagram
  participant P as Lesson page
  participant A as Express
  participant D as MongoDB
  P->>A: Request lesson by ID
  A->>D: Read video record
  D-->>A: Filename and saved seconds
  A-->>P: Lesson details
  P->>A: Request MP4
  A-->>P: Video content
  P->>A: Report playback position
  A->>D: Update progress
```

If a lesson appears in the list but will not play, compare its `fileName` with the exact filename and capitalisation in [the videos folder](frontend/src/videos/).

## Run locally

Start MongoDB on port 27017. In `mongosh`, add a lesson that points to a bundled clip. The command can be repeated without resetting progress.

```javascript
use training-module
db.videos.updateOne(
  { fileName: "Video1.mp4" },
  { $setOnInsert: { title: "Lesson 1", progress: 0 } },
  { upsert: true }
)
```

In two terminals, starting at the repository root, run the API and client.

```bash
cd backend
npm install
node app.js
```

```bash
cd frontend
npm install
npm start
```

Open [the library](http://localhost:3000). The development server forwards API and video requests to Express on port **5000**. Check [the JSON list](http://localhost:5000/api/videos) if the library appears empty.

## How resume works

| Request | Purpose |
| --- | --- |
| `GET /api/videos` | List titles and lesson IDs |
| `GET /api/videos/:id` | Load a filename and saved position |
| `GET /videos/Video1.mp4` | Serve the matching file from `frontend/src/videos` |
| `POST /api/videos/:id/progress` | Save elapsed seconds, for example `{"progress":12}` |

[VideoPage](frontend/src/pages/VideoPage.js) passes the saved time to the [player](frontend/src/components/VideoPlayer.js). Playback events trigger writes through the [controller](backend/controllers/videoController.js). Reload the lesson and compare the position with the API response.

Progress belongs to the **video record**, so viewers share one timestamp. Independent learner histories would require a separate user-and-video record. Production hosting also needs routing for both `/api` and `/videos`.
