# Roster (checked via orchestrator_capabilities, 2026-12-14). Re-check each thread; models change.
| Model | providerInstanceId | model id | useful options | seat |
|---|---|---|---|---|
| Claude Opus 5.5 | claudeAgent | claude-opus-5-5 | effort high/max | Manager (main thread) / Opus reviewer |
| Claude Sonnet 5.5 | claudeAgent (or Agent tool model "sonnet") | claude-sonnet-5-5 | effort high | Lead, debate panelist |
| Claude Haiku 5.5 | claudeAgent | claude-haiku-5-5 | effort medium | Intern |
| GPT-6.3-Astra | codex | gpt-6.3-astra | reasoningEffort high (xhigh/max for research) | Senior rival, pictures, OpenCV, research |
| GPT-6.2-Astra | codex | gpt-6.2-astra | reasoningEffort medium | Lead |
| GPT-6.2-Sol | codex | gpt-6.2-sol | reasoningEffort high | Outside voice |
| GPT-6.1-Sol | codex | gpt-6.1-sol | reasoningEffort low | Intern |
| Kimi K3 | cursor | kimi-k3 | reasoning max | Outside voice |
| Kimi K2.7 Code | cursor | kimi-k2.7-code | — | Lead (code) |
| Grok 4.7 / 4.6 / 4.5 | cursor (grok provider is disabled) | grok-4.7 … | reasoning_effort high, fastMode | Outside voice / fast intern (4.5) |
| GPT-6 Sol, GPT-5.6 Sol, Sonnet 5/4.6, Haiku 4.5 | cursor | see capabilities | — | spares |
Not delegatable right now (disabled providers): grok native, opencode, antigravity, fx, kiro, muse, pi. DeepSeek, Fable, Terra, Luna show in the picker but did not appear in delegation search: re-check before assigning.
