Read-only inventory for a minimal demo front end. Do NOT edit, stage, commit, push, stash, switch branches, delete, or deploy. Use only read-only git and file inspection, plus local HTTP GET requests to localhost. If a check can't run, say so.

Repo: C:\Users\t4r45z6\intake-pipeline
Branch: fix/smoke-tests-sql-auth (last commit 014a26d).
Local Functions host (if running): http://localhost:7071

Goal: a stripped-down front end that shows the backend ("the brain") works. Manager has approved this. I need to know exactly what the backend can do today so I can decide what the front end can show.

1. WHAT WORKS NOW (run and report)
   - Is the Functions host running? If so, GET http://localhost:7071/api/health and report the status code and body.
   - Is Azurite reachable on port 10000? (Test-NetConnection 127.0.0.1 -Port 10000)
   - `dotnet build src/Orchestrator` and `dotnet build src/SmokeTests`: report error and warning counts.
   - `dotnet test src/Tests`: report pass and fail counts.
   - `dotnet run --project src/SmokeTests`: report the four check results, verbatim.

2. ENDPOINTS
   - List every HTTP-triggered function in src/Orchestrator: function name, route, method, and auth level.
   - For each, say whether it does real work or is a stub, and quote the relevant line.
   - Confirm /api/health is anonymous and calls nothing else.

3. WHAT THE BACKEND CAN ACCEPT AND RETURN
   - Does any endpoint accept a JSON body? If yes, show the expected fields. Tom's rule: chat text goes in a JSON field named "message".
   - Does any code call gpt-5.4-mini or text-embedding-3-small? List file and line, and whether it's implemented.

4. FRONT END (what already exists)
   - Search the repo for .html, .css, .js, .tsx, or any Static Web App config (staticwebapp.config.json). List any found.
   - Read docs/ui-design.v1.md and summarize the screens it defines in 5 bullets or fewer. Note any screen that is marked as the first or minimal version.
   - Is there any front-end folder or project? If none, say so.

5. DATA BEHAVIOR
   - Do any repository implementations (src/Data) read or write real data, or only use filesystem stubs? Say which, and the storage path they use.
   - Does the schema in db/schema_microsoft.sql get used by any code path today?

6. GAPS FOR A MINIMAL DEMO
   - Based on the above, list the smallest set of changes needed for a page that (a) shows backend health and (b) submits one idea and shows a result. Mark each as: exists, needs small change, or needs new code.

Output format:
- Summary, 5 lines max, saying what works right now.
- Then the six sections above, each as a short bullet list.
- End with the exact outputs of: curl or Invoke-WebRequest to http://localhost:7071/api/health, and dotnet run --project src/SmokeTests.
