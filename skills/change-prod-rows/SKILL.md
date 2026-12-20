---
name: change-prod-rows
description: Change specific rows in a prod database, such as a one-off fix to a frozen plan, without putting prod data in a repo. The change is SQL kept outside the repo, dry-run in a transaction that rolls back, approved by the maintainer, then applied in one transaction. Use when a fix names prod rows by id or sets prod values, instead of writing a migration, a test, or a script in a repo.
---

# Change Prod Rows

Every repo is public, and git keeps every line ever pushed. A migration, test, or script that names a prod row or holds
a prod figure publishes it. So a change to specific prod rows never goes in a repo.

A migration changes the schema, or changes data by a rule that holds on any database. If the change needs a list of
rows, ids, or values from prod, use this skill instead.

## Steps

1. **Write the change outside the repo.** Put the SQL or script, its dry runs and their output in a git-ignored
   scratch folder, `.scratch/<task>/` in the checkout. Next to each row id and value, write the reason for the
   change. Delete the folder once the task is done. A script worth keeping goes under the repo's `scripts/`, with no
   prod ids or figures, once the maintainer agrees to it.
2. **Dry-run it.** Run it in a transaction that ends in `ROLLBACK`. Run it against a restore-drill copy, or
   against prod with a read-only role. Show the before and the after of each row.
3. **Get approval.** The maintainer approves the exact SQL and the dry-run output. Get this approval for each change.
   An approval for one change does not cover the next.
4. **Take a fresh backup.**
5. **Apply it.** The maintainer runs it. An agent runs it only if the maintainer authorizes that agent for that one change.
   Run the whole change in one transaction.
6. **Record it by kind and count only.** In the PR or issue that needed the change, write what changed in words, such
   as "moved 2 positions' remaining hours to their areas". Never write the ids, names, or figures.
7. **Keep the code consistent with a rule, not a list.** If the repo's code must stay consistent with the change,
   the code checks a rule that holds on any database. It never holds a list of the changed ids.

## Frozen plans

`cyc-seattle/platform`'s frozen-plans triggers block every change to a frozen plan's rows. The Directus API
recalculates the plan or refuses the change. To change frozen-plan rows without a recalculation, use a SQL session on
prod Postgres. Switch the triggers off and on again inside the transaction, so they are never off outside it:

```sql
BEGIN;
ALTER TABLE <table> DISABLE TRIGGER USER;
UPDATE <table> SET ... WHERE id IN (...);
ALTER TABLE <table> ENABLE TRIGGER USER;
COMMIT;
```

Do the dry run (step 2) the same way, with `ROLLBACK` in place of `COMMIT`.

In `cyc-seattle/platform`, [`docs/ops.md`](https://cyc-seattle.github.io/platform/ops/) shows how to run it from the prod
Directus pod.

## Rules

- Never put a prod row id, name, contact detail, or figure in a migration, a test, a fixture, a commit, a PR, or an issue.
- Never change prod rows without the maintainer's approval of the exact SQL.
- Never leave triggers off outside the transaction that switched them off.
- A test for code near the change builds its own rows, with made-up ids and figures.
