// Copy the using lines and namespace from JudgmentCheckClientTests.cs.
using Domain;
using Llm;
using Xunit;

namespace Tests;

public class JudgmentCheckLiveTests
{
    // Same root as JudgmentCheckClientTests.cs. Replace this line with its definition.
    private static readonly string Root = Path.GetFullPath(Path.Combine(AppContext.BaseDirectory, "..", "..", "..", "..", ".."));

    [Fact]
    public async Task LiveJudgmentCall_PrintsFlags()
    {
        // Skipped unless RUN_LIVE_AI=1, so CI never calls Azure.
        if (Environment.GetEnvironmentVariable("RUN_LIVE_AI") != "1")
            return;

        var endpoint = Environment.GetEnvironmentVariable("AzureAI__Endpoint")
            ?? throw new InvalidOperationException("Set AzureAI__Endpoint first.");
        var deployment = Environment.GetEnvironmentVariable("AzureAI__ChatDeployment") ?? "gpt-5.4-mini";

        var ruleset = Ruleset.LoadFromFile(Path.Combine(Root, "rules", "ruleset.v1.json"));
        var client = new JudgmentCheckClient(
            endpoint,
            deployment,
            apiKey: null,
            promptPath: Path.Combine(Root, "prompts", "judgement-check.v1.md"),
            ruleset: ruleset);

        var submission = new IntakeRecord
        {
            IdeaId = "live-test-1",
            IdeaTitle = "AP invoice summaries",
            IdeaSummary = "Use an AI assistant to summarize vendor invoices for accounts payable staff.",
            SubmitterName = "Test Submitter",
            BusinessUnit = "Finance"
        };

        const string submittedText =
            "We will use an AI assistant to summarize vendor invoices for accounts payable staff. " +
            "Staff review every summary before posting.";

        var flags = await client.EvaluateAsync(submission, submittedText, transcript: null);

        Console.WriteLine($"FLAG COUNT: {flags.Count}");
        foreach (var f in flags)
        {
            Console.WriteLine($"RuleId: {f.RuleId}");
            Console.WriteLine($"  rule_text_cited: {f.RuleTextCited}");
            Console.WriteLine($"  submission_language_matched: {f.SubmissionLanguageMatched}");
        }
    }
}
