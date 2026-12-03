# Neon migrations

Apply numbered migrations in order. Existing installations with `0001_init.sql` applied must apply `0002_scene_ordering.sql` before deploying the scene-ordering application code. The migration adds functions and a trigger; it does not rewrite existing scene content or positions.

```sh
psql "$DATABASE_URL" -v ON_ERROR_STOP=1 --single-transaction -f neon/migrations/0002_scene_ordering.sql
```

The server's `DATABASE_URL` must use the migration/function owner. The reorder function accepts the authenticated actor only from the server session and checks ownership inside its transaction. Its EXECUTE grants are restricted to the owner, including removal of grants inherited from Neon's default privileges. Do not grant this function to Data API roles.

Run the database tests without connecting to any application database:

```sh
python3 scripts/test-scene-ordering.py
```

They start a disposable PostgreSQL cluster using `initdb`, `pg_ctl`, and `psql` from PATH and stop it after the tests. They cover RLS writes, actor spoofing, membership validation, stale requests, concurrent reorders/creation, and append placement on restore/move.

## Production Google sign-in

On the production branch selected by `NEON_AUTH_BASE_URL`, open **Auth → Configuration → Domains** and keep both application origins in the trusted domains list:

- `https://plotamour.com`
- `https://www.plotamour.com`

Neon checks the request's `Origin` as well as OAuth redirect destinations. Missing entries reject sign-in with HTTP 403 and `INVALID_ORIGIN` before Google opens. See [Neon's domain configuration guide](https://neon.com/docs/auth/guides/configure-domains).

Check each live origin without credentials:

```sh
node scripts/check-auth-cookies.mjs https://plotamour.com
node scripts/check-auth-cookies.mjs https://www.plotamour.com
```

Both probes must pass. They check that sign-in can start and that the OAuth challenge cookies preserve `Secure`, `HttpOnly`, and `SameSite=Lax`. Also complete a Google sign-in in the browser and verify it reaches `/projects`; the probes do not exchange a Google account's authorization code.
