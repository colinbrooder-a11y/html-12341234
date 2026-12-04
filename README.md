using Domain;
using Llm;
using Rules;
using System.Text.Json;

namespace Tests;

public class JudgmentCheckClientTests
{
    private const string Root = "../../../../../"; // bin from repo root
    private readonly Ruleset _ruleset;
    private readonly JudgmentCheckClient _client;

    public JudgmentCheckClientTests()
    {
        _ruleset = Ruleset.LoadFromFile(Path.Combine(Root, "rules", "ruleset.v1.json"));
        _client = new JudgmentCheckClient(
            "https://example.openai.azure.com",
            "gpt-5.4-mini",
            apiKey: "test-key",
            promptPath: Path.Combine(Root, "prompts", "judgement-check.v1.md"),
            ruleset: _ruleset);
    }

    private static string BuildResponse(string ruleId, string cited, string matched) =>
        JsonSerializer.Serialize(new
        {
            rule_id = ruleId,
            verdict = "violation",
            rule_text_cited = cited,
            submission_language_matched = matched,
            reasoning = "test",
            check_type = "llm_judged",
        });

    /// <summary>
    /// Exact substring of the real rule text passes.
    /// </summary>
    [Fact]
    public void IsByteExactCitation_ExactSubstring_ReturnsTrue()
    {
        var rule = _ruleset.Get("AI-GOV-02");
        var citation = rule.RuleText[..20];

        Assert.True(JudgmentCheckClient.IsByteExactCitation(citation, rule.RuleText));
    }

    [Theory]
    [InlineData(null)]
    [InlineData("")]
    [InlineData("   ")]
    public void IsByteExactCitation_BlankCitation_ReturnsFalse(string? citation)
    {
        var rule = _ruleset.Get("AI-GOV-02");

        Assert.False(JudgmentCheckClient.IsByteExactCitation(citation, rule.RuleText));
    }

    [Fact]
    public void IsByteExactCitation_NullSource_ReturnsFalse()
    {
        Assert.False(JudgmentCheckClient.IsByteExactCitation("anything", null));
    }

    [Fact]
    public void IsByteExactCitation_CurlyQuoteForStraightQuote_ReturnsFalse()
    {
        const string source = "The tool's purpose must be stated.";

        Assert.True(JudgmentCheckClient.IsByteExactCitation("The tool's purpose", source));
        Assert.False(JudgmentCheckClient.IsByteExactCitation("The tool\u2019s purpose", source));
    }

    [Fact]
    public void IsByteExactCitation_CaseChanged_ReturnsFalse()
    {
        const string source = "The tool must be stated.";

        Assert.False(JudgmentCheckClient.IsByteExactCitation("The Tool must", source));
    }

    [Fact]
    public void ParseAndVerify_ExactCitations_ReturnsFlag()
    {
        var rule = _ruleset.Get("AI-GOV-02");
        var cited = rule.RuleText[..20];
        const string submitted = "This AI tool helps summarize documents.";
        var json = BuildResponse("AI-GOV-02", cited, "summarize documents");

        var flag = _client.ParseAndVerifyResponse(json, rule, submitted, null);

        Assert.NotNull(flag);
        Assert.Equal("AI-GOV-02", flag!.RuleId);
        Assert.Equal(cited, flag.RuleTextCited);
    }

    [Fact]
    public void ParseAndVerify_MissingRuleTextCited_ReturnsNullWithoutThrowing()
    {
        var rule = _ruleset.Get("AI-GOV-02");
        var json = JsonSerializer.Serialize(new
        {
            rule_id = "AI-GOV-02",
            submission_language_matched = "summarize documents",
        });

        var flag = _client.ParseAndVerifyResponse(json, rule, "This AI tool helps summarize documents.", null);

        Assert.Null(flag);
    }

    [Fact]
    public void ParseAndVerify_RuleIdMismatch_ReturnsNull()
    {
        var rule = _ruleset.Get("AI-GOV-02");
        var json = BuildResponse("AI-GOV-03", rule.RuleText[..20], "summarize documents");

        var flag = _client.ParseAndVerifyResponse(json, rule, "This AI tool helps summarize documents.", null);

        Assert.Null(flag);
    }

    [Fact]
    public void ParseAndVerify_CitationOnlyInJsonKey_ReturnsNull()
    {
        var rule = _ruleset.Get("AI-GOV-02");
        var json = BuildResponse("AI-GOV-02", rule.RuleText[..20], "message");

        var flag = _client.ParseAndVerifyResponse(json, rule, "hello world", null);

        Assert.Null(flag);
    }

    [Fact]
    public void ParseAndVerify_EmptySubmissionMatch_ReturnsNull()
    {
        var rule = _ruleset.Get("AI-GOV-02");
        var json = BuildResponse("AI-GOV-02", rule.RuleText[..20], "");

        var flag = _client.ParseAndVerifyResponse(json, rule, "This AI tool helps summarize documents.", null);

        Assert.Null(flag);
    }

    [Fact]
    public void ParseAndVerify_MalformedJson_ReturnsNull()
    {
        var rule = _ruleset.Get("AI-GOV-02");

        var flag = _client.ParseAndVerifyResponse("{not json", rule, "x", null);

        Assert.Null(flag);
    }

    /// <summary>
    /// Test that submission JSON serialization is consistent for citation matching.
    /// </summary>
    [Fact]
    public void SubmissionSerialization_ProducesConsistentJson()
    {
        var submission = new IntakeRecord
        {
            IdeaId = "test-123",
            IdeaTitle = "Test AI Use Case",
            BusinessUnit = "Claims",
        };

        var jsonOptions = new System.Text.Json.JsonSerializerOptions
        {
            PropertyNamingPolicy = System.Text.Json.JsonNamingPolicy.SnakeCaseLower,
        };

        var json1 = System.Text.Json.JsonSerializer.Serialize(submission, jsonOptions);
        var json2 = System.Text.Json.JsonSerializer.Serialize(submission, jsonOptions);

        Assert.Equal(json1, json2);
        Assert.Contains("\"idea_id\"", json1);
        Assert.Contains("\"test-123\"", json1);
    }

    /// <summary>
    /// Test that GetPendingLlmJudgedRuleIds returns the active llm_judged rules.
    /// </summary>
    [Fact]
    public void RulesEngine_GetPendingLlmJudgedRuleIds_ReturnsActiveRules()
    {
        var engine = new RulesEngine(_ruleset);

        var llmRuleIds = engine.GetPendingLlmJudgedRuleIds();

        // Should return at least AI-GOV-02, AI-GOV-03, AI-GOV-04 if active
        Assert.NotEmpty(llmRuleIds);
        // The exact rules depend on ruleset.v1.json active status
        // but we verify the method works
        foreach (var ruleId in llmRuleIds)
        {
            var rule = _ruleset.Get(ruleId);
            Assert.Equal("llm_judged", rule.CheckType);
            Assert.True(rule.IsActive);
        }
    }
}
