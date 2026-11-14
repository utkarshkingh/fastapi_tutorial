# fastapi_SocialMedia_basic

A basic social media API built with FastAPI. A user uploads a post with a caption. The feed shows posts from newest to oldest.

## Overview

| Item   | Detail                                           |
| ------ | ------------------------------------------------ |
| Stack  | Python 3.13, FastAPI, SQLAlchemy (async), SQLite |
| Data   | `test.db` (created on first start)               |
| Status | Early stage. Uploads are not stored yet.         |

## Endpoints

| Method | Path      | Action                                                     |
| ------ | --------- | ---------------------------------------------------------- |
| POST   | `/upload` | Takes a file and a caption. Saves a post with a placeholder URL. |
| GET    | `/feed`   | Returns all posts, newest first.                           |

## Contents

| Path                  | Purpose                                      |
| --------------------- | -------------------------------------------- |
| `main.py`             | Starts the server                            |
| `app/app.py`          | Routes                                       |
| `app/db.py`           | Database model and session                   |
| `app/schema.py`       | Pydantic models                              |
| `asyncio_tutorial.py` | Notes on Python `asyncio` (not part of the API) |

## Planned

The dependencies include `fastapi-users` (login) and `imagekitio` (file hosting). The code does not use them yet.

## Run

```bash
uv sync
uv run main.py
```

The API starts on `http://localhost:8000`. Open `/docs` to try it.
