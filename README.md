Read-only compatibility check. Do NOT edit, stage, commit, run SQL, or connect to any database. Only read files and search the repo.

Repo: C:\Users\t4r45z6\intake-pipeline

Files to compare:
- Applied schema (source of truth): db/schema_mcrsft.sql
- Migration draft (not yet run): notes/migration-0002-draft.sql

The draft is meant to change the applied schema so that:
- ideas uses composite primary key (idea_id, created_at), where created_at is the version open time
- closed_at is added (NULL = current version)
- revised_from and its index and foreign key are dropped
- a filtered unique index allows only one open version per idea_id
- envelopes, transcripts, idea_vectors, and outbox reference ideas(idea_id, created_at) instead of ideas(idea_id)

Check each of the following and report results:

1. OBJECT NAMES
   - For every ALTER, DROP, CREATE INDEX, and FOREIGN KEY statement in the draft, confirm the table, column, index, and constraint it names exists in db/schema_mcrsft.sql, with the same spelling.
   - List any name in the draft that doesn't exist in the applied schema.
   - Replace the <placeholder> constraint names with the names the applied schema would produce. If the applied file doesn't name them explicitly, say so: SQL Server generates names like PK__ideas__<hash>, so the migration must look them up first.

2. DROP ORDER
   - Confirm the draft drops foreign keys before dropping the primary key they reference, and drops the revised_from foreign key and index before dropping the column.
   - Flag any statement that would fail at runtime because of that order.

3. CHILD TABLES
   - Find every table in db/schema_mcrsft.sql with a column or foreign key that references ideas. List table, column, and constraint.
   - Confirm the draft covers all of them. Flag any table missing from the draft, especially outbox if it has a foreign key to ideas, and processed_events, ea_tech_stack, or any other table that may reference ideas.
   - Check whether the child tables' primary keys currently include idea_id alone. The draft would need them changed to include idea_created_at too. Flag any that the draft doesn't address.

4. DATA ASSUMPTIONS
   - The draft assumes new rows get closed_at NULL and created_at is the version key. Check the applied schema's DEFAULT for created_at and whether closed_at already exists anywhere.
   - Note any CHECK constraints that would conflict with closed_at or the composite key.

5. CODE THAT DEPENDS ON THE OLD SHAPE
   - Search src/ for references to revised_from, RevisedFrom, and the ideas table's primary key assumption (single-column idea_id lookups).
   - Search src/Data/ for SQL or repository methods that look up ideas by idea_id alone, since those would become ambiguous after the change.
   - List file and line for each match.

6. SMOKE TEST
   - src/SmokeTests/Program.cs lists the expected table names. Confirm the draft doesn't rename or drop any table that the smoke test expects.

Output format:
- Summary: "Compatible", "Compatible with changes", or "Not compatible", with the reason in 2 lines.
- Then one section per item above. For each problem, give the draft line number, what's wrong, and the fix.
- End with a numbered list of questions I need to answer before running anything. Don't guess at answers.
