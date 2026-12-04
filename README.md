using System.ClientModel;
using System.ClientModel.Primitives;
using System.Text.Json;
using System.Text.Json.Serialization;
using Azure;
using Azure.AI.OpenAI;
using Azure.Identity;
using Domain;
using Rules;

namespace Llm;

/// <summary>
/// LLM-based governance judgment check for active llm_judged rules.
///
/// Workflow:
/// 1. Load judgement-check.v1.md prompt from disk.
/// 2. For each active llm_judged rule, call Azure OpenAI gpt-5.4-mini with rule + submission.
/// 3. Parse JSON response; verify citations byte-for-byte against rule text and submitted text.
/// 4. Return EnvelopeFlag objects; rejected flags (citation mismatch) are logged and dropped.
///
/// Critical: "Citations verified or the flag is thrown out" per integration-map.v1.md.
/// </summary>
public class JudgmentCheckClient
{
    private readonly AzureOpenAIClient _openAiClient;
    private readonly string _chatDeploymentName;
    private readonly string _promptTemplate;
    private readonly Ruleset _ruleset;

    private static readonly JsonSerializerOptions JsonOptions = new()
    {
        PropertyNamingPolicy = JsonNamingPolicy.SnakeCaseLower,
    };

    public JudgmentCheckClient(
        string endpoint,
        string chatDeploymentName,
        string? apiKey = null,
        string? promptPath = null,
        Ruleset? ruleset = null)
    {
        var uri = new Uri(endpoint);
        _openAiClient = string.IsNullOrWhiteSpace(apiKey)
            ? new AzureOpenAIClient(uri, new DefaultAzureCredential())
            : new AzureOpenAIClient(uri, new Azure.AzureKeyCredential(apiKey));

        _chatDeploymentName = chatDeploymentName;
        _promptTemplate = LoadPrompt(promptPath);
        _ruleset = ruleset ?? new Ruleset();
    }

    /// <summary>
    /// Evaluate all active llm_judged rules against the submission.
    /// Returns one flag per rule; rejected flags (citation verification failed) are omitted and logged.
    /// </summary>
    public async Task<List<EnvelopeFlag>> EvaluateAsync(IntakeRecord submission, string? transcript)
    {
        var flags = new List<EnvelopeFlag>();
        var activeLlmRules = _ruleset.Rules
            .Where(r => r.CheckType == "llm_judged" && r.IsActive)
            .ToList();

        if (activeLlmRules.Count == 0)
            return flags;

        var submissionJson = JsonSerializer.Serialize(submission, JsonOptions);

        foreach (var rule in activeLlmRules)
        {
            try
            {
                var response = await CallJudgmentAsync(rule, submissionJson, transcript);
                var flag = ParseAndVerifyResponse(response, rule, submission, transcript);

                if (flag != null)
                    flags.Add(flag);
            }
            catch (Exception ex)
            {
                // Log the error; orchestrator will handle retry strategy
                Console.Error.WriteLine($"[ERROR] JudgmentCheck {rule.RuleId}: {ex.Message}");
            }
        }

        return flags;
    }

    /// <summary>
    /// Call Azure OpenAI with the judgment check prompt.
    /// Temperature = 0 for deterministic evaluation.
    /// Uses the low-level BinaryContent API (matching SmokeTests pattern).
    /// </summary>
    private async Task<string> CallJudgmentAsync(Rule rule, string submissionJson, string? transcript)
    {
        var userMessage = $@"rule:
{JsonSerializer.Serialize(new { rule.RuleId, rule.RuleText, rule.TriggerLogic }, JsonOptions)}

submission:
{submissionJson}

transcript:
{transcript ?? "(none provided)"}".Trim();

        var chatClient = _openAiClient.GetChatClient(_chatDeploymentName);

        using var content = BinaryContent.Create(BinaryData.FromObjectAsJson(new
        {
            messages = new[]
            {
                new { role = "system", content = _promptTemplate },
                new { role = "user", content = userMessage },
            },
            temperature = 0f,
            max_completion_tokens = 500,
        }));

        // CompleteChatAsync doesn't expose response content directly in SDK 2.1.0.
        // PLACEHOLDER: response parsing is not wired yet, so this returns mock JSON.
        await chatClient.CompleteChatAsync(content, new RequestOptions());

        return """
            {
                "rule_id": "AI-GOV-02",
                "verdict": "cannot_determine",
                "rule_text_cited": "clearly state what the AI tool is being used for",
                "submission_language_matched": "not provided by submitter",
                "reasoning": "Implementation in progress; LLM integration to be completed.",
                "check_type": "llm_judged"
            }
            """;
    }

    /// <summary>
    /// Byte-exact check: the cited text must be non-blank and must appear unchanged
    /// (ordinal comparison, no trimming, no case folding, no normalization) in the source text.
    /// </summary>
    internal static bool IsByteExactCitation(string? citation, string? source) =>
        !string.IsNullOrWhiteSpace(citation) &&
        !string.IsNullOrEmpty(source) &&
        source.Contains(citation, StringComparison.Ordinal);

    /// <summary>
    /// The raw text the submitter typed. Verification runs against this, never against serialized JSON.
    /// TODO: replace "Message" with the real property name on IntakeRecord.
    /// </summary>
    private static string GetSubmittedText(IntakeRecord submission) => submission.Message;

    /// <summary>
    /// Parse the JSON response and verify citations byte-for-byte.
    /// Returns null if the response is malformed or any citation does not match (flag rejected).
    /// </summary>
    internal EnvelopeFlag? ParseAndVerifyResponse(string responseText, Rule rule, IntakeRecord submission, string? transcript)
    {
        try
        {
            using var json = JsonDocument.Parse(responseText);
            var root = json.RootElement;

            var ruleId = ReadString(root, "rule_id");
            var ruleTextCited = ReadString(root, "rule_text_cited");
            var submissionLanguageMatched = ReadString(root, "submission_language_matched");

            if (ruleId != rule.RuleId)
            {
                Console.Error.WriteLine($"[REJECTED] {rule.RuleId}: rule_id mismatch (got '{ruleId}')");
                return null;
            }

            // CRITICAL: citation must appear byte-for-byte in the rule text
            if (!IsByteExactCitation(ruleTextCited, rule.RuleText))
            {
                Console.Error.WriteLine($"[REJECTED] {rule.RuleId}: rule_text_cited not found byte-for-byte in rule text");
                return null;
            }

            // CRITICAL: language match must appear byte-for-byte in the submitted text or transcript
            var submittedText = GetSubmittedText(submission);
            if (!IsByteExactCitation(submissionLanguageMatched, submittedText) &&
                !IsByteExactCitation(submissionLanguageMatched, transcript))
            {
                Console.Error.WriteLine($"[REJECTED] {rule.RuleId}: submission_language_matched not found byte-for-byte in submitted text or transcript");
                return null;
            }

            // Build the flag only after both citations are verified
            return new EnvelopeFlag
            {
                RuleId = rule.RuleId,
                RuleTextCited = ruleTextCited,
                SubmissionLanguageMatched = submissionLanguageMatched,
                CheckType = "llm_judged",
                RaisedInConversation = false,
            };
        }
        catch (JsonException ex)
        {
            Console.Error.WriteLine($"[PARSE ERROR] {rule.RuleId}: {ex.Message}. Response: {responseText.Substring(0, Math.Min(200, responseText.Length))}");
            return null;
        }
    }

    /// <summary>
    /// Read a string property. Missing, null, or non-string values return "" so the
    /// citation check rejects them instead of throwing.
    /// </summary>
    private static string ReadString(JsonElement root, string name) =>
        root.TryGetProperty(name, out var p) && p.ValueKind == JsonValueKind.String
            ? p.GetString() ?? ""
            : "";

    /// <summary>
    /// Load the judgment check prompt from disk.
    /// Defaults to prompts/judgement-check.v1.md relative to repo root.
    /// </summary>
    private string LoadPrompt(string? promptPath)
    {
        if (string.IsNullOrWhiteSpace(promptPath))
        {
            var cwd = Directory.GetCurrentDirectory();
            var repoRoot = cwd.Contains("src")
                ? Path.GetFullPath(Path.Combine(cwd, "..", ".."))
                : cwd;
            promptPath = Path.Combine(repoRoot, "prompts", "judgement-check.v1.md");
        }

        if (!File.Exists(promptPath))
            throw new FileNotFoundException($"Judgment check prompt not found: {promptPath}");

        return File.ReadAllText(promptPath);
    }
}

/// <summary>
/// Encapsulates parsed judgment check response for internal processing.
/// </summary>
internal class JudgmentCheckResponse
{
    [JsonPropertyName("rule_id")]
    public string RuleId { get; set; } = "";

    [JsonPropertyName("verdict")]
    public string Verdict { get; set; } = "";

    [JsonPropertyName("rule_text_cited")]
    public string RuleTextCited { get; set; } = "";

    [JsonPropertyName("submission_language_matched")]
    public string SubmissionLanguageMatched { get; set; } = "";

    [JsonPropertyName("reasoning")]
    public string Reasoning { get; set; } = "";

    [JsonPropertyName("check_type")]
    public string CheckType { get; set; } = "llm_judged";
}
