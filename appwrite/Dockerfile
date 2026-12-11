# One image for every Appwrite role. The API runs the default CMD; realtime,
# worker, and the task services set a Railway start command (realtime, worker,
# schedule, maintenance, interval) — the same entrypoints upstream compose uses.
# Appwrite 2.8 moved mail delivery and execution logs out of the PHP worker into two Rust
# workers, which upstream ships as their own images. Each is one static binary idling at a
# few MiB, so they run inside the `worker` service (see ./worker) instead of as two more
# services: a deploy made before 2.8 gets them with the update, with nothing to add by hand.
# One version for all three: the workers must match the server.
ARG APPWRITE_VERSION=2.8.0
# upgrade: skip
FROM appwrite/appwrite:${APPWRITE_VERSION}-worker-mails AS worker-mails
# upgrade: skip
FROM appwrite/appwrite:${APPWRITE_VERSION}-worker-executions AS worker-executions
FROM appwrite/appwrite:${APPWRITE_VERSION}

ENV _APP_ENV=production \
    _APP_EDITION=self-hosted \
    _APP_LOCALE=en \
    _APP_CPU_NUM=4 \
    _APP_WORKER_PER_CORE=2 \
    _APP_WORKERS_NUM=1 \
    _APP_DB_ADAPTER=postgresql \
    _APP_DB_PORT=5432 \
    _APP_DB_SCHEMA=appwrite \
    _APP_DB_USER=appwrite \
    _APP_VECTORSDB=enabled \
    _APP_REDIS_PORT=6379 \
    _APP_OPTIONS_FORCE_HTTPS=disabled \
    _APP_OPTIONS_ROUTER_FORCE_HTTPS=disabled \
    _APP_OPTIONS_ABUSE=enabled \
    _APP_CONSOLE_WHITELIST_ROOT=enabled \
    _APP_USAGE_STATS=enabled \
    _APP_STORAGE_DEVICE=s3 \
    _APP_STORAGE_LIMIT=30000000 \
    _APP_STORAGE_PREVIEW_LIMIT=20000000 \
    _APP_EXECUTOR_SECRET=executor-not-deployed-on-railway \
    _APP_EXECUTOR_HOST=http://executor-not-deployed/v1

COPY --from=worker-mails /usr/local/bin/worker-mails /usr/local/bin/worker-mails
COPY --from=worker-executions /usr/local/bin/worker-executions /usr/local/bin/worker-executions
COPY worker /usr/local/bin/worker
RUN chmod +x /usr/local/bin/worker
