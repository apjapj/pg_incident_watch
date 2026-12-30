# The pg_incident_watch alert contract

Every tool in this family announces itself on a PostgreSQL `NOTIFY` channel with a JSON payload. A
listener that wants to know about incidents from all of them should be able to write **one** parser
that routes on two fields and ignores everything it does not recognise.

This file is that agreement. It is small on purpose: a contract nobody can hold in their head is a
contract nobody will implement.

- `pg_lock_tree` implements it, since 1.1.11. See its `docs/alerting.md`, and the shipped payloads
  [below](#pg_lock_trees-payloads-as-shipped).
- `pg_bloat_cause` implements it from 0.4.0, `pg_limit_runway` from 0.5.0, `pg_config_risk` and
  `pg_query_regress` from 0.1.0, `pg_index_waste` and `pg_wal_pressure` from 0.2.0, and
  `pg_privilege_drift` from 0.1.0. All eight send the five required keys. The five escalating tools
  also send `level` and `previous_level` on `alerting`; `pg_config_risk`, `pg_index_waste` and
  `pg_privilege_drift` are binary, send `level` 1 with `previous_level` null, and never escalate.
- The other family tools send no alerts yet. `pg_migration_guard` and `pg_slow_cause` answer a
  question about one statement or plan that you hand them, and `pg_upgrade_ready` and
  `pg_corruption_scope` a check that you run when you need it, so there is nothing to watch;
  `pg_lag_cause` 0.2.0 and `pg_connection_cause` 0.1.0 have no Detect stage. A tool joins this
  list, rule 3 and the listener in the release that adds its sender.

The payload contract itself does not depend on the PostgreSQL version. The family's version floor,
PostgreSQL 14 and later, was decided in [docs/plan-history.md](docs/plan-history.md), step 2.

## Required keys

Present in **every** payload from **every** tool.

| key | type | meaning |
|---|---|---|
| `tool` | string | Which extension sent this. One of `pg_lock_tree`, `pg_bloat_cause`, `pg_limit_runway`, `pg_config_risk`, `pg_query_regress`, `pg_index_waste`, `pg_wal_pressure`, `pg_privilege_drift`. |
| `channel` | string | The channel it was sent on. Defaults to the tool's name. |
| `event` | string | `alerting` or `cleared`. See below. `escalated` is reserved and sent by no tool. |
| `subject` | string | What the alert is about, and **stable across the samples of one incident**. This is the dedup key. |
| `sampled_at` | timestamptz | When the tool formed this payload: the `NOTIFY` time, `statement_timestamp()` in `pg_lock_tree`, not the time of a stored sample. An alert is about the live state, and there is no sampled instant behind it. The name promises more than that, but it has shipped, and rule 1 forbids renaming a key. |

### `subject` is the part that is easy to get wrong

An alert is one problem noticed many times. The payload is sent again on every escalation, and a
second incident may start before the first has cleared. `subject` is what lets a listener tell those
apart, so it must be **stable for the lifetime of one problem** and **different for two problems that
merely look similar**.

- **Session-rooted** (`pg_lock_tree`): the prepared transaction's `root_object` where there is one,
  otherwise the root pid. A prepared transaction has no session to name, so the lock name is the only
  identity available and pid alone would collide with any live session. Shipped as
  `coalesce(nullif(root_object, ''), 'pid ' || root_pid)`, so a session root reads `pid 179`. This is
  the pair that has keyed `pg_lock_tree`'s alert state since 0.8, when every prepared transaction was
  `root_pid` 0 and two of them collided into one alert. `application_name` is the weaker identity: it
  is nullable, it is not part of the alert table's primary key, and unrelated blockers routinely share
  one, so adopting it would merge their alerts the same way two prepared transactions once did. A
  prepared transaction has no `application_name` at all, so it would fall through to null rather than
  collide; the collision it introduces is a different one, not the same one.
- **Table-rooted** (`pg_bloat_cause`): the schema-qualified relation name. Not the OID, because a
  listener reading a log a week later cannot resolve an OID.
- **Limit-rooted** (`pg_limit_runway`): the limit's identity, such as `sequence public.orders_id_seq`
  or `xid wraparound`. Whatever makes it nameable in a message to a human.
- **Setting-rooted** (`pg_config_risk`): `setting <name>`, such as `setting fsync`. The setting is the
  problem, so it is the identity; its value can change without becoming a different incident.
- **Statement-rooted** (`pg_query_regress`): `queryid <id>`, with ` (toplevel false)` appended for a
  nested statement, because the identity is the pair `(queryid, toplevel)`. Never the query text.
- **Index-rooted** (`pg_index_waste`): the kind of problem and the schema-qualified index name, such
  as `idle index public.orders_status_idx`. It is fixed when the alert starts and kept until it
  clears, so renaming the index does not split one incident in two.
- **WAL-rooted** (`pg_wal_pressure`): the kind of problem and what holds the WAL, such as
  `wal slot holding WAL reporting_replica` or `wal standby not consuming <application_name>`. Archive
  and checkpoint alerts have one subject each per server: `wal archive failing` and
  `wal checkpoints forced by load`.
- **Alert-numbered** (`pg_privilege_drift`): `privilege <kind> #<alert_id>`, such as
  `privilege public security definer #12`. The role and object names are the
  finding's identity, but a payload must not carry them (rule 7), so the subject carries the kind
  and the number of the stored alert, which stays the same until the alert clears. The names are in
  the `privilege_drift_alert` table, which is closed to `PUBLIC`.

A tool whose natural subject changes between samples has a modelling problem, not a formatting one,
and should say so rather than emit a subject that is subtly unstable.

### `event`

| value | meaning |
|---|---|
| `alerting` | A notification about a standing incident: the first for this subject, or a later one that is materially worse than at the last notification. |
| `cleared` | The condition is gone. Once. |

The family uses **two** event values, `alerting` and `cleared`. **Escalation is not a third event**: it
is carried by two payload fields that any escalating tool sends, `level` (the severity now) and
`previous_level` (the severity at the last notification). A consumer tells an onset from an escalation
on the same `alerting` event: `previous_level` is null at onset, and set and lower than `level` at an
escalation.

**The level's meaning is pinned here, so the tools cannot drift.** `level` is the tool's count of
notifications for this subject **after** incrementing it for this notification, read after the
increment: `1` at onset, `2` at the first escalation, `3` at the second, and so on.
`previous_level` is that number minus one, so it is null at onset and the previous `level` at each
escalation. The point of reading it after the increment is that "`notify_count`" and
`notify_count + 1` are the same number only once the increment point is fixed, and an off-by-one
here is invisible in prose. A level therefore counts how far an incident has climbed, one step per
rung, and matches a per-tool severity that rises one step at a time, as `pg_bloat_cause`'s rungs do. The
`cleared` payload carries the **last level reached** at `level`, with `previous_level` absent, so a
listener sees how far the incident got before it cleared. All eight send `level`. The escalating
five send the pair: `pg_lock_tree` from 1.2.0, `pg_bloat_cause` from 0.4.0, `pg_limit_runway` from
0.5.0, `pg_query_regress` from 0.1.0 and `pg_wal_pressure` from 0.2.0. `pg_config_risk`,
`pg_index_waste` and `pg_privilege_drift` send `level` 1 with `previous_level` null and never
escalate.

This was decided rather than assumed. A new event value would have meant every consumer writing a
branch for something the payload can already say, and the escalation rule is unchanged either way:
materially worse is measured against the **last notification**, not the last sample. `pg_lock_tree` was
the first tool to send `level` and `previous_level`, in 1.2.0; `pg_bloat_cause` 0.4.0 and
`pg_limit_runway` 0.5.0 followed.

`escalated` was in the vocabulary from the first draft. Rule 2 forbids removing a value, so it stays
defined, but **no tool sends it**, and nothing should treat its absence as a fault.

### Escalation, as `pg_lock_tree` decides it

What "materially worse" means is each tool's own definition. `pg_lock_tree`'s, as shipped, is any of
three, each compared against the high-water mark stored at the **last notification**, never against
the previous sample:

- **wider**: more sessions blocked than at the last notification;
- **deeper**: a longer chain than at the last notification;
- **longer**: the longest wait has at least **doubled** since the last notification (30s, 1m, 2m,
  4m, ...), and only when the operator set a wait threshold at all.

The previous-sample comparison is the one to avoid: a wait grows continuously, so "longer than last
time" is true on every sample and would notify every sample.

### `pg_lock_tree`'s payloads, as shipped

Onset, from `lock_tree_notify()`. An escalation sends this same shape with the same `event`, a higher
`level`, and `previous_level` set to the level it replaced:

```json
{"tool":"pg_lock_tree","subject":"pid 179","sampled_at":"2026-10-09T09:12:04.118+01:00",
 "channel":"lock_tree","event":"alerting","level":1,"previous_level":null,"root_pid":179,
 "root_object":null,"application_name":"nightly_batch","blocked_sessions":12,"max_depth":3,
 "longest_wait":"1m30s","waiting_for":"AccessShareLock on ledger"}
```

Clearing, from `lock_tree_notify_resolved()`. The `subject` is built by the same expression, so a
listener can pair it with the onset. `level` is the last level the incident reached, and
`previous_level` is absent rather than null:

```json
{"tool":"pg_lock_tree","subject":"pid 179","sampled_at":"2026-10-09T09:21:40.502+01:00",
 "event":"cleared","level":3,"channel":"lock_tree","root_pid":179,"root_object":null,
 "application_name":"nightly_batch","blocked_at_most":40,"notified_count":3}
```

The channel in both examples is `lock_tree`, which is rule 3's short name rather than an exception
to it.

`blocked_at_most` and `notified_count` are `pg_lock_tree`'s own keys: what the incident peaked at, and
how many notifications it took. Values above are illustrative; the key set and order are the shipped
ones. `waiting_for` is the lock mode and what it is on. From 1.7.0 the relation is always
schema-qualified (`AccessShareLock on public.ledger`); before that it followed the reading session's
`search_path`. It is not a stable key and is shown for a reader, not to route on.

### `pg_config_risk`'s payload, as shipped

`config_risk_notify()` sends one `alerting` per newly risky setting, and
`config_risk_notify_resolved()` sends one `cleared` when the setting is no longer risky. It is
binary in 0.1.0: `level` is 1 at onset and the cleared payload carries that same level;
`previous_level` is present and null on `alerting` and omitted on `cleared`, because there is no
escalation.

```json
{"tool":"pg_config_risk","subject":"setting fsync","sampled_at":"2026-10-26T10:00:00.000+01:00",
 "channel":"config_risk","event":"alerting","level":1,"previous_level":null,
 "setting":"fsync","value":"off","source":"configuration file","risk_level":"corruption"}
```

`setting`, `value`, `source` and `risk_level` are its own keys. `source` is the `pg_settings.source`
value, and `value` is the setting's current value; neither is text from a configuration file. The
cleared payload carries `setting`, `value`, `source` and `risk_level`, and omits `previous_level`.

### `pg_query_regress`'s payload, as shipped

`query_regress_notify()` sends one `alerting` when a statement regresses, and again when its added
total time has at least doubled since the last notification; `query_regress_notify_resolved()`
sends one `cleared` when the regression is gone. `level` is 1 at onset and rises by one on each
escalation, with `previous_level` null at onset. `sampled_at` is the time of the `NOTIFY`, not of the
stored snapshot.

```json
{"tool":"pg_query_regress","channel":"query_regress","event":"alerting",
 "subject":"queryid 4242424242424242","sampled_at":"2026-12-14T10:00:00.000+00:00",
 "level":1,"previous_level":null,"queryid":4242424242424242,"toplevel":true,
 "added_total_ms":15234.5,"baseline_mean_ms":2.1,"current_mean_ms":6.8,"calls":3240,
 "hint":"mean execution time rose while rows per call stayed flat; the plan or data may have changed"}
```

`queryid`, `toplevel`, `added_total_ms`, `baseline_mean_ms`, `current_mean_ms`, `calls` and `hint`
are its own keys. Neither event carries query text, a user id or a connection string. The cleared
payload carries the last level reached and the last stored values, and omits `previous_level`.

### `pg_index_waste`'s payload, as shipped

`index_waste_notify()` sends one `alerting` per new invalid index, new exact duplicate, or index whose
scans stopped for a whole window (30 days by default), read from the latest stored sample.
`index_waste_notify_resolved()` sends one `cleared` when a later sample shows the problem is over.
Binary, like `pg_config_risk`: `level` is 1, and `previous_level` is null on `alerting` and absent on
`cleared`.

```json
{"tool":"pg_index_waste","channel":"index_waste","event":"alerting","subject":"idle index public.orders_status_idx",
 "sampled_at":"2026-12-28T13:00:02.418+00:00","level":1,"previous_level":null,"alert":"scans stopped",
 "schema_name":"public","table_name":"orders","index_name":"orders_status_idx","index_bytes":44040192,
 "idx_scan":1830,"duplicate_of":null,"still_since":"2026-11-20T13:00:00+00:00",
 "sample_time":"2026-12-28T13:00:00+00:00"}
```

`alert`, `schema_name`, `table_name`, `index_name`, `index_bytes`, `idx_scan`, `duplicate_of`,
`still_since` and `sample_time` are its own keys; `sample_time` is the stored sample the alert was
read from. The cleared payload carries `alert`, the three names, a `reason` and `sample_time`. No
query text and no index definition are sent.

### `pg_wal_pressure`'s payload, as shipped

`wal_pressure_notify()` sends `alerting` for a slot that retains at least 1 GiB, a standby whose flush
lag is at least 30 seconds, a failing archiver, and a checkpoint window forced by load, read from the
latest stored sample on the primary. The slot and standby alerts escalate each time the value has at
least doubled since the last notification; the other two are binary. `wal_pressure_notify_resolved()`
sends one `cleared` when the problem is over, at half the onset value for the two that escalate.

```json
{"tool":"pg_wal_pressure","channel":"wal_pressure","event":"alerting","subject":"wal slot holding WAL reporting_replica",
 "sampled_at":"2026-12-28T14:02:00.418+00:00","level":2,"previous_level":1,"alert":"slot holding WAL",
 "object":"reporting_replica","retained_bytes":3221225472,"flush_lag_seconds":null,"slot_type":"physical",
 "active":false,"wal_status":"extended","ready_files":null,"last_failed_time":null,"last_archived_time":null,
 "checkpoints_requested":null,"checkpoints_timed":null,"sample_time":"2026-12-28T14:02:00+00:00"}
```

Every key after `previous_level` is its own. Each alert fills only its own fields and leaves the
others null. The cleared payload carries `alert`, `object`, `peak_value`, `first_seen`, a `reason`
and `sample_time`. No query text, host, connection string or client address is sent.

### `pg_privilege_drift`'s payload, as shipped

`privilege_drift_notify()` sends one `alerting` per new finding that is certain and not marked as
accepted; findings that are only for review, and rows it could not establish, stay in its history
and do not alert. `privilege_drift_notify_resolved()` sends one `cleared` when the finding is gone
or has been accepted. Binary: `level` is 1, and `previous_level` is null on `alerting` and absent on
`cleared`.

```json
{"tool":"pg_privilege_drift","channel":"privilege_drift","event":"alerting",
 "subject":"privilege public security definer #12",
 "sampled_at":"2026-12-29T10:00:00.000+00:00","level":1,"previous_level":null,
 "kind":"public security definer","certainty":"certain","alert_id":12,
 "read":"privilege_drift_alert"}
```

`kind`, `certainty`, `alert_id` and `read` are its own keys; `read` names the table that holds the
role and object names. The cleared payload carries `kind`, `certainty`, `alert_id` and `cleared_by`
(`gone` or `accepted`). No role name, object name, credential, hash or query text is sent.

## Optional keys

| key | meaning |
|---|---|
| `summary` | One human sentence. Deliberately optional: it is the only key that needs translation, and a tool with no sensible sentence should omit it rather than emit a placeholder. |

## Rules

1. **Keys are only ever added, never removed or renamed.** A consumer must ignore keys it does not
   recognise. This is `pg_lock_tree`'s existing rule and it is the whole reason adding `tool` is not
   a breaking change.
2. **Values are only ever added within a key.** `event` gains vocabulary; it does not lose any.
3. **One channel per tool**, named for the tool's short name, so a listener can `LISTEN` to exactly
   what it routes: `lock_tree`, `bloat_cause`, `limit_runway`, `config_risk`, `query_regress`, `index_waste`, `wal_pressure`, `privilege_drift`. The
   short name rather than the full one because `pg_lock_tree` shipped as `lock_tree` and renaming a channel that
   listeners already use moves them off it silently, which is not a failure anyone would notice.
   A shared `incident_watch` channel was considered and rejected: it would mean every consumer parses
   every payload to route it, which is the problem `tool` exists to solve.
   A listener should route on `tool`, which is correct whichever channel a tool sends on.
4. **Payloads stay small.** PostgreSQL **refuses** an oversized `NOTIFY`; it never truncates. Measured
   on PostgreSQL 14, 18.6 and 19rc1: a 7999-byte payload is sent, and 8000 bytes or more is refused
   with `payload string too long`. The channel name's length makes no difference, because the limit
   applies to the payload alone. In a PL/pgSQL sender the error aborts the send, so the caller sees an
   error rather than a quiet omission. Treat 7999 bytes as a hard ceiling, not a target. No unbounded
   arrays: a count and one example, not the list.
5. **No query text and no credentials in a payload.** A channel is readable by any role that can
   `LISTEN`, and payloads end up in pagers and chat logs. Name the statement by a lock or relation
   name, or by its `query_id` as far as rule 7 allows, and let the reader look up the text with the
   privileges they have.
6. **Deduplication is the sender's job, not the listener's.** A listener that receives three
   `alerting` messages for one subject has received a bug, and the right response is to report it.
7. **A payload carries only what any connecting role can already read.** PostgreSQL lets every role
   that can connect to the database `LISTEN` on any channel, so grants on a tool's tables do not
   protect what its payloads say. A payload may carry only what such a role can already read from
   the catalogs and the statistics views. Anything gated stays out: query text, values from
   `pg_authid`, columns restricted to `pg_read_all_stats` or `pg_monitor`, other users' session
   state and timings, and values of objects the role has no privilege on. Name the object and the
   kind of problem, and leave the details to the reader function, which runs with the caller's
   rights.

### Where shipped payloads do not meet rule 7 yet

Rule 7 was written after these tools first sent alerts, and the December 2026 releases kept their
payloads as they were: `pg_lock_tree` 1.7.0, `pg_bloat_cause` 0.8.0, `pg_limit_runway` 0.8.0,
`pg_query_regress` 0.2.0 and `pg_wal_pressure` 0.2.0 still send the fields below. Each item is small,
and each is due to be trimmed in a later release of its tool.

- `pg_bloat_cause`: `cause_detail` gives the holding session's state and how long it has held its
  transaction or lock, which `pg_stat_activity` hides from roles without the right to see that
  session.
- `pg_lock_tree`: `longest_wait` gives wait timing that `pg_stat_activity` hides in the same way.
  The other fields are visible through `pg_stat_activity`, `pg_locks` and `pg_blocking_pids()`.
- `pg_limit_runway`: for a sequence, how close it is to its maximum and when it runs out, which
  `pg_sequences` hides from roles without privilege on that sequence.
- `pg_query_regress`: the `queryid` of another user's statement, which `pg_stat_statements` hides
  from roles that may not see that user's statements.
- `pg_wal_pressure`: `flush_lag_seconds`, which `pg_stat_replication` hides from roles without
  `pg_read_all_stats`, and `ready_files`, which is counted with `pg_ls_archive_statusdir()` and so
  needs `pg_monitor`. The slot, archiver and checkpoint fields are readable by any role.

- `pg_privilege_drift`: the `kind` of an `md5 credential` alert says that some role still has an
  MD5 password, which is read from `pg_authid` and only a superuser can see; one alert per role
  also tells how many. The payload names no role.

`pg_config_risk`'s payloads meet the rule: every setting it reports is readable in `pg_settings` by
any role. So do `pg_index_waste`'s: index names and validity come from the catalogs, and scan counts
and sizes from `pg_stat_user_indexes` and `pg_relation_size()`, which any role can read.

## Adding a tool

Copy the five required keys. Send `alerting` once and `cleared` once per subject. If the tool has a
materially-worse threshold, send `level` and `previous_level` on the `alerting` event and say what
"materially worse" is in its own documentation. Write its tests to assert the required keys are
present, which is the check that keeps the family a family.

Before a tool sends its first alert, compare each payload field with what a role with no grants can
read (rule 7), and say in the tool's own documentation what its payloads show.