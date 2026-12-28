# How the family was planned and built

The dated record from the first months of the family: the audit of what the umbrella promised
against what the first tool did, and the build steps in the order they were taken. It is kept as it
was written, so counts and versions in it are those of the day. The current state is in the
[README](../README.md).

## Where the overview and pg_lock_tree disagree

A dated audit, first run on 2026-10-08 and re-checked on 2026-10-12. These are the gaps between what
the umbrella promises and what the one shipping tool does. Each item carries its status: **Open** means
it still holds, **Resolved** means it no longer does. pg_lock_tree is not changed by this document.

1. **Resolved on 2026-10-12.** ~~There is no `tool` field yet.~~ `pg_lock_tree` has emitted `tool`,
   `subject` and `sampled_at` since 1.1.11, under its additive-keys rule. Nothing is outstanding.
2. **Resolved.** ~~`event` values are not yet shared.~~ The family uses two values, `alerting` and
   `cleared`, fixed in [ALERTS.md](../ALERTS.md). Escalation is carried by two payload fields, `level`
   and `previous_level`, on the `alerting` event, not a third event value; `pg_lock_tree` sends them
   in 1.2.0. `escalated` stays in the vocabulary (rule 2) and is sent by no tool.
3. **Open.** **"PostgreSQL 14 and later" outlives PG 14's support.** PG 14 reached end of life on
   2026-11-12 (`pg_lock_tree/CONTRIBUTING.md`, "The matrix"). Decided on 2026-10-09: all three tools
   keep 14 as their floor anyway, so they stay useful to PG 14 users after that date. See next step 2.
4. **Open.** **"Installs with `CREATE EXTENSION`" needs the files on the server first.**
   `pg_lock_tree` is `trusted = false` and installs via `make install`; RDS and Aurora are explicitly
   not promised (`docs/reference.md`, "Also not a promise"). The overview should say so in the same
   paragraph.
5. **Resolved on 2026-10-12.** ~~"See each tool's INSTALL.md" is only true for pg_lock_tree.~~ All
   three tools now ship an INSTALL.md.

## Next steps

In order. The first three are decisions the other two tools are blocked on; the rest can run in
parallel with their builds.

### 1. Write the shared alert contract ~~(`ALERTS.md` in this directory)~~ **Done**

The one thing that makes three extensions a family rather than three repos. Decide and write down:

- **Required keys**, present in every payload from every tool: `tool`, `channel`, `event`, `subject`
  (what the alert is about, stable across samples: a root's `application_name`, a table's
  qualified name, a limit's identity), `summary` (one human sentence), and `sampled_at`.
- **The `event` vocabulary**: two values, `alerting` and `cleared`. Escalation is not a third event;
  it is the payload fields `level` and `previous_level` on an `alerting`, so a consumer tells an onset
  from an escalation without a new event name.
- **Tool-specific keys** stay allowed and stay additive-only, under pg_lock_tree's existing rule that
  a consumer must ignore keys it does not recognise.
- **Channels**: one per tool (`lock_tree`, `bloat_cause`, `limit_runway`) as today, or one shared
  `incident_watch` channel. Recommendation: keep one per tool, default name equal to `tool`, so a
  listener can `LISTEN` to exactly what it routes and pg_lock_tree needs no channel change.
- **Size**: stay well under the 8000-byte NOTIFY limit; no unbounded arrays in payloads.
- **De-duplication rules**: onset once, escalate on a materially-worse edge compared against the
  value at the last notification (not the last sample), clear once. This is pg_lock_tree's
  `lock_tree_alert` design (`docs/alerting.md`) written as the family rule, so each tool defines
  only what "materially worse" means for it.

### 2. ~~Decide the version floor~~ **Done**

Decided on 2026-10-09: **PostgreSQL 14 and later**, for all three tools, so they stay useful to PG 14 users past
its end of life. PostgreSQL 14 reached upstream end of life on 2026-11-12, and the floor stays at 14.

Anything newer than 14 is a per-feature check that degrades with a stated message, never a floor.
For example `pg_stat_user_tables.n_tup_newpage_upd` exists only on 16 and later, so on 14 and 15
pg_bloat_cause's HOT-update finding cannot use it and must say so in the finding rather than guess.

### 3. ~~Fix the shared conventions~~ **Done: [CONTRIBUTING.md](../CONTRIBUTING.md#shared-conventions)**

The conventions are written once, there, and the three tools follow them.

### 4. ~~Share the test matrix~~ **Done: the family stack**

`stacks/family.toml` is the first concrete stack: the extensions, their pinned refs, the
`postgres` database (pg_cron can only be created there), and the cross-tool contract.
`scripts/coexist.sh` installs them into one database, runs every suite, and asserts that each
sender carries `level` and `previous_level` on `alerting` with its own default channel.

The first run found a real defect: `limit_runway_sequences()` required `SELECT` on a sequence but
not `USAGE` on its schema, so `cron.jobid_seq` raised instead of being marked unreadable. Fixed in
0.5.1. The stack runs on 14 to 19: 19 joined once PostgreSQL 19.0 was released. Any later stack
should use this manifest format rather than invent a second one.

### 5. ~~Add `tool` to pg_lock_tree~~ **Done: pg_lock_tree 1.1.11**

`pg_lock_tree` 1.1.11 added `tool`, `subject` and `sampled_at` to both payloads, with the payload
validated against the contract by its alert test in `pg_lock_tree`.

### 6. ~~Ship a reference listener~~ **Done: [`scripts/listen.sh`](../scripts/listen.sh)**

`LISTEN`s on every contract channel in one session and prints the payloads, routing on `tool`. A `psql`
loop rather than `listen.py`, for one reason: `psql` ships with every PostgreSQL installation, so
this runs anywhere without a driver. It proves the shared format works and is the thing a rota
copies. It stays an example, not a component: paging is still the deployment's job, and the script
opens no port and sends nothing anywhere.

The obvious way to write this does not work, which is worth recording because the failure is silent.
psql's `NOTIFY_PAYLOAD` variable is the documented way to read a notification's payload, and psql
populates it only when it is reading commands from a terminal. In a script it stays unset, the
listener runs, connects, and prints nothing at all, with no error anywhere. Verified on 18.6 both
with `-f` and on stdin. In a script psql instead prints its own message, and the script slices the
payload between two fixed literals in it. For a long-running listener, `psycopg2` blocks on the
socket and has no polling interval at all; that variant is not shipped because it needs a driver.

### 7. Release the overview

Update this page once 1 to 3 are decided: correct the version line, add the
`make install` caveat, and link each tool's INSTALL.md as they appear.

### 8. Make the family public, starting with pg_lock_tree

The repositories are public, every current release is tagged and on PGXN, and `main` is protected
by a pull-request rule. The `SECURITY.md` files point at GitHub's private vulnerability reporting,
which is enabled on every repository of the family.
