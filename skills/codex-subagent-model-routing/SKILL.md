---
name: codex-subagent-model-routing
description: Configure and verify a Codex subagent's requested model, provider, or reasoning effort. Use when delegating work in Codex with an explicit model or thinking-strength requirement.
---

# Codex subagent model routing

Use this skill when a user requests a particular model, provider, or reasoning effort for a subagent. Follow the active environment's delegation rules and inspect the current spawn tool's description and model catalog: supported model IDs, role constraints, and effort levels can change.

## Configure the call

For `multi_agent_v1__spawn_agent`:

1. Set `model` to the exact provider-qualified ID requested by the user, as advertised by the current tool. Model names under different provider prefixes are distinct routes. If no model was requested, omit `model` to inherit the parent model.
2. If the user requests a reasoning strength, set `reasoning_effort` to a value supported for that model. If no strength was requested, omit it; the current parameter documentation says the parent effort is inherited. Do not infer the actual level from a model catalog's listed default alone.
3. Check whether an `agent_type` pins its own model or reasoning effort. Avoid a role whose fixed settings conflict with the request; do not claim an override worked when the tool documents that it cannot be changed.
4. The following example adapts a call pattern observed for OpenCode Go and requests `high` reasoning effort. It omits `agent_type` and uses `fork_context: true`, which also sends the parent conversation history to the subagent. Use this as an observed starting point for an explicit model override when that context is appropriate, and verify the route when possible. A single successful run does not establish that forking alone causes the route or guarantees the result for other providers.

```js
await tools.multi_agent_v1__spawn_agent({
  fork_context: true,
  model: "opencode-go/deepseek-v4.1-flash",
  reasoning_effort: "high",
  message: "<bounded subtask>"
});
```

Substitute the exact requested model ID and a supported effort for other providers. For example, a `codex/...` or `commandcode-plan/...` model is a separate route; check the live catalog rather than assuming that the OpenCode Go model's effort levels apply. If a requested model or level is unavailable, report the limitation instead of silently selecting another.

## Verify and report

A successful spawn, returned nickname, requested model string, or subagent self-report does not establish which model actually ran. When verification is requested or evidence is available, use runtime metadata or a provider usage log that can be correlated with the call. Otherwise report the requested configuration as unverified. Do not launch extra calls solely for verification unless the user requests it.

Observed on 2026-11-13: a call with `model: "opencode-go/deepseek-v4.1-flash"` and `reasoning_effort: "low"` but without `fork_context: true` was reported by the user to have run on `gpt-6.1-terra`. A retry with the same model and effort, `fork_context: true`, and no explicit role was confirmed by the user's OpenCode Go usage log to have used the requested DeepSeek model. That log displayed the effort as `light`; this observation applies to that call and does not establish a universal mapping for other models or providers.
