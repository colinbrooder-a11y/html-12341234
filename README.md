# scripts\demo.ps1
# Run from anywhere: powershell -ExecutionPolicy Bypass -File scripts\demo.ps1
param(
    [string]$DevHealthUrl = "https://<dev-host>/api/health",
    [string]$LocalBase    = "http://localhost:7071"
)

$ErrorActionPreference = "Stop"
$repoRoot = Split-Path -Parent $PSScriptRoot
Set-Location $repoRoot

function Step($title) {
    Write-Host ""
    Write-Host "=== $title ===" -ForegroundColor Cyan
}

Step "1. Dev health check"
Invoke-RestMethod -Uri $DevHealthUrl | ConvertTo-Json

Step "2. Smoke tests against dev"
dotnet test src\SmokeTests\SmokeTests.csproj --logger "console;verbosity=normal"
if ($LASTEXITCODE -ne 0) { throw "Smoke tests failed" }

Step "3. Citation check unit tests"
dotnet test src\Tests\Tests.csproj --filter "FullyQualifiedName~JudgmentCheckClientTests" --logger "console;verbosity=normal"
if ($LASTEXITCODE -ne 0) { throw "Unit tests failed" }

Step "4. Live judgment call against dev model"
$settings = Get-Content src\Orchestrator\local.settings.json -Raw | ConvertFrom-Json
$env:AzureAI__Endpoint = $settings.Values.'AzureAI__Endpoint'
$env:RUN_LIVE_AI = "1"
dotnet test src\Tests\Tests.csproj --filter "FullyQualifiedName~JudgmentCheckLiveTests" --logger "console;verbosity=detailed"
Remove-Item Env:RUN_LIVE_AI

Step "5. Local submit"
try {
    Invoke-RestMethod -Uri "$LocalBase/api/health" | Out-Null
} catch {
    throw "Local Function App is not running. Start it in another window with: cd src\Orchestrator; func start --dotnet-isolated"
}
$body = @{ Message = "We will use an AI assistant to summarize vendor invoices for accounts payable staff. Staff review every summary before posting." } | ConvertTo-Json
Invoke-RestMethod -Method Post -Uri "$LocalBase/api/ideas" -ContentType "application/json" -Body $body | ConvertTo-Json

Write-Host ""
Write-Host "Demo run complete." -ForegroundColor Green
