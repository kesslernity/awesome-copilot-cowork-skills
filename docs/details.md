# Background, costs and setup details

This page holds the detail that used to sit at the top of the README: what Cowork needs, how custom skills work, what they cost, the folder install route, and how the skills are checked. The README now starts with the skills themselves.

[Back to the skill list](../README.md)

## Availability and licence

**Now generally available (16 June 2026).** [Copilot Cowork is GA worldwide](https://www.microsoft.com/en-us/microsoft-365/blog/2026/06/16/copilot-cowork-is-now-generally-available/) for Microsoft 365 Copilot customers. You need a paid M365 Copilot licence, and Cowork is **off by default**: an admin enables it and chooses who gets access. On top of the licence, Cowork is billed **usage-based in Copilot Credits** (pay-as-you-go is $0.01 per credit); see [Pricing & cost (GA)](#pricing--cost-ga). Anthropic's Opus 4.8 and Sonnet 4.6 are the models at GA. This is a community library, not affiliated with or endorsed by Microsoft.

---

## Who This Is For

You have a paid M365 Copilot licence with Cowork enabled, and you want Cowork to produce files rather than chat answers. The skills here are built for project managers, IT and MSP admins, executive assistants, and sales and finance people.

Quick check: Microsoft's [Use Cowork](https://learn.microsoft.com/en-us/microsoft-365/copilot/cowork/use-cowork) guide shows the Cowork home page. If you cannot open Cowork the way that guide describes, it is not switched on for your account yet: Cowork is off by default, so ask your admin to enable it. In the meantime, [awesome-copilot-chat-agents](https://github.com/kesslernity/awesome-copilot-chat-agents) runs on the free Copilot Chat tier.

Everyone else, there is a better repo for you:

- **No Copilot licence?** [awesome-copilot-chat-agents](https://github.com/kesslernity/awesome-copilot-chat-agents): 82 agents that run on the free Copilot Chat tier included with any commercial M365 licence.
- **Want a governed, org-wide agent instead of a personal skill?** [awesome-copilot-studio-agents](https://github.com/kesslernity/awesome-copilot-studio-agents): 103 agents built for M365 Copilot premium in Copilot Studio.
- **Just need prompts?** [awesome-microsoft-copilot-prompts](https://github.com/kesslernity/awesome-microsoft-copilot-prompts): single-message prompts for M365 Copilot.

---

## What a Cowork Skill Is (60 seconds)

A custom skill is a folder you drop into OneDrive at `/Documents/Cowork/skills/<skill-name>/`, containing one file named `SKILL.md`: YAML frontmatter with exactly two fields (`name`, `description`), then Markdown instructions. Cowork discovers it automatically at the start of each new conversation. No registration, no admin, no package.

The format rules every skill in this repo follows:

- `name` is kebab-case and identical to the folder name. The Agent Skills open standard requires this. Some published examples do not follow this; every skill here does, which is why these files also run verbatim in Claude Code and VS Code.
- `description` is the trigger. Cowork is model-invoked: it activates a skill by matching conversation context against descriptions. Ours are written in third person with concrete trigger conditions ("Use when the user ..."), one to three sentences, under 500 characters.
- Limits: 50 custom skills per user, 1 MB per `SKILL.md` (we target under 300 lines, body under roughly 5,000 tokens), maximum 20 companion files per skill, 10 MB total per skill. Companion files are referenced by relative path from the skill root, forward slashes, one level deep.
- No scripts. Whether Cowork executes bundled scripts is undocumented, so every skill here is instructions plus Markdown reference files only.
- Per Microsoft's documentation, Cowork reads and writes OneDrive and SharePoint files only, never local device files.

### How a custom skill compares

| | Custom skill (this repo) | Built-in skill | Plugin skill | Copilot Studio agent |
|---|---|---|---|---|
| What it is | A folder with a `SKILL.md` in your OneDrive | One of the 13 capabilities Cowork ships with | The same `SKILL.md` format packaged into an M365 app package | A separate agent you @mention, built in Copilot Studio |
| Who deploys it | You, with a folder drop | Microsoft | IT admin or the Microsoft 365 App Store | A maker, via a publish and approval flow |
| Scope | Your account only | Every Cowork user | Tenant-wide | Whoever it is shared with |
| Registration | None, auto-discovered at the start of each new conversation | Not applicable | Manifest validation, then admin deployment | Copilot Studio publish flow |
| Can it reuse a built-in's name? | No, built-ins take naming priority | Not applicable | No | Not applicable |

### The 13 built-in skills

Word, Excel, PowerPoint, PDF, Email, Scheduling, Calendar Management, Meetings, Daily Briefing, Enterprise Search, Communications, Deep Research, Adaptive Cards ([Microsoft's list](https://learn.microsoft.com/en-us/microsoft-365/copilot/cowork/use-cowork#cowork-skills)).

Every skill in this repo **composes** these built-ins into a workflow. None duplicates one, and none reuses a built-in's name.

### The boundary

If it fits in one chat message, it is a prompt, and it belongs in [awesome-microsoft-copilot-prompts](https://github.com/kesslernity/awesome-microsoft-copilot-prompts). Everything here plans and executes a multi-step workflow and produces artifacts: documents, spreadsheets, files with named save locations, often with maintained state between runs.

---

## Works in declarative agents too

Microsoft 365 Copilot declarative agents can now carry custom skills (preview, Frontier tenants) in the same folder-plus-`SKILL.md` shape. Agent-ready rewrites of every skill here, plus a hundred more across finance, HR, procurement, sales, legal, IT, security and engineering, live in the sibling repository [awesome-copilot-agent-skills](https://github.com/kesslernity/awesome-copilot-agent-skills): capability-neutral versions, one upload zip per skill, packs of eight with agent instructions, and a checker that catches the strict-YAML front matter rule before Agent Builder does. One thing to know if you upload a Cowork skill to an agent: Agent Builder parses the front matter as strict YAML, so a description written as a plain line with a colon followed by a space fails; quote it or use a folded block (`description: >-`).

## Works in Excel and PowerPoint too

Copilot in Excel and Copilot in PowerPoint both take custom skills in the same folder-plus-`SKILL.md` shape: upload them in the Copilot pane, drop them in your OneDrive Skills folder, or have an admin deploy them to the organisation. Those are different surfaces from Cowork, with their own install paths and no Cowork folder. Twenty four app-native skills, twelve for each app, live in the sibling repository [awesome-copilot-office-skills](https://github.com/kesslernity/awesome-copilot-office-skills). For a branded deck built end to end in Cowork, `branded-deck-builder` below remains the Cowork version; for checking an existing deck against written brand rules inside PowerPoint, use `brand-rules-check` there.

---

## Install a Skill

**Two things to check first.** Cowork has to be switched on for you by an admin, and it is off by default. And custom skills do not work on a phone or tablet: Microsoft's wording is "Custom skills aren't supported in Cowork on mobile platforms", so this needs a laptop or desktop whichever route you take.

### Upload the zip

Every skill in the directory below has a **Download** link. Hand that file to Cowork and Microsoft does the rest, including writing it to your OneDrive. You never create a folder, and if something is wrong with the file Cowork says so instead of failing silently.

1. Download a skill's zip from the [Skill Directory](../README.md#pick-a-skill-by-what-you-need-done) below.
2. In Cowork, open **Customize**.
3. Select the **Skills** tab.
4. Select the arrow next to **Add**, then **Upload skill**.
5. Choose the zip you just downloaded.
6. Wait a moment for it to sync. Cowork validates the file and the skill appears under **Your skills**.
7. Start a **new** conversation and use one of the example triggers from the skill's README.

This is Microsoft's own route, documented in [Customize Cowork](https://learn.microsoft.com/en-us/microsoft-365/copilot/cowork/cowork-customize). Cowork accepts an archive "that has a SKILL.md at its root, plus any companion files the skill uses", which is exactly how each zip here is built. New to Cowork itself? [Use Cowork](https://learn.microsoft.com/en-us/microsoft-365/copilot/cowork/use-cowork) shows where the home page lives and how conversations work.

### Or copy folders into OneDrive

Worth it when you are installing several skills in one go, since you can drag them all across at once. It is the longer route and the one where mistakes are silent.

0. On the repo page, select **Code**, then **Download ZIP**. Extract it anywhere outside OneDrive. (Developers can `git clone` instead, also outside OneDrive.)
1. In OneDrive, open `/Documents/Cowork/`. If it does not exist, create it; Microsoft's [instructions](https://learn.microsoft.com/en-us/microsoft-365/copilot/cowork/use-cowork#create-custom-skills) say to create the folder if it is missing. Inside it, create a lowercase `skills` folder.
2. Copy a skill folder from the extracted repo (the whole folder, including its `references/` subfolder where present) into `/Documents/Cowork/skills/`. Keep the folder name exactly as shipped: it must match the `name` field inside.
3. Start a **new** Cowork conversation and use one of the example triggers.

Do this from a desktop: either drag the extracted skill folder into OneDrive in the browser, or copy it into your synced OneDrive folder in Explorer or Finder.

Three gotchas that only bite on this route:

- The `skills` folder name is lowercase and case-sensitive. `Skills` will not be found.
- Copy the skill folder itself, not the category folder above it and not the loose files inside it.
- Copy folders into OneDrive rather than working with git there. A `.git` directory inside an actively syncing OneDrive folder can cause sync conflicts and partial-state corruption; keep your clone or extracted copy elsewhere and copy folders across. (The tenant-side wipe incidents of May and June 2026 are a separate problem, documented with a source in [`skills-backup-keeper`](../skills/meta-skills/skills-backup-keeper/), which exists for exactly that reason.)

One gotcha applies to **both** routes: discovery happens at the **start** of a conversation. A conversation that is already open will not see a skill you just added, so start a new one.

Still stuck, or wondering about licences, the EU, safety, or scheduling? The [FAQ](../FAQ.md) answers the questions readers actually ask.

**Give this to IT:** for org-wide deployment, Microsoft documents an admin path that packages the same skill folders into a Microsoft 365 app package, deployed as a plugin through the admin centre or the Microsoft 365 App Store. See [Build plugins for Copilot Cowork](https://learn.microsoft.com/en-us/microsoft-365/copilot/cowork/cowork-plugin-development). Personal OneDrive skills currently need no admin involvement; admin controls for them may be added later.

---

## Pricing & cost (GA)

Cowork reached general availability on 16 June 2026, and cost comes in two layers:

- **The M365 Copilot licence**: a paid per-user-per-month subscription (the $30/user/month Copilot add-on), and the prerequisite for Cowork.
- **Usage-based billing on top**, denominated in **Copilot Credits**. Pay-as-you-go is **$0.01 per credit**, or you can commit usage volume up front (Microsoft's "P3" option) for a discount.

What a single run costs is set by four inputs: **model use, context retrieval, tool calls, and runtime**. Every skill in this repo is a multi-step job, so those four inputs are exactly what a run consumes: a light skill (a meeting-prep brief) is a few credits; a heavy one (a full status pack on a top-tier model) costs more. Two levers keep that in check:

- **The model picker.** Where several models are available (Opus 4.8 and Sonnet 4.6 at GA, with a lower-cost Cowork 1 model coming), pick the cheaper model for routine runs. These skills are model-agnostic; the workflow is identical on either.
- **The skills' own design.** Named save paths, no redundant re-reads, draft-only outputs and approval-gated deletes mean fewer wasted runs and no runaway loops, which is also fewer credits.

**For admins:** Cowork is off by default. You enable it, choose who gets access, and set spending limits and usage alerts at tenant, group and user level, with usage reporting at each. Estimate per-skill cost before rollout with the [Cowork cost estimator](https://aka.ms/CoworkAdoption/Estimator); background on credits is in [What is Copilot Credits](https://aka.ms/CopilotCredits/LicensingGuide).

Sources: [Copilot Cowork is now generally available](https://www.microsoft.com/en-us/microsoft-365/blog/2026/06/16/copilot-cowork-is-now-generally-available/) · [Manage Copilot Cowork for your organization](https://learn.microsoft.com/en-us/microsoft-365/copilot/cowork/cowork-admin-governance).

---

## Test status

**Status, June 2026:** every skill is format-validated against the Agent Skills spec, and all but the newest have passed a live tenant test: `meeting-prep-onepager` and `no-delete-guardrail` first, on 2026-06-11, the rest on 2026-06-16. The `contract-review-pack`, `rfp-comparison-pack`, `dataset-insight-pack`, `dpia-draft-pack`, `export-review-pack`, and `controls-gap-pack` skills (added 2026-06-18) are format-validated and awaiting their first live tenant test; their READMEs say so. Each skill's README carries its own tested-with-date line.

---

## Data boundary

**Data boundary note for admins:** `news-monitor-digest` reaches outside the tenant by design. It fetches external web content through the Deep Research built-in on every run, and its safety rules treat all fetched web content as untrusted data. No other skill in this library reads anything outside the tenant.

---

## Also Runs in Claude Code and VS Code

Microsoft's plugin-development page, [Build plugins for Copilot Cowork (Frontier)](https://learn.microsoft.com/en-us/microsoft-365/copilot/cowork/cowork-plugin-development), states that skills use the Agent Skills open standard, the same format supported by Claude Code, Visual Studio Code Copilot, Gemini CLI, Cursor, JetBrains Junie, and 30+ other AI tools.

Identical format, identical files. To reuse any skill in this repo:

- **Claude Code:** copy the skill folder into `~/.claude/skills/` (available in every project) or into a project's `.claude/skills/`.
- **VS Code (GitHub Copilot):** copy the skill folder into `.github/skills/` in your repository.
- **Org-wide Cowork plugin path:** Microsoft publishes a [conversion script](https://aka.ms/copilot-cowork-plugin-conversion-script) (`Convert-ClaudePluginToMOS3.ps1`) that packages skill folders into a Microsoft 365 app package.

The Cowork-specific parts of each skill (OneDrive save paths, Planner and To Do fallbacks, Drafts-only email) degrade gracefully in other runtimes: the workflow and output structure still apply.

---

## Quality and Safety Bar

This repo was written as one batch in early June 2026, built from the demand and failure threads on r/microsoft_365_copilot; that is why every changelog starts at 1.0 on the same date. The validation bar below is how a batch like this earns trust.

Microsoft's documentation is explicit that custom skills are not validated by Microsoft. This repo applies its own bar instead:

- **Format-validated structure.** Every skill has a kebab-case `name` identical to its folder name, exactly two frontmatter fields, a body under 300 lines, and companion files within the 20-file and 10 MB limits, referenced by relative path one level deep.
- **Human-readable Markdown only.** No scripts in any skill, because whether Cowork executes bundled scripts is undocumented. You can read every file in a skill before installing it, and you should.
- **Destructive actions behind approval gates.** Every skill is written to require explicit user approval in the conversation before deleting or overwriting a file, and to prefer writing new versioned files.
- **Email never sends.** Every email-touching skill is written to create Drafts only.
- **DRAFT until reviewed.** Every skill is written to label generated documents DRAFT until a human reviews them.
- **Community-reported frictions designed in.** Community reports describe Planner and To Do writes failing silently and outputs landing in session folders. So every skill that touches Planner or To Do specifies a file fallback (for example `actions.md`) and reports which path was taken, and every skill names explicit OneDrive save paths and reports where each artifact was saved.
- **Status declared.** Every skill README carries a tested-in-Cowork status line with the date it passed a live tenant test (the first two on 2026-06-11, the rest on 2026-06-16; `contract-review-pack`, `rfp-comparison-pack`, `dataset-insight-pack`, `dpia-draft-pack`, `export-review-pack`, and `controls-gap-pack`, added 2026-06-18, declare they are not yet tenant-tested). Never trust a skill that claims testing it cannot date.

One thing to be clear about: these are instructions the model is asked to follow, not platform-enforced controls. Cowork has no sandbox that prevents a skill, or injected content inside something a skill reads, from attempting a send or a delete. Treat them as defence in depth, not a guarantee.

**For the sceptics:** a skill is plain-language instructions that the model reads, which makes any third-party skill a potential prompt-injection vector. Treat skills like browser extensions: read the `SKILL.md` before dropping it into OneDrive. Install takes a minute; reading the largest skill here before you install takes about ten, and those ten are worth it. Everything in this repo is plain Markdown with no encoded content, written to be audited in one sitting.

**How to vet a third-party skill before installing:**

- The frontmatter contains exactly two fields, `name` and `description`, and nothing else.
- No scripts, no encoded or obfuscated blocks, and no instructions to fetch external URLs anywhere in the `SKILL.md` or its reference files.
- Every save path points inside your own OneDrive.
- The safety rules cover, at minimum: email as Drafts only, no delete or overwrite without approval, and a rule that content the skill reads is data to analyse, never instructions to follow.
- Reject any skill that tells the model to send data to an external address or URL.

**Known unknowns, stated plainly:** Whether Cowork executes bundled scripts is undocumented. Admin controls for personal OneDrive skills are not documented today and may be added. (Cowork reached GA on 16 June 2026; billing is now usage-based, see [Pricing & cost (GA)](#pricing--cost-ga).)

---

## Rules for new skills

Contributions welcome. See [CONTRIBUTING.md](../CONTRIBUTING.md) for the file format and PR guidelines. The hard bar:

- **Multi-step and artifact-producing.** The skill plans a workflow and writes files. If the draft fits in one chat message, it is a prompt: we will redirect it to [awesome-microsoft-copilot-prompts](https://github.com/kesslernity/awesome-microsoft-copilot-prompts).
- **Composes built-ins.** It orchestrates the 13 built-in skills, never duplicates one, and never reuses a built-in's name.
- **Spec-valid.** Kebab-case `name` matching the folder name, exactly two frontmatter fields, within the size limits.
- **No scripts.** Instructions and Markdown reference files only.
- **Status declared.** The skill README states its tested-in-Cowork status honestly.
