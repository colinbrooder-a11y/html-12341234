Read-only audit for deployment planning. Do NOT edit, stage, commit, push, stash, switch branches, delete, or run deploy commands. Use only read-only git and file inspection. If a check can't run, say so.

Repo: C:\Users\t4r45z6\intake-pipeline
Branch I'm on: fix/smoke-tests-sql-auth (based on main). Last commit: 014a26d.

Report the following, in this order, as a single block I can paste back:

1. GIT
   - `git branch --show-current`, `git --no-pager log --oneline -5`, `git --no-pager log --oneline origin/main -5`
   - `git status --short` (full list)
   - `git --no-pager diff --stat` and `git --no-pager diff --cached --stat`
   - Whether fix/smoke-tests-sql-auth is pushed and whether origin has it: `git branch -vv` and `git ls-remote --heads origin fix/smoke-tests-sql-auth`
   - Whether there's an open PR for it: `gh pr list --head fix/smoke-tests-sql-auth` and `gh pr list --state open`

2. DEPLOYMENT PIPELINE
   - List .github/workflows/ and show the trigger section (on:) and main job steps of ci.yml and deploy-api.yml. Don't print secrets.
   - Whether deploy-api.yml references a Function App name, resource group, or health URL, and what it is.
   - Whether any workflow references Terraform or a separate infra repo.

3. ORCHESTRATOR (src/Orchestrator)
   - Full file list.
   - Location of host.json, local.settings.json (if present), and Orchestrator.csproj.
   - Every function defined (grep for [Function( ) with its route and trigger type).
   - Whether it builds: `dotnet build src/Orchestrator` (report errors and warnings count).
   - Whether it has any SQL, Foundry/OpenAI, or Key Vault code, and whether it's stubbed.

4. DATA LAYER
   - Files in src/Data. For each one, say whether it's an interface, a filesystem stub, or a SQL implementation.
   - Whether any file references Microsoft.Data.SqlClient in actual code, not just csproj.
   - Whether db/grants-dev.sql exists and what it contains (names only; no secrets).

5. JUDGMENT CHECK AND LLM CLIENT
   - Search src/ and prompts/ for "gpt-5.4-mini", "AzureAI", "ChatClient", "citation", "judgment". List files and whether they're implemented or placeholder.

6. CONFIG
   - local.settings.example.json keys (names only).
   - Whether any setting values are hard-coded in .cs files (search for "ais-westus", "sql-westus", "https://").
   - Whether .gitignore covers local.settings.json.

7. TESTS
   - `dotnet test src/Tests` (pass/fail counts).
   - `dotnet build src/SmokeTests` (warnings).

8. UNTRACKED AND STRAY FILES
   - Contents size and first 3 lines of the file named "how --stat HEAD", and whether it's empty.
   - Whether db/schema_microsoft.sql and host.json are untracked.

Output format:
- A summary of at most 10 lines at the top.
- Then the eight sections above, each with a short bullet list.
- End with the exact output of these commands, copied verbatim: git status --short, git branch -vv, gh pr list --head fix/smoke-tests-sql-auth.
