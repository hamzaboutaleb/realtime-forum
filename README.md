# Real-Time Forum

A web forum for sharing posts, discussing them in comments, and chatting privately in real time. The server is written in Go, the browser UI uses vanilla JavaScript, and SQLite stores forum data.

![Forum feed showing tagged discussions and the contacts panel](img/forum-feed.png)

## Features

- Register an account and sign in with your nickname or email.
- Browse the feed, publish tagged posts, and join discussions in the comments.
- Like or dislike posts and comments.
- Send private messages over WebSockets, view message history, and see online status and typing indicators.
- Use the filter API to query posts by tag or retrieve your own posts and posts you’ve reacted to.

## Run locally

Install Go 1.22.3 or newer and a C compiler such as GCC or Clang. The SQLite driver uses CGO.

From the project root, run:

```sh
CGO_ENABLED=1 go run .
```

Open [http://localhost:8000](http://localhost:8000) and select **Register** to create an account. The server initializes its SQLite tables on startup and stores data in `database/database.db`.

### Run with Docker

```sh
docker build -t real-time-forum .
docker run --rm -p 127.0.0.1:8000:8000 real-time-forum
```

Open [http://localhost:8000](http://localhost:8000). To keep data across container runs, mount the project’s `database/` directory at `/app/database`.

## Screenshots

| Screen | Screenshot |
| --- | --- |
| Login | [forum.png](img/forum.png) |
| Registration | [forum-register.png](img/forum-register.png) |
| Forum feed | [forum-feed.png](img/forum-feed.png) |
| Post and comments | [forum-post.png](img/forum-post.png) |
| New post | [forum-new-post.png](img/forum-new-post.png) |
| Private chat | [forum-chat.png](img/forum-chat.png) |
| Page not found | [forum-error.png](img/forum-error.png) |

The signed-in screenshots show sample accounts, posts, and messages.

## Project layout

| Path | Contents |
| --- | --- |
| `main.go` | Server startup and HTTP routes |
| `api/` | JSON endpoints and WebSocket handling |
| `config/`, `database/` | Session setup, database connection, and SQLite schema |
| `models/`, `services/` | Data access and forum logic |
| `static/`, `template/` | Browser UI and HTML template |
