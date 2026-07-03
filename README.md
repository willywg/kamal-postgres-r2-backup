# kamal-postgres-r2-backup

Daily encrypted Postgres backups for [Kamal](https://kamal-deploy.org) apps,
shipped to [Cloudflare R2](https://developers.cloudflare.com/r2/) — no fork,
no custom image, no vendor lock-in.

This is not a tool. It's a recipe: a `deploy.yml` accessory block plus a
runbook, using an existing, actively maintained image
([`solectrus/postgres-s3-backup`](https://github.com/solectrus/postgres-s3-backup))
that already does everything needed. R2 is S3-compatible, so pointing
`S3_ENDPOINT` at R2 is all it takes.

## Why R2

- **10 GB storage + 1M writes + 10M reads free per month.** A daily
  `pg_dump` of a small-to-medium app is nowhere close to those limits (a
  30-day retention of ~200 KB dumps is a few MB total).
- **Egress is free.** Unlike AWS S3, pulling a dump down to restore doesn't
  cost anything.
- **Lives outside your compute provider on purpose.** If your VPS/VM
  provider has an outage, a billing lockout, or you're mid-migration
  between clouds, your backups should not be sitting in the same basket.

## Why not build a custom backup image

`solectrus/postgres-s3-backup` (an actively maintained continuation of
[`eeshugerman/postgres-backup-s3`](https://github.com/eeshugerman/postgres-backup-s3))
already does exactly this:

- `pg_dump --format=custom` on a cron schedule (`SCHEDULE`, e.g. `@daily`)
- Optional GPG encryption before upload (`PASSPHRASE`)
- Upload via `aws-cli` to any S3-compatible endpoint (`S3_ENDPOINT`)
- Retention pruning (`BACKUP_KEEP_DAYS`)
- Published tags matching Postgres major versions 14–18, so you can match
  your server's `pg_dump` version exactly (important: an older client
  `pg_dump`-ing a newer server is not guaranteed to work)

Forking it to "support R2" would just be reimplementing S3-endpoint support
the image already has.

## Setup

### 1. Create the R2 bucket + API token

In the Cloudflare dashboard → R2 Object Storage:

1. Create a bucket (e.g. `myapp-db-backups`).
2. **Manage R2 API Tokens** → Create API Token → permission **Object Read &
   Write**, scoped to that single bucket only. Copy the Access Key ID and
   Secret Access Key — the secret is shown once.
3. Note your Account ID (shown in the R2 overview). The S3-compatible
   endpoint is:
   ```
   https://<ACCOUNT_ID>.r2.cloudflarestorage.com
   ```

### 2. Add the accessory to `config/deploy.yml`

See [`deploy.snippet.yml`](./deploy.snippet.yml). Key points:

- Pin the image tag to your Postgres **major version** (e.g. `:17` for
  Postgres 17) so `pg_dump` matches the server.
- `S3_REGION: auto` is what Cloudflare recommends for R2 with aws-cli.
- `S3_S3V4: "yes"` forces AWS Signature V4, which R2 requires (and modern
  aws-cli already defaults to, but pin it explicitly rather than relying on
  the image's bundled aws-cli version).
- If your Postgres accessory runs with `POSTGRES_HOST_AUTH_METHOD: trust`
  (no real password enforced — common in single-VM Kamal setups), the
  shared `POSTGRES_PASSWORD` secret may be intentionally empty. This
  image's own startup script still requires the env var to be *non-empty*
  (unrelated to real auth). Give this accessory an inert placeholder value
  via `env.clear` instead of pulling the empty secret — see the comment in
  the snippet.
- `PASSPHRASE` encrypts every dump with GPG before it leaves the box. Store
  it in your password manager the moment you generate it — it is not
  retrievable from Cloudflare or from the backup itself, and losing it
  makes every backup useless.

### 3. Add secrets to `.kamal/secrets` (gitignored, never commit)

```
POSTGRES_DATABASE=<same db name as your app's POSTGRES_DB>
S3_ACCESS_KEY_ID=<R2 token access key>
S3_SECRET_ACCESS_KEY=<R2 token secret>
PASSPHRASE=<generate with: openssl rand -base64 32>
```

### 4. Boot the accessory

```bash
kamal accessory boot backup
```

This starts a long-running container that sleeps until the next scheduled
tick — it does **not** run a backup immediately.

### 5. Verify end-to-end before trusting it

Don't wait for the cron to fire. Trigger one manually and confirm the
upload:

```bash
kamal accessory exec backup "sh backup.sh"
```

Add convenience aliases (see snippet) so this is just `kamal backup-now`.

## Restoring

See [`restore.md`](./restore.md) — the part everyone skips until the day
they need it.

## License

MIT.
