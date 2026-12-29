# The bare tag is PostgreSQL 18 (same as 18-<v>); check PG_MAJOR before a bump: 19 needs a data migration.
# 0.3.5 is 0.3.3 rebuilt with Debian's glibc fix for CVE-2026-136270; 0.3.6 and later also move
# pgvector 0.8 to 1.0, which changes how many results VectorsDB queries return.
FROM appwrite/postgres:0.3.5

ENV POSTGRES_DB=appwrite \
    POSTGRES_USER=appwrite
