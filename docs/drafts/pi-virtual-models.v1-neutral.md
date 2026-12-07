---
title: "Claude Subscription Meets Local Server"
description: "One Pi session, two kinds of model: a paid cloud model plans and judges, a free model on your own GPU does the building. How to bring both into Pi, pick them with /model, and let a virtual model switch between them mid-session."
draft: false
pubDatetime: 2026-12-07T10:00:00+01:00
heroImage: /assets/img/2026/pi-virtual-models/cover-drawing.jpg
tags: ["llm", "pi", "claude", "selfhosted", "virtual-models"]
---

[Part 1](/posts/2026/remote-ai-dev-machine) ended with a model on my own GPU, reachable from my
laptop through an SSH tunnel, and one honest admission: for sharpening a request, writing a plan
and judging the result, I still want a frontier model.

So I pay for a subscription *and* I own a GPU. This post is about making the two work together
in one coding session, in three steps:

1. **Bring them together:** get the paid cloud model and the local model into the same agent.
2. **Pick a model:** choose between them with `/model`.
3. **Switch automatically:** let a virtual model move between paid and free *during* a session,
   so I don't have to.

The agent is [Pi](https://pi.dev). It's the only one I know that does step 3 cleanly.

## Why bother combining?

The two sides are good at different things, and they cost money in different ways.

- **The cloud model** (Claude, GPT, whatever your subscription gives you) is the better thinker.
  It understands a vague request, asks the right question back, writes a plan and notices when
  the result doesn't match it. You pay per month or per token, and either way you hit limits.
- **The local model** (Qwen on vLLM/SGLang in my case) is free once the hardware is paid for, and
  the code never leaves my machines. It's good at doing a well-described job: write this file,
  change these five places, make the tests pass.

Planning is a small share of the tokens. Building, with all its reading, editing and re-running,
is most of them. So the split is obvious:

```
 you ──> cloud: understand, plan ──> local: build ──> cloud: judge
          few tokens, paid            many, free        few, paid
```

The idea isn't new. Aider's architect mode splits a task between a model that reasons and a model
that writes the edits, and reports that this improved many models over their solo scores, up to
85% on its editing benchmark ([aider](https://aider.chat/2024/09/26/architect.html)). Those runs
used cloud models on both sides. For a frontier model plus a local Qwen, nobody has published
numbers yet, me included.

## 1. Bring them together

Pi treats every model source as a *provider*. The cloud side comes in through a login, the local
side through a config file.

### The paid side: `/login`

For built-in providers, the intended path is `/login`, then `/model`
([Pi docs](https://docs.pi.dev/latest/models)). `/login <provider>` shows which methods that
provider supports (OAuth, API key or both) and stores the result in `~/.pi/agent/auth.json`
([Pi docs](https://docs.pi.dev/latest/providers)). That file holds your tokens. Keep it private,
never commit it. My dotfiles sync Pi's settings across Macs; `auth.json` stays local on each.

Technically that's all. The part that needs more thought is what you're *allowed* to plug in,
and it differs by vendor:

| What you pay for | How it gets into Pi | OK in a third-party tool? |
|---|---|---|
| Anthropic API key | `/login anthropic` with a key, or `ANTHROPIC_API_KEY` | yes, billed per token |
| Claude Pro/Max | subscription OAuth token | **no**, see below |
| ChatGPT | Codex login, `openai-codex` provider | OpenAI staff publicly endorsed it ([The Register](https://www.theregister.com/software/2026/02/20/anthropic-clarifies-ban-on-third-party-tool-access-to-claude/5014546)) |
| GitHub Copilot | `/login` or `COPILOT_GITHUB_TOKEN` ([Pi docs](https://docs.pi.dev/latest/models)) | check your plan's terms |

Anthropic is the strict one. Its terms say subscription OAuth tokens may not be used "in any
other product, tool, or service", and that's enforced: in January 2026 accounts using Claude
subscriptions in third-party tools were banned, and OpenCode removed its Pro/Max support after
"anthropic legal requests"
([The Register](https://www.theregister.com/software/2026/02/20/anthropic-clarifies-ban-on-third-party-tool-access-to-claude/5014546),
[Autonomee](https://autonomee.ai/blog/claude-code-account-suspended-banned-safe-usage/)).
So, despite this post's title: for Claude in Pi, use an API key. The Claude subscription belongs
in Claude Code. A ChatGPT or Copilot subscription is the more natural fit for the cloud side of
this setup.

<!-- TODO Eike: say what I do myself. The local-hybrid README says I use the Pro/Max login via
@gotgenes/pi-anthropic-auth, which contradicts the paragraph above. Decide: switch, or own the
risk openly. And decide whether the title still fits. -->

### The free side: `models.json`

Your GPU server isn't a built-in provider, so you declare it once in `~/.pi/agent/models.json`.
Pi documents this route for vLLM, SGLang, Ollama, LM Studio and other OpenAI-compatible servers
([Pi docs](https://docs.pi.dev/latest/models)). Part 1, Step 5 has the full entry; in short:

```json
{
  "providers": {
    "gpu": {
      "baseUrl": "http://localhost:8000/v1",
      "api": "openai-completions",
      "apiKey": "local",
      "models": [
        { "id": "<id from /v1/models>", "contextWindow": 262144, "maxTokens": 32000,
          "cost": { "input": 0, "output": 0, "cacheRead": 0, "cacheWrite": 0 } }
      ]
    }
  }
}
```

The `id` must match `/v1/models` exactly, and `contextWindow` should be what your server really
offers. Setting `cost` to zero makes Pi's cost display honest: local tokens show up as free.

I run several engines on the same box, one at a time, so my file lists five local providers
(SGLang, vLLM, llama.cpp), all on `localhost:8000`. Whichever is running answers.

## 2. Pick a model with `/model`

Now `/model` shows one list: the cloud models from your logins next to your local ones.

```
/model
  anthropic/claude-opus-5-5
  github-copilot/…
  vllm-hpzgx/qwen3.8-flash-next-a5b
  sglang-hpzgx/qwen4-35b-a3b
  …
```

Pick one, and every request goes there until you pick another. Switching mid-session works: the
conversation simply continues on the other model.

One setting makes manual switching bearable. `enabledModels` in `settings.json` limits what
Ctrl+P cycles through, while everything stays selectable in `/model`
([Piagent guide](https://piagent.fyi/guides/providers-and-models/)). Put exactly one cloud and
one local model in there, and Ctrl+P flips between paid and free.

That's already a hybrid workflow: plan with Claude, Ctrl+P, build with Qwen, Ctrl+P, review
with Claude. I did it like that for a while. It works, and it's tedious. Half the time I forgot
to switch, and the expensive model happily did all the typing.

<!-- TODO Eike: screenshot of the /model list with cloud, local and hybrid/* entries. -->

## 3. Switch automatically with virtual models

This is the step that makes it click. A **virtual model** is something you select in `/model`
like any other model, but it isn't a model. It's a small function that picks a real model for
every single request ([Pi docs](https://docs.pi.dev/latest/virtual-models)).

```
selected:    hybrid/orchestrate      (once, by you)
dispatched:  claude-opus-5-5         plan
             qwen3.8-flash-next      build
             claude-opus-5-5         review
```

How it works, briefly:

- An extension registers it with `pi.registerVirtualModel()`. From then on it appears in
  `/model`, `--model` and settings like a normal model.
- Its `route(request, ctx)` runs before every request and returns the physical model to use.
- The request says *why* it's being made: `user` (your prompt), `continuation` (after a tool
  result), `retry`, or `direct` (e.g. a compaction summary).
- `route()` can return `state`, which Pi stores in the session. That's how a router remembers
  "we're in the build phase", even across compaction and forks.
- The footer shows both sides, e.g. `orchestrate • high → qwen3.8-flash-next-a5b`, and
  `/session` lists the cost per physical model. So you can see what the cloud part actually cost.

I wrote two of these. The first one taught me what the second had to do.

### First try: a router

`hybrid/auto` starts every prompt on Claude. Claude reads the code, plans and starts editing.
After the first successful `edit` or `write`, the router switches to the local model for the rest
of the turn. Next prompt, back to Claude.

```ts
pi.registerVirtualModel({
  provider: "hybrid",
  id: "auto",
  async route(request, ctx) {
    if (!(await localIsUp())) return to(ctx, PLANNER);       // GPU box off: all cloud
    if (request.reason === "user") return to(ctx, PLANNER);  // new prompt: plan first
    if (firstEditDone(request.messages)) return to(ctx, WORKER);
    return to(ctx, PLANNER);
  },
});
```

*(simplified; the real file also handles retries and compaction)*

It has good fallbacks. GPU box down: everything goes to the cloud. Cloud request fails (rate
limit, quota): retry on the local model. Compaction summaries go local, because they're pure
token volume. The switch costs one prompt-cache miss per turn.

The problem: the roles were only a suggestion. Claude is good, and eager. It often finished the
whole job before its first edit "counted", and the local model had nothing left to do. I was
paying Claude to type again, just with extra steps.

### What I use: an orchestrator

So `hybrid/orchestrate` enforces the roles instead of hoping for them. Every prompt runs through
the same loop:

```
 you ──prompt──> plan    (Claude)  reads the code, asks you if unclear, calls `handoff`:
                                   steps, acceptance criteria, files, Verify commands
                 build   (local)   implements the plan, stops
                 verify  (script)  runs the Verify commands ── red ──> back to build
                 review  (Claude)  reads the result, scores each criterion 0–2, calls
                                   `verdict` ── fail ──> back to build, with feedback
                                             ── pass ──> done
```

What makes the difference:

- **Claude can't do the work.** In plan and review, the extension blocks `edit`, `write` and
  `bash`. Claude can read, think, ask, and call `handoff` or `verdict`. Nothing else.
- **A script decides "green", not a model.** The extension runs the plan's Verify commands
  itself. Claude's score is the second opinion on top.
- **It stops.** At most three build rounds per prompt, then it shows what's still red.
- **It degrades gracefully.** Local server down at the start of a round: Claude builds that
  round. A failed local request retries on Claude.
- **You can see who's working.** The footer shows e.g. `build · round 1/3 · local`.

```bash
HYBRID_WORKER=vllm-hpzgx/qwen3.8-flash-next-a5b \
  pi -e ./hybrid-orchestrator.ts --model hybrid/orchestrate
```

The cloud side is one setting, `HYBRID_PLANNER`. Any model Pi can reach works there, including a
ChatGPT or Copilot login, though I've only tested Claude.

From my side of the keyboard it feels like talking to Claude. It asks me questions, shows me a
plan, tells me when it's done. The tokens in between just come from my desk instead of a data
center.

<!-- TODO Eike: one real run: prompt, Claude's plan, round 1 red, round 2 green, verdict, and
the /session cost split per model. That's the evidence this post still lacks. -->

### Why not just…?

- **…point Claude Code at the local model?** You can (Part 1, Step 4), but then the whole session
  is local. Claude Code maps its opus/sonnet/haiku slots to one backend and errors out if that
  backend misbehaves, instead of falling back to the cloud
  ([guide](https://renezander.com/guides/claude-code-local-llm-anthropic-base-url/)). Pi switches
  per request, inside one conversation, with fallbacks both ways.
- **…use a ready-made router?** Pi's package list has some, e.g. `pi-auto-route`, which routes by
  task difficulty. But it skips free and non-reasoning models as candidates
  ([pi-auto-route](https://pi.dev/packages/pi-auto-route?page=42)), so your local model may never
  get picked. Generic routers like RouteLLM were trained on an older GPT-4/Mixtral pair
  ([RouteLLM](https://github.com/lm-sys/RouteLLM)). For cloud-plus-local, a phase-based router you
  write yourself fits better, and it's about a page of code.
- **…give Claude a "delegate" tool?** Also possible, and I have a small extension for it: Claude
  calls `delegate`, a separate Pi run on the local model does the job and returns the result. It's
  simpler, but it depends on Claude *choosing* to delegate, which is the router's weakness again.

## The catch

- **The terms.** Claude subscription OAuth in Pi is against Anthropic's terms (as of their
  February 2026 clarification). Use an API key there, or a ChatGPT/Copilot login.
- **Virtual models are young.** Packages call the API experimental. One Codex package disables its
  own tools when a virtual model is selected, because it checks the selected model, not the one
  answering ([pi-openai-codex-compat](https://pi.dev/packages/pi-openai-codex-compat)). And pick
  your own provider name: `router/auto` collides with the docs example
  ([pi-router](https://pi.dev/packages/pi-router)).
- **Prompt cache.** Every switch starts the cache from zero on the other side. The router accepts
  one miss per turn, the orchestrator a few per prompt. I haven't measured the cost, and Pi's docs
  don't cover it.
- **Quality isn't measured.** There's no benchmark for this setup, mine included. It works for my
  daily work. I won't claim more.
- **State lives in memory.** Resume a session in the middle of a build, and the next prompt starts
  in plan again.
- **Still no sandbox.** The local model runs `bash` as you. Same advice as in Part 1.

## Where this leaves me

Part 1 gave me a model I own. Part 2 lets me use it without giving up the frontier model where it
matters. Bring both into Pi, pick from one list, and then pick one virtual model that does the
switching for me: thinking goes to the cloud, typing stays on my desk.

All files are in
[agentic-toolbox/examples/local-hybrid](https://github.com/ekoepplin/agentic-toolbox/tree/master/examples/local-hybrid):
the orchestrator, the router, and a script version of the same loop for planned work you start
and walk away from.

Written against Pi 1.5.2 (2026-12). Virtual models are moving fast; expect to adapt.
