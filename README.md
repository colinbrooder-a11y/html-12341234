You are auditing the state of the intake-pipeline repo (C#/.NET 10, Azure Functions, Azure SQL, Azure AI Foundry). Your job is to report what is working and what still needs fixing. Do NOT edit files, stage, commit, push, stash, switch branches, or delete anything. Use read-only git and file inspection only.

Context:
- Local repo: C:\Users\t4r45z6\intake-pipeline
- Current branch: main, which is up to date with origin/main but has many uncommitted local edits.
- A new local branch fix/smoke-tests-sql-auth was created from main and has one commit that adds the Microsoft.Data.SqlClient.Extensions.Azure package reference to src/SmokeTests/SmokeTests.csproj. Verify whether that commit exists and what it contains.
- Existing branch feature/smoke-tests (commit 93ea6d5) and feature/schema-validation-test (eb6c3e8) may hold related work. Compare them to main.
- Uncommitted: src/SmokeTests/Program.cs has a change removing the max_tokens = 1 cap from the chat check. This is an open team decision and must not be committed yet.
- Uncommitted files in main also include README.md, docs/integration-map.v1.md, docs/status-machine.md, docs/ui-design.v1.md, prompts/intake-agent.v1.md, rules/ruleset.v1.json, schema/intake-record.v1.json, several src/Data, src/Rules, src/PipelineRunner, and src/Tests files, and deletions of db/schema.sql and db/schema_mcrsft.sql. Untracked: db/schema_microsoft.sql and a stray file named "how --stat HEAD".
- Local settings: local.settings.json is gitignored and was created locally.

Please check and report:

1. Git state
   - Current branch, and all branches with their last commit and whether they're pushed to origin.
   - Every uncommitted and untracked change, grouped by whether it looks intentional, looks like a stray artifact, or needs review. Flag deleted files explicitly.
   - Whether the stray "how --stat HEAD" file is empty or has content.
   - Whether any secret-like values (keys, connection strings with passwords) appear in tracked or untracked files. Flag them without printing the values.

2. SmokeTests
   - Whether src/SmokeTests builds (dotnet build src/SmokeTests). Report warnings, especially NU1603.
   - Whether SmokeTests.csproj has the Extensions.Azure reference and which version.
   - Whether Program.cs still has any debug Console.WriteLine or other leftover debug code.
   - What the max_tokens change in Program.cs does, and whether it is the only behavior change in that file.

3. Schema and data layer
   - Whether db/schema_microsoft.sql is consistent with the schema notes (7 tables: ideas, envelopes, transcripts, idea_vectors, outbox, processed_events, ea_tech_stack) and whether it passes a basic syntax review.
   - Whether the header date is wrong and any other obvious issues.
   - Whether the pending revision-key change is reflected anywhere.

4. Schema validation tests
   - Whether src/Tests builds and tests run (dotnet test src/Tests). Report pass and fail counts.
   - Whether IntakeRecordSchemaTests references schema/intake-record.v1.json correctly after the uncommitted schema change.

5. Orchestrator and app readiness
   - Whether src/Orchestrator exists, what it contains, and whether it has a host.json at the project root.
   - Whether any Azure Functions project builds and what functions it defines. The earlier func start run found no functions because host.json was under src/Orchestrator.
   - Whether any UI or HTTP endpoint exists in the repo.
   - Whether the SQL repository layer exists and what it still needs (database user grants in db/grants-dev.sql, Function App identity).

6. Docs and handoff
   - Whether docs/integration-map.v1.md describes the five-item task order and where the repo stands against each item.
   - Whether local.settings.example.json uses names that match the handoff config names (AzureAI__Endpoint, AzureAI__ChatDeployment, AzureAI__EmbeddingDeployment, Sql__ConnectionString). Flag any mismatch.

Output format:
- A short summary at the top: what works, what's blocked, and the three most important next actions.
- Then a table per section with columns: Item, Status (Working / Partial / Broken / Unknown), Evidence (file path and line or command output), and Next step.
- End with a list of exact commands I should run to fix each blocker, in order, and mark which ones are safe (read-only or reversible) and which need my confirmation first (commits, pushes, deletions, branch switches).

Do not guess. If a check can't run, say so and why.
