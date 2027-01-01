# Release verification checklist

Use this checklist for every Kappacut deployment. The deployment commands and service layout are documented in [DEPLOY.md](../DEPLOY.md); this file focuses on checks that should be recorded before and after a release.

## Before deployment

- [ ] Confirm the exact Git commit or release tag being deployed.
- [ ] Review the changes for database migrations, environment-variable changes, queue changes and media-path changes.
- [ ] Confirm required secrets are present in the deployment environment. Never paste secret values into logs, pull requests or this checklist.
- [ ] Confirm PostgreSQL and Redis are healthy and that the media volume has adequate free space.
- [ ] Confirm the most recent database backup completed and is readable; verify that the backup is copied off the application host.
- [ ] If the release includes a migration, review its upgrade and rollback implications before running it.

## Deployment

- [ ] Build the production Compose services from the intended commit.
- [ ] Apply reviewed Alembic migrations explicitly; do not rely on application startup to migrate the database.
- [ ] Start the services and inspect the web, worker, proxy and database logs for startup errors.
- [ ] Confirm the public URL uses HTTPS and the configured public base URL matches the deployed domain.

## Smoke test

Use a dedicated test account and a short, non-sensitive sample video.

- [ ] Open the application and sign in.
- [ ] Upload a sample video and confirm the upload completes.
- [ ] Confirm the analysis job is accepted and leaves the queue.
- [ ] Open the editor and verify candidate clips and timestamps are displayed.
- [ ] Render one clip and confirm the output plays and captions are readable.
- [ ] Download the rendered file and verify it is non-empty.
- [ ] Confirm the health endpoint reports healthy database and Redis dependencies and acceptable disk space.

Do not use real customer recordings for routine smoke tests unless the account owner has explicitly approved that use.

## After deployment

- [ ] Record the deployed commit, deployment time and operator.
- [ ] Check worker logs and queue depth during the first processing cycle.
- [ ] Confirm a new backup is produced after the release if the deployment changed database state.
- [ ] Keep the previous known-good release reference until the new release has completed its smoke test.

## Rollback decision

Roll back when the release prevents sign-in, upload, analysis, rendering or download; causes data corruption; or leaves the worker queue unable to make progress.

Before rolling back a database migration, confirm that the migration is reversible and that the rollback will not discard user data. If it is not safely reversible, restore using the documented backup procedure and escalate rather than improvising destructive commands.
