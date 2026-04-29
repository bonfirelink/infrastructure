# funkwhale role

Deploys a [Funkwhale](https://funkwhale.audio) pod via Docker Compose,
fronted by the host's nginx (managed by `roles/nginx`). Audio is stored
on an S3-compatible object store — Storj's hosted gateway by default —
and streamed directly to clients via signed URLs, so the VPS doesn't
sit in the audio path.

## What this role does

1. Creates a `funkwhale` system user and `/srv/funkwhale` layout.
2. Renders Funkwhale's `.env` (mode `0600`) and `docker-compose.yml`.
3. Pulls images, runs migrations, brings the stack up.
4. Drops an nginx vhost for the public hostname (TLS + websockets +
   large uploads).
The role does **not** install Docker, nginx or Let's Encrypt — those
come from `roles/docker`, `roles/nginx` and `roles/certbot`. See
`playbooks/funkwhale.yml` for the wiring.

One optional add-on lives in a follow-up PR:

- **Nightly pg_dump backups to S3** — added by `feat/funkwhale-backup`.

## Bot protection (Anubis)

Set `funkwhale_with_anubis: true` to drop
[Anubis](https://anubis.techaro.lol) in front of the `front`
container. The role copies the upstream Funkwhale `botPolicy.yaml`
into `/srv/funkwhale/`, which bypasses `/api`, `/federation`,
`/rest`, `/.well-known`, `/media` and `/staticfiles` so Subsonic
clients, federating pods and ActivityPub well-knowns are not
challenged.

When enabled the host nginx still proxies to
`{{ funkwhale_api_ip }}:{{ funkwhale_api_port }}` — Anubis takes
that port instead of the front container, and forwards to
`http://front:8080` internally.

## Required variables (override via vault)

| variable | purpose |
| --- | --- |
| `funkwhale_django_secret_key` | Django secret. Generate with `openssl rand -base64 45`. |
| `funkwhale_db_password` | PostgreSQL password for the in-stack `postgres` container. |
| `funkwhale_aws_access_key_id` | Storj S3 gateway access key. |
| `funkwhale_aws_secret_access_key` | Storj S3 gateway secret key. |
| `funkwhale_aws_storage_bucket_name` | Bucket name (e.g. `bonfire-funkwhale`). |
| `funkwhale_email_config` | SMTP URL — `smtp+tls://user:pass@host:587`. |

The role's `assert.yml` will fail loudly if you leave the placeholder
`CHANGE_ME_via_ansible_vault` values in place.

## Common knobs (see `defaults/main.yml` for the full list)

| variable | default | notes |
| --- | --- | --- |
| `funkwhale_version` | `2.0.1` | Image tag. |
| `funkwhale_hostname` | `music.bonfire.link` | Public FQDN. Cannot be changed safely after launch. |
| `funkwhale_nginx_max_body_size` | `5G` | Upload ceiling. 4h FLAC/WAV fits comfortably. |
| `funkwhale_registration_enabled` | `true` | Public sign-ups. |
| `funkwhale_email_verification_enforce` | `true` | Highly recommended; needs working SMTP. |
| `funkwhale_storage_backend` | `s3` | `local` to skip object storage. |
| `funkwhale_aws_s3_endpoint_url` | `https://gateway.storjshare.io` | Storj global gateway. |
| `funkwhale_proxy_media` | `false` | Direct streaming from Storj. |
| `funkwhale_aws_querystring_auth` | `true` | Sign URLs (paired with `proxy_media=false`). |
| `funkwhale_with_anubis` | `false` | Set to `true` to enable bot challenge. |
| `funkwhale_anubis_difficulty` | `4` | PoW difficulty. |

## Storj setup checklist

1. Create a Storj project and a bucket (e.g. `bonfire-funkwhale`).
2. Create an **access grant** scoped to that bucket, then in the
   Storj console choose "Generate S3 credentials" — that gives you
   the `AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY` and endpoint URL
   to vault.
3. Because `PROXY_MEDIA=false` + `AWS_QUERYSTRING_AUTH=true` already
   produces signed, time-limited URLs, **the bucket itself can stay
   private** — no public-read policy needed.
4. (Optional) For backups, either reuse the same bucket (under
   `backups/postgres/<host>/`) or create a separate bucket and set
   `funkwhale_backup_bucket`.

## First-run admin tasks

After the playbook completes, create the superuser interactively from
the host:

```sh
cd /srv/funkwhale
sudo -u funkwhale docker compose run --rm api funkwhale-manage fw users create --superuser
```

Then log in at `https://music.bonfire.link/`, open the admin section,
and configure: instance name/short description, default upload quota
(per user, MB), allowed registration policy, and federation
preferences.

## Operational notes

- The `front` container is bound to `127.0.0.1:5000` (or to Anubis
  when `funkwhale_with_anubis=true`). Nothing Funkwhale-related is
  exposed publicly except via nginx on 443.
- Restart the stack with `docker compose restart` from
  `/srv/funkwhale`. Re-running the playbook is idempotent and will
  re-render configs + recreate containers if any template changed.
