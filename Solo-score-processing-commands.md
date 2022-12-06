This is a collection of commands which are used for manually importing, migrating and processing scores across MySQL, Redis and Elasticsearch.

## Import high scores from `osu_scores_high` to `solo_scores`

This will run over all scores for the specified ruleset and insert any missing rows into `solo_scores`, `solo_scores_performance`, `solo_scores_legacy_id_map`.

- Does **not** queue imported scores for elasticsearch indexing (this needs to be performed manually as a follow-up step).
- Skips over any already-present scores, based on `legacy_id_map` entries.
- Runs as fast as possible but rate limits to avoid replication slave latency (based on `slave_latency` in `osu_counts`, as reported by `web-10`)

```sh
docker run \
--network="host" --rm -it \
-e DB_HOST=db \
-e DB_USER=next \
pppy/osu-queue-score-pump:latest-dev queue import-high-scores -r0
```