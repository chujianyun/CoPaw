原文链接：https://x.com/shruti_0810/status/2034631039575118325
候选标题：
- 30分钟上手Claude Skills：Anthropic官方指南精炼版
- 不看33页原文也能掌握：Claude Skills构建入门指南
- 从零构建你的第一个Skill：Anthropic官方指南精读
原标题：Claude Skills Masterclass for Beginners (full tutorial)
原作者：Shruti Codes (@shruti_0810)
译者：悟鸣
---

![Cover Image](https://pbs.twimg.com/media/HDx0mgpaoAAhhNB.jpg)

Anthropic just released a 33-page guide on building Claude Skills.
I read the whole thing. So you don't have to.
Here's everything important, distilled into a beginner-friendly tutorial that gets you building your first Skill in 30 minutes.

## What Even Is a Skill?

A Skill is a folder. That's it.

Inside the folder are instructions that teach Claude how to handle a specific task. You teach it once, and it remembers every time after.

No more re-explaining your preferences each time. No more starting from scratch. No more "do you remember how I said I wanted this formatted?"

You write it once. Claude always knows.

## The Folder Structure

Every Skill only needs one thing: a file called SKILL.md.

That's the minimum requirement. A complete Skill folder looks like this:

The folder naming matters. SKILL.md must be exact, case-sensitive, no variants.

Folder names must use kebab-case. Things like *podcast-prep* or *client-onboarding*. No spaces, no uppercase, no underscores.

## The Three-Layer System

This is where Anthropic got clever.

Skills use progressive disclosure. Rather than dumping everything into Claude's context (burning tokens), they load in three layers:

**Layer one: YAML Frontmatter** always loads. Tells Claude when to use the Skill. Burns very few tokens.

**Layer two: SKILL.md body** loads when Claude decides the Skill is relevant. Contains full instructions.

**Layer three: Linked files** load only when needed. Reference docs, examples, detailed specs.

This means your Skill can be comprehensive without slowing Claude down.

## The Most Important Part: The Description Field

The YAML frontmatter at the top of SKILL.md determines everything.

Minimum viable config:

The description field determines whether Claude loads your Skill or ignores it.

Bad descriptions:
- "Helps with projects" (too vague)
- "Creates documents" (no trigger words)

Good descriptions:
- "Manages Linear project workflows, including sprint planning and task creation. Use when the user mentions 'sprint', 'Linear task', or 'create a ticket'."
- "Analyzes Figma design files and generates developer handoff documentation. Use when the user uploads a .fig file or asks for 'design specs'."

See the difference? Good descriptions tell Claude two things: what to do, and when to use it.

## The Three Use Cases

Anthropic identified three places Skills shine most:

**1. Document and Asset Creation**

Creating consistent output. Reports, designs, code, presentations.

Core technique: embed style guides and templates directly in the Skill. Quality checklists before final drafts. No external tools needed.

**2. Workflow Automation**

Multi-step processes that need to run the same way every time.

Core technique: step-by-step workflows with validation gates. Built-in review loops. Templates for common structures.

**3. MCP Augmentation**

If you've connected MCP servers (Notion, Linear, Slack, etc.), Skills add an intelligence layer.

Anthropic used a kitchen analogy I love:

MCP gives Claude the kitchen — tools, ingredients, equipment.

Skills give Claude the recipe — step-by-step instructions for creating value.

Without Skills, your users connect your MCP and ask "what now?" With Skills, workflows activate automatically.

## Writing Instructions That Work

After the frontmatter, write the actual instructions in markdown. Here's Anthropic's advice:

**Be specific and actionable:**

Bad: "Verify data before continuing."

Good: "Run `python scripts/validate.py --input {filename}` to check data format. If validation fails, common issues include missing required fields and date format errors (use YYYY-MM-DD)."

**Use progressive disclosure:**

SKILL.md focuses on core instructions. Move detailed docs to *references/* files and link to them.

**Include error handling:**

**Reference bundled resources:**

## Testing Your Skill

Three things to test:

**1. Triggering**

Does your Skill load when it should? Does it stay quiet when it shouldn't?

Test with obvious queries ("help me plan this sprint") and rephrased queries ("I need to create a project task"). Make sure it doesn't fire on unrelated topics.

**2. Functionality**

Does the Skill actually work? Do API calls succeed? Are edge cases handled?

Run the same request 3-5 times. Compare output stability.

**3. Performance**

Is it better with the Skill than without?

Anthropic's benchmarks: fewer clarifying questions, fewer API call failures, fewer token burns.

## The Fastest Way to Get Started

There's also Claude Code. Anthropic built in a skill-creator Skill. Available in both Claude.ai and Claude Code.

Just say: "Help me build a Skill for [your use case]"

It will:
- Generate SKILL.md with correct frontmatter
- Suggest trigger words
- Flag common issues
- Recommend test cases

You can build and test your first working Skill in 15-30 minutes.

### Common Mistakes

**Skill won't upload?** Your file isn't SKILL.md (case-sensitive).

**Skill doesn't trigger?** Your description is too vague. Add specific phrases users actually say.

**Skill triggers too often?** Add negative trigger words: "Do not use for simple data exploration."

**Instructions aren't being followed?** Instructions are too long or buried. Put key instructions at the top. Use "## CRITICAL" or "## Important" headings.

## The One Thing Most People Miss

Most people skip this:

Skills work across Claude.ai, Claude Code, Claude Coworker, and the API.

Build once, deploy everywhere.

Skills let you build execution infrastructure on top of LLMs.

The era of "just write a better prompt" is ending. Skills are how prompts become systems.

## Key Takeaways

- A Skill is just a folder with a SKILL.md file
- The description field determines when Claude loads your Skill
- Use progressive disclosure: frontmatter → instructions → reference files
- Three use cases: document creation, workflow automation, MCP augmentation
- Test triggering, functionality, and performance
- Build your first Skill in 30 minutes with skill-creator

## Where to Start

Pick a workflow you repeat every week.

Ask yourself: "Can I teach Claude to do the first 80%?"

If yes, that's your first Skill.

Build it today. You never have to re-explain that workflow again.
