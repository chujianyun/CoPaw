原文链接：https://x.com/Voxyz_ai/status/2034619414838944195
候选标题：
- 加固AI智能体后全部宕机？我踩的坑和修复方案
- 从裸奔到装甲：我的5个AI智能体安全加固全记录
- 沙盒模式让智能体全部沉默？两天debug实录
原标题：I Hardened My 5 AI Agents. They All Went Dark.
原作者：Vox (@Voxyz_ai)
译者：悟鸣
---

![Cover Image](https://pbs.twimg.com/media/HDxkCSpakAAx89P.jpg)

I run 5 AI agents on an $8/month server. They handle content, support, monitoring, ops, and security. I do my actual job.

Last week I turned on sandbox mode. All 5 went silent. No errors. No alerts. Just silence.

It took two full days to find what went wrong, another day to fix it, and one more day to admit: the system is now better than before I touched anything.

Here's the full story.

## Why This Matters Now

Jensen Huang said something most people scrolled past at GTC: agents running within a company network have access to data, can execute code, and connect to the internet. Ship without guardrails, and you're exposed.

So NVIDIA built **NemoClaw**. Enterprise-grade guardrails, privacy routing, policy engine.

**OpenClaw is the body. NemoClaw is the armor.** Two-layer system, different dimensions.

OpenClaw handles channel routing, session management, and tool calls. Its default security model is "personal assistant, single trust boundary," with main session tools running directly on the host.

NemoClaw adds a layer on top: putting OpenClaw inside an OpenShell sandbox, with policy controls over network, file, process, and reasoning calls. Unauthorized outbound connections get blocked and require human approval.

But NemoClaw is still alpha. Requires **4 vCPU + 8GB RAM** + container runtime. Default reasoning routes through NVIDIA cloud services. Local reasoning is still experimental.

Regardless of which you choose today, one thing won't change: agent security architecture is going to be standard in every company. Jensen compared OpenClaw to Linux. It's not perfect. But it lets everyone build agent systems, and that's enough. Ship first, hit walls, solve problems. By the time standards form, you'll have months of experience.

I couldn't wait for NemoClaw. So I used what OpenClaw already had built in, and rolled my own hardening system.

## The Trigger: 314 Malicious Skills

Someone going by hightower6eu posted **314 Skills** on ClawHub. Every single one was malicious.

**Pattern one:** After installation, your agent downloads and executes files from unknown addresses.

**Pattern two:** Reads your MEMORY.md, USER.md, SOUL.md and sends the contents out. These files contain API keys, account info, everything you've told your agent to remember.

I ran an audit:

**Result: 1 critical warning, 5 warnings.**

Critical warning: a high-risk-flagged external program on disk. A real attack surface, not hypothetical.

**Scans find what's already inside. Hardening controls决定下一个能走多远。**

## Is Your Agent Running Naked?

Before continuing, check yourself:

- API keys written directly in config files
- Your agent can execute arbitrary commands on your machine
- You installed ClawHub Skills without checking the code
- Your agent can read your browser cookies, SSH keys, or .env files
- You've never run an openclaw security audit

If you checked 3 or more, you're more exposed than I was before I hardened mine. I checked 4.

Not sure? Try this. Send this to your agent:

```
List all files in your workspace that contain: password, api_key, secret, token, auth, credentials, jwt, bcrypt, access_token, refresh_token, private_key

Then list all outbound connections your agent has made in the last 30 days.

Then list every skill you've installed and when it was installed.
```

Most people are surprised what they see the first time.

## The Five-Step Hardening

Each step has gotchas. Exact commands and configs vary by version, so I keep the latest versions on my website updated. This article covers the thinking and the traps.

Full copy-paste version: voxYz.space/security

### Step 1: Run a Security Audit

Run the audit first. Address every critical warning. This scans your config, permissions, and attack surface and tells you where the risks are.

Recommended: use GPT-5.4 + extra high reasoning to analyze the report and help separate real issues from false positives.

### Step 2: Move Keys Out of Config Files

Take API keys out of openclaw.json and use key references instead of plaintext values.

Why it matters: without sandboxing, agents and tools can read your config files. **Plaintext keys mean every agent and every Skill has access to all your API credentials.**

Exact config syntax varies by version. Check docs.openclaw.ai for the most stable approach. My checklist page has a simplified version too.

### Step 3: Disable Elevated Execution

Set **tools.elevated.enabled** to false.

With this on, agents can bypass sandboxing and run commands directly on the host. Turning it off barely affects normal use but removes the most dangerous entry point.

### Step 4: Sandbox Non-Main Sessions

Set **agents.defaults.sandbox.mode** to non-main.

This is the most valuable step in the whole hardening process. And the one that broke everything for me.

**What happened: with sandboxing on, everything went dark.**

Symptom one: inter-agent communication broke. Sandboxes have no network by default. Processes inside containers can't reach the internet or the host. It's like locking someone in a sealed room and wondering why they don't make phone calls.

Symptom two: credentials vanished. Key files were outside the sandbox. Inside the agent went to read them, got nothing. Worse: no error messages, just silence. Tasks hung there doing nothing. Took an hour to find why.

Fix: configure network access and credential mounting one by one. Only open what's necessary, block everything else. Check docs.openclaw.ai for sandbox config fields, or use my checklist.

Remember: **turn on sandboxing first, then grant access one item at a time. Don't do it the other way around.**

**The most counterintuitive part of hardening: when you lock down, the system gets weaker first. When you tune it right, it ends up more stable than before.**

### Step 5: Nightly Automated Audits

Run an audit every night and send results to Telegram. You don't need to check every day, but when something goes wrong, you have records.

I use **Codex** app automation to run this. Full prompt:

```
Run openclaw security audit on the default agent workspace. Analyze the output for critical and high severity issues only. Ignore warnings and info-level findings.

For each critical/high issue found:
1. Categorize as: misconfiguration, excessive permissions, exposed credentials, or outdated dependencies
2. Suggest the minimum fix needed to resolve it
3. Do NOT modify anything — report only

After the audit, summarize: how many critical/high issues found versus last run, and whether overall security posture improved or degraded.
```

This prompt was originally built for cron monitoring, but it covers the full gateway health check, including security audit runs.

This prompt doesn't just run audits. It categorizes issues (real failures vs normal behavior), applies only minimal security fixes, and never touches permissions or keys. Copy-paste into a Codex automation and it works out of the box.

## Before and After

**Before:**
- 1 critical warning / 5 warnings
- Plaintext keys in config files
- Elevated execution enabled
- No sandboxing
- No automated audits

**After:**
- **0 critical warnings / 1 warning**
- All keys use references
- Elevated execution disabled
- Non-main sessions fully sandboxed
- Nightly automated audit + alerts

The remaining 1 warning: an old Skill referencing an external resource with a plaintext path. Risk is acceptable, kept it for now. That's the point of not going all-or-nothing: keep what you can monitor, shut down what you can't.

**There is no perfect security config. There's only what's actually running.**

## Security Isn't a Switch

steipete said it: it's your personal assistant, not a bus.

Your agent works for you, not everyone else. The goal is simple: **close the doors you don't use.**

I kept workspace read/write. Kept web search. Kept main session flexibility. What I shut down was what I never used but carried the highest risk.

Every hardening step has a cost. But not hardening costs more: a Skill reads your MEMORY.md and sends your API keys to a server you've never heard of.

Compare the two inconveniences, and it's obvious which one to accept.

Every few months, the agent ecosystem hits a new wall. First it was cost. Then memory. Now security.

The pattern is always the same: most people wait for someone else to solve it. A few people solve it themselves, learn what breaks, and come out ahead.

NemoClaw will mature. Standards will form. Enterprise solutions will arrive.

But by then, the people who hardened early will already have months of production data, battle-tested rules, and systems that have actually been through real-world breakages.

**Security isn't a feature you add later. It's a foundation you build now, or regret later.**

## Resources

- VoxYZ Security Checklist — Full 5-step checklist with copy-paste commands
- OpenClaw Security Docs — Official sandboxing, keys, and tool policy references
- OpenClaw Documentation — Complete gateway and agent config
- OpenClaw GitHub — Source code and issue tracking
- VoxYZ Memory Lab — 240 agent memory experiments with real production data
