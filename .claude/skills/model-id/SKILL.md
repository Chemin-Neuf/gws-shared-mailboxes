---
# Chemin-Neuf dev-standards - model-id skill
# Last Updated: 2026-11-25
# Original Author: Claude Opus 5.5 (claude-opus-5.5; GitHub Copilot 1.0.103-unstable; effort: medium)
name: model-id
description: Determine the exact AI model, agent version and reasoning effort of the current GitHub Copilot session from its local session log. Use before writing or updating an AI attribution (Original Author / Major Contributors) in a file header, or when asked which model handled this request.
---
<!-- AUTO-SYNCED from github.com/Chemin-Neuf/dev-standards DO NOT EDIT HERE - edit in dev-standards and re-sync -->

# Model ID

Return the attribution string for the current request. Never guess the model,
and never use what you believe about yourself from training.

## Step 1 - Run the lookup

Run this command once, unchanged, in PowerShell (pwsh or Windows PowerShell 5.1).
It reads only the log of the current session, identified by the
`COPILOT_AGENT_SESSION_ID` environment variable, and prints a single line.
Do not read `events.jsonl` in any other way and never print its content: it
contains the full conversation.

```powershell
& {
    $sessionId = $env:COPILOT_AGENT_SESSION_ID
    $copilotHome = if ($env:COPILOT_HOME) { $env:COPILOT_HOME } else { Join-Path $HOME '.copilot' }
    $log = if ($sessionId) { Join-Path (Join-Path (Join-Path $copilotHome 'session-state') $sessionId) 'events.jsonl' } else { '' }
    if (-not $log -or -not (Test-Path -LiteralPath $log)) { 'UNKNOWN (no Copilot Agent Host session log)'; return }
    $start = $null; $main = $null; $lastMsg = $null; $subs = @{}
    Select-String -LiteralPath $log -Pattern '"type":"(session\.start|session\.usage_record|user\.message|assistant\.message)"' | ForEach-Object {
        $e = $_.Line | ConvertFrom-Json
        $d = $e.data
        switch ($e.type) {
            'session.start' { $start = $d }
            'user.message' { if (-not $e.agentId -and -not $d.isAutopilotContinuation) { $subs = @{} } }
            'assistant.message' { if ($d.model -and -not $e.agentId -and -not $d.parentToolCallId) { $lastMsg = $d.model } }
            'session.usage_record' {
                $u = $d.usage
                if ($u.interactionType -eq 'conversation-agent') { $main = $u }
                elseif ($u.interactionType -eq 'conversation-subagent' -and $u.model) { $subs[$u.model] = $u.reasoningEffort }
            }
        }
    }
    if (-not $start -or $start.sessionId -ne $sessionId) { 'UNKNOWN (session log does not match this session)'; return }
    $model = if ($main.model) { $main.model } else { $lastMsg }
    if (-not $model) { 'UNKNOWN (no model recorded yet)'; return }
    $name = if ($main.model -eq $model -and $main.modelDisplayName) { $main.modelDisplayName } else { $model }
    $version = [regex]::Match([string]$start.copilotVersion, '^\d+\.\d+\.\d+(-[A-Za-z]+)?').Value
    $details = @($model, ('GitHub Copilot {0}' -f $version).Trim())
    if ($main.provider.label -and $main.provider.label -ne 'GitHub Copilot') { $details += 'via {0}' -f $main.provider.label }
    $effort = if ($main.model -eq $model) { $main.reasoningEffort } else { $null }
    if ($effort) { $details += 'effort: {0}' -f $effort }
    if ($main.isAuto) { $details += 'auto' }
    $line = '{0} ({1})' -f $name, ($details -join '; ')
    if ($subs.Count) { $line += ' | subagents: ' + (($subs.GetEnumerator() | Sort-Object Name | ForEach-Object { if ($_.Value) { '{0} (effort: {1})' -f $_.Name, $_.Value } else { $_.Name } }) -join ', ') }
    $line
}
```

Example output:

```text
Claude Opus 5.5 (claude-opus-5.5; GitHub Copilot 1.0.103-unstable; effort: medium)
GPT-6.1 Terra (gpt-6.1-terra; GitHub Copilot 1.0.103-unstable; effort: high; auto) | subagents: gpt-5.6-luna (effort: medium)
```

- The model is the one of the latest main-agent model call, i.e. the call that
  is running this skill. It is correct after a model switch and with `auto`.
- `auto` means the model was picked by Copilot's automatic model selection.
- `subagents` lists the models of subagents started since the current user
  request, if any.

## Step 2 - Use the result

- Use the text before ` | subagents:` verbatim as the `[Model name]` of the
  AI Attribution rule, for example
  `Original Author: Claude Opus 5.5 (claude-opus-5.5; GitHub Copilot 1.0.103-unstable; effort: medium)`.
- Add a subagent model to `Major Contributors` only if that subagent wrote or
  changed content of the file. Read-only subagents (search, review) are not
  contributors.
- Run the lookup again for each new user request; the model can change between
  requests. Within one request, reuse the result.
- When asked which model handled the request, reply with the full output line.

## If the result is UNKNOWN

The log is only available in GitHub Copilot Agent Host sessions (VS Code agent
sessions and the Copilot CLI). In any other environment, or if the lookup
fails:

- If the runtime's own system context states the exact model ID verbatim,
  use that ID and append `(runtime-stated)`.
- Otherwise write `[agent name if known] (model UNKNOWN)`, for example
  `GitHub Copilot (model UNKNOWN)`.
- Never fill in a model name from memory or by inference.
