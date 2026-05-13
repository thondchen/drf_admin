# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project overview

`drf_admin` is the **backend** of a separated front-end/back-end RBAC admin system. Stack: Django 2.2 + Django REST Framework 3.11 + Channels 2.4 (WebSocket) + Redis + APScheduler + Celery. SQLite is the default DB (swap to MySQL by editing `DATABASES` in `drf_admin/settings/dev.py`). The Vue frontend lives in a separate repo (`fe_admin`) and expects this server on port 8769.

Targets Python 3.6.2+. README says development is done on Windows; Linux "may have bugs" — be aware when fixing platform-sensitive code (paths, signals, Celery worker pool).

## Commands

All Django commands require `DJANGO_SETTINGS_MODULE` to point at `drf_admin.settings.dev` (the default `manage.py` already sets this). Redis must be running and have `notify-keyspace-events KEA` enabled (the online-user middleware relies on key-expiry events).

```bash
pip install -r requirements.txt

python manage.py migrate
python manage.py loaddata init.json          # seeds users, roles, permissions; admin/123456, visitor/123456
python manage.py runserver 0.0.0.0:8769      # API + Swagger at http://127.0.0.1:8769/api/swagger/

python manage.py test                        # run all tests
python manage.py test oauth                  # run a single app's tests
python manage.py test system.tests.SomeTest.test_x   # single test

# Celery worker (broker = Redis DB 15)
celery -A celery_tasks.main worker --loglevel=info
celery -A celery_tasks.main worker --loglevel=info -P eventlet   # Windows
```

There is no lint config, no pre-commit, no separate pytest config — use Django's built-in `test` runner. The project has no Dockerfile.

## Architecture

### Apps live under `drf_admin/apps/`, but import as top-level

`drf_admin/settings/dev.py` does `sys.path.insert(0, os.path.join(BASE_DIR, 'apps'))`, so code says `from oauth.models import Users` and `INSTALLED_APPS` lists `'oauth'`, not `'drf_admin.apps.oauth'`. When adding a new app, register it the same way and add `path(f'{base_api}<name>/', include('<name>.urls'))` to `drf_admin/urls.py`.

Apps: `oauth` (auth/login/JWT), `system` (users/roles/permissions/departments/jobs — the RBAC core), `monitor` (online users, IP blacklist, error logs, server stats via WebSocket), `cmdb` (asset management), `information` (personal center), `work` (placeholder, not registered in INSTALLED_APPS).

### Request lifecycle: middleware order is load-bearing

`MIDDLEWARE` in `dev.py` ends with three project-specific middlewares whose order is asserted by a comment:

1. `IpBlackListMiddleware` — checks `ip_black_list` set in Redis DB 2; short-circuits with 400 if hit.
2. `OnlineUsersMiddleware` — refreshes `online_user_{user_id}_{ip}` hash in Redis DB 3 with a 10-minute TTL on every authenticated response; Redis keyspace notifications mark users offline.
3. `OperationLogMiddleware` then `ResponseMiddleware` — these two **must stay last and in that order**. `OperationLogMiddleware` reads `response.data` (so it must run after DRF rendering) and masks `password`/`token` fields; `ResponseMiddleware` then rewrites every JSON `Response` into `{msg, errors, code, data}` (code 200 for 2xx, code 1 for 4xx/5xx).

The unified envelope means callers see `code: 200` even though the HTTP status is also 200/201, and `code: 1` for errors. Don't add views that bypass DRF's `Response`, or you'll skip the envelope.

### RBAC permissions (`drf_admin/utils/permissions.py`)

Every request is checked by `RbacPermission` (registered globally in `REST_FRAMEWORK['DEFAULT_PERMISSION_CLASSES']`):

1. Inactive users get 400 "用户已被锁定".
2. Paths matching `settings.WHITE_LIST` (login, info, swagger) bypass.
3. Users whose `roles` include `admin` bypass.
4. Otherwise: a Redis hash `user_permissions_manage` (DB 2) maps `path` → JSON list of `{method, sign}`; `redis_storage_permissions` in `drf_admin/common/permissions.py` rebuilds it from the `system.Permissions` table. The request is allowed iff the user's permission `sign` list (cached at `user_info_<id>`) contains a matching entry for the request's method.

When you add or change a `Permissions` row, the Redis hash must be invalidated; see `system/signals.py` and `system.views.permissions` for how this is currently done. Permission `path` values are matched against the request path using `REGEX_URL = '^{url}$'` after prepending `BASE_API`.

### View base classes (`drf_admin/utils/views.py` + `routers.py`)

Use `AdminViewSet` (`ModelViewSet` + `MultipleDestroyMixin`) together with `AdminRouter` (a subclass of `SimpleRouter`) to get a `DELETE` on the **collection** URL that accepts `{"ids": [...]}` and batch-deletes. This is non-standard DRF — `delete` on the list route normally doesn't exist. `OperationIDAutoSchema` renames the Swagger op id from `delete` → `multiple_delete` so drf-yasg generates correct clients.

Also provided:
- `TreeAPIView` + `TreeSerializer` — builds an Element-UI `{id, label, pid, children}` tree from any model with a `pid` self-FK (used for departments, menu permissions).
- `ChoiceAPIView` — exposes a model's `choices` tuple as `{value, label}` JSON.
- `drf_admin.common.models.BaseModel` (abstract, `create_time`/`update_time`), and `BasePasswordModels` (AES-ECB encrypt/decrypt of stored plaintext passwords using `SECRET_KEY[4:20]` as the key — used for CMDB server credentials).

### Auth: JWT + dual-field login

`oauth.utils.UsernameMobileAuthBackend` lets users log in with either `username` or an 11-digit mobile (regex `^1[3-9]\d{9}$`). JWT is `djangorestframework-jwt` with `Bearer` prefix and a 1-day token / 7-day refresh window. The custom user model is `oauth.Users` (set as `AUTH_USER_MODEL`); it adds `name`, `mobile`, `image`, M2M `roles`, FK `department`.

### Redis layout

Multiple logical DBs are used and the code reads/writes them by alias — don't change these without updating every caller:

| DB | Alias / purpose |
|----|-----------------|
| 0  | `default` (general cache) |
| 1  | `session` (Django session backend) |
| 2  | `user_info` (per-user permission cache `user_info_<id>`, `user_permissions_manage`, `ip_black_list`) |
| 3  | `online_user` (online presence with TTL) |
| 4  | `channels` (channels_redis layer, symmetric-encrypted with SECRET_KEY) |
| 15 | Celery broker |

`drf_admin/common/redis.py` provides `acquire_lock`/`release_lock` — a UUID-tagged Redis distributed lock used by the `@single_task` decorator (`apps/system/jobs/decorators.py`) so scheduled jobs in multi-node deployments only run once per tick.

### WebSocket

ASGI entry is `drf_admin/routing.py` (`ASGI_APPLICATION = 'drf_admin.routing.application'`). `TokenAuthMiddleware` (`drf_admin/utils/websocket.py`) extracts the JWT from the query string (`?token=...`) and resolves it through `WebSocketTokenAuthentication`. The only consumer today is `monitor.consumers.service.ResourcesConsumer` at `/monitor/service` for live server metrics.

### Scheduled jobs

Two independent systems coexist:

- **django-apscheduler** for user-managed Cron jobs — see `apps/system/jobs/` and the `system.views.jobs` endpoints. Job functions are discovered from `apps/system/jobs/warehouse/` (e.g. `backup.py`). The scheduler is started by importing `apps/system/jobs/run.py`.
- **Celery** in `celery_tasks/` for app-internal async tasks (e.g. `celery_tasks/sms/tasks.py`). Broker config is in `celery_tasks/config.py`.

### Exception handling

`drf_admin/utils/exceptions.py::exception_handler` is wired in as DRF's `EXCEPTION_HANDLER`. It flattens nested `ValidationError` dicts/lists into a single `detail` string, treats `AssertionError` as a 400 (so `assert` is a valid validation shortcut), and on any unhandled exception writes an `ErrorLogs` row (in the `monitor` app) plus logs to the `error` logger before returning a generic 500. Anything reading `response.data['detail']` should expect a string after this handler runs.

### Logging

Four named loggers (`info`, `operation`, `query`, `error`) write rotating files to `<repo>/../logs/` (the directory is auto-created **outside** the project root — `os.path.dirname(BASE_DIR)`). When adding manual logs prefer these names over root logger.

## Conventions

- **Chinese in code is normal.** `verbose_name`, `help_text`, error messages, and many comments are in Simplified Chinese. Keep that style for new model fields and user-facing messages.
- **`BASE_API = 'api/'`** prefixes every route. URL whitelists and the RBAC matcher prepend it via `RbacPermission.pro_uri`, so write `Permissions.path` rows without the `/api/` prefix.
- **Default password** for newly-created users comes from `DEFAULT_PWD` env var (falls back to `123456`).
- The `pro.py` settings module is a stub — only `dev.py` is wired up. Don't assume `pro.py` mirrors `dev.py` when changing settings; update both.
