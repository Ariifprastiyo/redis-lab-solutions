# Redis Enterprise Lab Solutions

![Redis](https://img.shields.io/badge/Redis%20Enterprise-FF4438?style=flat-square&logo=redis&logoColor=white)
![Python](https://img.shields.io/badge/Python-3.9%2B-3776AB?style=flat-square&logo=python&logoColor=white)

Hands-on solutions for Redis Enterprise operations exercises: replication checks, RBAC automation through the REST API, and a semantic router built on RediSearch.

## Exercises

| # | Folder | What it covers |
|---|---|---|
| 1 | [`01-replicaof-key-insert`](01-replicaof-key-insert/insert_keys.py) | Insert 100 keys (`key:1` … `key:100`) into a source database and verify they replicate to a ReplicaOf target |
| 2 | [`02-rbac-rest-api`](02-rbac-rest-api/rbac_rest_api.py) | Create roles, users and a database via the Redis Enterprise REST API (`/v1/roles`, `/v1/users`, `/v1/bdbs`) |
| 3 | [`03-semantic-router`](03-semantic-router/semantic_router.py) | Semantic routing with a RediSearch index (`FT.CREATE` / `FT.SEARCH`) and per-route hit statistics |

## Requirements

```bash
pip install redis requests
```

## Configuration

All connection details are read from environment variables — no hosts or credentials are stored in the code.

| Variable | Used by | Default |
|---|---|---|
| `SOURCE_HOST`, `SOURCE_PORT` | 1 | `localhost`, `12000` |
| `REPLICA_HOST`, `REPLICA_PORT` | 1 | `localhost`, `12001` |
| `RE_API_BASE` | 2 | `https://localhost:9443` |
| `RE_ADMIN_USER`, `RE_ADMIN_PASSWORD` | 2 | — (required) |
| `RE_NEW_USER_PASSWORD` | 2 | — (required) |
| `SEMANTIC_DB_HOST`, `SEMANTIC_DB_PORT` | 3 | `localhost`, `14000` |

## Run

```bash
export SOURCE_HOST=10.0.0.11 REPLICA_HOST=10.0.0.12
python3 01-replicaof-key-insert/insert_keys.py

export RE_API_BASE=https://re-cluster.example.local:9443
export RE_ADMIN_USER=admin@example.local
read -s RE_ADMIN_PASSWORD && export RE_ADMIN_PASSWORD
read -s RE_NEW_USER_PASSWORD && export RE_NEW_USER_PASSWORD
python3 02-rbac-rest-api/rbac_rest_api.py

export SEMANTIC_DB_HOST=10.0.0.13
python3 03-semantic-router/semantic_router.py
```

> Exercise 2 disables TLS verification (`verify=False`) because lab clusters use self-signed certificates. Use a proper CA bundle in production.
