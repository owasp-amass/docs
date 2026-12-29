# :material-wrench: Troubleshooting

## See what is wrong

```bash
docker compose ps
docker compose logs --tail=100 engine assetdb
docker compose logs --tail=100 mcp classifier provider-health
python3 scripts/ai-doctor.py
```

The last checks the model, the classifier and the MCP server; it needs `--llm`.

## The database refuses the password

PostgreSQL keeps the passwords it was created with, so changing them in `.env`
later has no effect. Put the old ones back. A `database` line in
`config/config.yaml` comes before `.env`, so check the password there too.

## The database was made by another PostgreSQL

`./scripts/up` stops when `assetdb/postgres` holds the data of another
PostgreSQL version than the one this release uses, which cannot read it. Your
data is still there. Load the copy you made
[before upgrading](../upgrading.md#with-docker-compose) into a new database:

```bash
mv assetdb/postgres assetdb/postgres-old
docker compose up -d --build --wait assetdb
docker exec -i amass-assetdb psql -q -h 127.0.0.1 -U postgres assetdb \
  < ../amass-v5.sql
./scripts/up
```

If `psql` says the connection was refused, the database is still starting: run
that command again. Load the copy before `./scripts/up`, which fills the new
database with v6's own tables.

To start empty instead, run only the first and the last command.

## The build runs out of space

`no space left on device` during the build means that Docker's own disk is full,
even when your computer's is not. See what uses it:

```bash
docker system df -v
```

On Docker Desktop, raise the disk limit under **Settings → Resources**.
`docker builder prune` frees the build cache, which only means that later builds
take longer.

!!! danger "Commands that delete data"
    `docker compose down -v` and `docker volume prune` delete volumes. Use
    `./scripts/down`, which keeps them.

## `Resource is still in use` when stopping

A container still holds the network, often one from an interrupted command. This
lists them:

```bash
docker ps -a --filter network=amass-net
```

Remove it with `docker rm -f` and its name.

## An enumeration or a lens is slow

- Enumerations running together share the DNS resolvers and each data source's
  rate limit. The engine logs how:
  `docker compose logs engine | grep "shared network use"`.
- In that line, `dns_no_answer` counts the DNS questions no resolver answered
  within a second, and `dns_failed` the ones a resolver answered with an
  error. Many of the first kind mean the resolvers are slow or out of reach:
  name faster or nearer ones in the configuration's `resolvers`.
- `-read-stats` shows where a lens spends its time:
  `docker compose run --rm lens services -d example.com -read-stats`.
- `AMASS_DB_STATS=1` in `.env` logs each session's database calls when it ends.
  Start the stack again to apply it.

## The vulnerability data is missing

The first fetch takes a few minutes. A free
[NVD key](https://nvd.nist.gov/developers/request-an-api-key) in `.env`, as
`NVD_API_KEY`, makes it faster. To fetch it at once:

```bash
docker compose run --rm vuln-update
```

## Still stuck

Ask on [Discord](https://discord.gg/ANTyEDUXt5).
