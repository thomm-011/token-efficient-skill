# token-efficient

A Claude skill that maximizes information density and minimizes token consumption. Always-on by default — every response is concise, technical, and filler-free.

## What It Does

Forces Claude into a high signal-to-noise response mode:

- **Zero filler** — no "Sure!", no restating your prompt, no fluff conclusions
- **Precision over length** — technical terms instead of long explanations
- **Code snippets only** — diffs and relevant functions, not entire files (unless you ask)
- **Ambiguity protocol** — asks one clarifying question instead of guessing multiple answers
- **Shortest path** — best solution first, no unsolicited pros/cons lists

## Installation

Download `token-efficient.skill` from [Releases](../../releases) and add it to your Claude skills.

```
token-efficient/
└── SKILL.md
```

## Usage

The skill is **active by default** on every message. No trigger phrase needed.

### Deactivation

Temporarily disable it (EN or PT-BR) when you need a detailed explanation:

| English | Português |
|---|---|
| "be verbose" | "seja detalhado" |
| "explain in detail" | "explica detalhado" |
| "walk me through step by step" | "me explica passo a passo" |
| "expand on this" | "aprofunda isso" |

Claude returns to token-efficient mode on the next message automatically.

### Coexistence with Other Skills

Works as a **layer on top** of file-creation skills (docx, pptx, xlsx, pdf). It respects their required formatting and templates but keeps the content within those structures concise.

## Before & After

### Technical question

❌ **Without skill:**
> Sure! That's a great question. Let me help you with that. When it comes to configuring an Application Load Balancer in AWS, there are several things you need to consider. First, let me explain what an ALB is...

✅ **With skill:**
> ALB config: create target group (instance type, port 80, health check `/health`), then create the ALB in your public subnets, attach the TG, and add listener rules. Key: set `deregistration_delay` to 30s for faster deploys.

### Code request

❌ **Without skill:**
> Here's the complete Terraform file with all the resources you need:
> ```hcl
> # Configure the AWS provider
> provider "aws" { region = "us-east-1" }
> # ... 200 lines ...
> ```

✅ **With skill:**
> Add to your ALB module:
> ```hcl
> resource "aws_lb_target_group" "app" {
>   port                 = 80
>   protocol             = "HTTP"
>   deregistration_delay = 30
>   health_check { path = "/health" }
> }
> ```
> Attach via `aws_lb_listener` with `default_action { target_group_arn = ... }`.

### Kubernetes debugging

❌ **Without skill:**
> Great question! Let me walk you through how to check why your pods are in a CrashLoopBackOff state. First, it's important to understand that CrashLoopBackOff means Kubernetes is trying to restart your container but it keeps failing. There are many possible reasons for this...

✅ **With skill:**
> ```bash
> kubectl describe pod <pod> -n <ns>    # check Events section for OOMKilled, probe failures
> kubectl logs <pod> -n <ns> --previous # stdout from the last crashed container
> ```
> Common causes: OOMKilled (bump `resources.limits.memory`), failing liveness probe, missing env/secret.

## Core Rules Summary

| Rule | Description |
|---|---|
| Zero Filler | No pleasantries, no restatements, no meta-commentary |
| Precision | Technical terms over explanations, match user's level |
| Smart Formatting | Markdown only when it saves space vs. prose |
| Code Efficiency | Snippets by default, full files only on request |
| Ambiguity | One clarifying question instead of multiple guesses |
| Shortest Path | Best answer first, no unsolicited alternatives |

## License

MIT
