---
name: codex-subagent-model-routing
description: Configure and verify a Codex subagent's requested model, provider, or reasoning effort. Use when delegating work in Codex with an explicit model or thinking-strength requirement.
---

# Codex subagent model routing

Use this skill when a user requests a particular model, provider, or reasoning effort for a subagent. Inspect the active environment's spawn schema, role registry, and model catalog before choosing arguments.

## Check the active constraints

- MultiAgent V1 exposes `agent_type` and `fork_context`.
- MultiAgent V2 exposes `agent_type` and `fork_turns`; `fork_context` is rejected.
- Under LazyCodex, the PreToolUse guard requires an explicit registered `agent_type`. Omitting `agent_type` is rejected even when `model` is set.

In Codex 0.177.4, `spawn_agent` applies call-level `model` and `reasoning_effort` first, then applies the selected role TOML. A role's `model` and `model_reasoning_effort` overwrite the call-level values. Check the installed role file at `$CODEX_HOME/agents/<role>.toml` or the role list in the live spawn tool description.

When LazyCodex requires a registered role and the role pins its model, a call-level `model` override cannot change it. Select a registered role that already resolves to the requested model and a supported effort. Do not omit `agent_type` to bypass the LazyCodex guard.

## Configure the call

For the current LazyCodex setup, the implementation worker roles in `~/.omo/omo.jsonc` are configured for `opencode-go/deepseek-v4.1-flash`:

- `lazycodex-worker-low`
- `lazycodex-worker-medium`
- `lazycodex-worker-high`

Use the matching registered worker role and omit `model` and `reasoning_effort`, since the role owns both. On MultiAgent V2:

```js
await spawn_agent({
  task_name: "opencode_worker",
  message: "<bounded subtask>",
  agent_type: "lazycodex-worker-medium",
  fork_turns: "none"
});
```

On MultiAgent V1, use `fork_context: false` and the same `agent_type`. A V1 full-history fork rejects `agent_type`, so a role-pinned model cannot be combined with a V1 full-history fork.

If no registered role matches the requested model or effort, report the incompatibility or configure a role under `[codex].agents.<role>` in `~/.omo/omo.jsonc`, sync it, and start a new Codex session. Do not silently substitute a different model.

Only when the active surface does not require a registered role and the selected role does not pin these settings, set `model` to the exact provider-qualified ID and `reasoning_effort` to a value supported by that model. Omit `reasoning_effort` when none was requested.

## Verify and report

A successful spawn, nickname, requested model string, or subagent self-report does not prove which model actually ran. When verification is requested or evidence is available, use runtime metadata or a provider usage log correlated with the call. Otherwise report the requested role configuration as unverified.

An earlier V1 observation outside the LazyCodex guard reported a successful OpenCode Go route with `fork_context: true` and no explicit role. That pattern is rejected by the current LazyCodex guard and does not apply here.
