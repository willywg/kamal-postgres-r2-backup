# Restoring from a backup

This is the part that matters — a backup you've never restored is a backup
you don't actually have. Test this at least once before you need it for
real (e.g. right after setting it up, against a scratch database).

## What you need

- The R2 credentials (`S3_ACCESS_KEY_ID` / `S3_SECRET_ACCESS_KEY` /
  `S3_ENDPOINT` / `S3_BUCKET`) — same ones used for backing up.
- The `PASSPHRASE` used to encrypt the dump (from your password manager —
  it is not stored anywhere retrievable).
- `awscli` and `gnupg` installed locally, or run this from inside the
  running backup accessory (it already has both).

## 1. List available backups

```bash
export AWS_ACCESS_KEY_ID=<S3_ACCESS_KEY_ID>
export AWS_SECRET_ACCESS_KEY=<S3_SECRET_ACCESS_KEY>
export AWS_DEFAULT_REGION=auto

aws --endpoint-url https://<ACCOUNT_ID>.r2.cloudflarestorage.com \
  s3 ls s3://myapp-db-backups/myapp-api/
```

Backups are named `<database>_<ISO-timestamp>.dump.gpg`. Pick the one you
want.

## 2. Download and decrypt

```bash
aws --endpoint-url https://<ACCOUNT_ID>.r2.cloudflarestorage.com \
  s3 cp s3://myapp-db-backups/myapp-api/myapp_2026-07-03T22:10:36.dump.gpg .

gpg --decrypt --batch --passphrase "<PASSPHRASE>" \
  --output myapp.dump myapp_2026-07-03T22:10:36.dump.gpg
```

## 3. Restore into Postgres

The dump is in `pg_dump --format=custom`, so use `pg_restore`. Match the
`pg_restore` version to the dump's source Postgres major version (same
reasoning as picking the image tag when backing up).

**Into a fresh/empty database** (typical case: new server, disaster
recovery):

```bash
pg_restore -h <new-postgres-host> -p 5432 -U postgres \
  -d myapp --clean --if-exists --no-owner --create \
  myapp.dump
```

- `--create` creates the database itself from the dump's stored name —
  omit it and pre-create the DB yourself if you'd rather control the name.
- `--clean --if-exists` drops existing objects first, safe to include even
  against a database that's already empty.
- `--no-owner` avoids failing on role/owner mismatches if the restoring
  server has different role names than the original.

**Sanity-check before trusting it**: connect and check row counts on a
couple of key tables against what you'd expect, don't just check that the
restore command exited 0.

## 4. Point the app at the restored database

Update `POSTGRES_HOST` / connection string, redeploy, verify the app boots
and reads real data.

## Doing this as part of a server migration

If you're moving the whole app to a new VM/VPS (not just recovering from
data loss), the sequence is:

1. Provision the new server, install Docker + Kamal's requirements.
2. Restore the latest backup into a fresh Postgres accessory there (steps
   1–3 above).
3. `kamal deploy` the app pointed at the new server.
4. Re-point DNS.
5. Re-run `kamal accessory boot backup` on the new server so backups don't
   have a gap — the whole point of doing this via a portable Kamal
   accessory instead of a managed DB service is that this step is
   copy-paste, not a migration project of its own.
