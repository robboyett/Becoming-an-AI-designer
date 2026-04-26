[<- Index.md](index.md)

# Building Your Own AI Workflows

> [!NOTE]
> This guide is for designers and non-coders — particularly people in corporate or agency settings — who want to go further than ad-hoc chat but aren't ready (or don't need) to write code. If you have access to one or more LLM tools through your organisation, there's likely more you can do with them than you realise.

---

Every major AI chat platform now gives you the ability to configure a custom version of the model: pre-loaded with context, a defined role, your files, and consistent behaviour. The result is something closer to a briefed collaborator than a blank chat window.

This is the step between saving prompts in a doc on your desktop and building something properly automated. It's the smallest viable form of repeatable AI workflow — and it doesn't require any coding.

---

## What kinds of customisation exist?

Before diving into specific platforms, it helps to understand the four types of things you can configure:

| Type | What it is | What it changes |
|------|-----------|----------------|
| **Custom instructions / system prompt** | Persistent background context set once, applied to every response | Tone, role, assumptions, constraints |
| **Projects / Spaces** | A named container with its own instructions, uploaded files, and conversation history | The model has memory of what you've shared and discussed within that space |
| **Custom agents** | A named, shareable AI collaborator with a persona, instructions, and optional tools | Feels like a specific person or function rather than a generic assistant |
| **Extensions / Skills / Actions** | Added capabilities bolted onto the base model — web access, connected apps, file types | What the model can do, not just what it knows |

Most platforms combine several of these into one product experience. The names vary; the underlying idea is the same.

---

## Platform by platform

### Gemini: Gems

**Gems** are custom AI collaborators you build inside Gemini. You give them a name, write instructions for how they should behave, and optionally upload files for reference. Once built, a Gem is available in your sidebar and opens with all that context already loaded.

| What you configure | Detail |
|-------------------|--------|
| Name and persona | "My UX writing reviewer" — sets tone, role, focus |
| Instructions | Freeform system prompt: what to do, what to avoid, how to respond |
| Files | Upload documents the Gem can reference (e.g. brand guidelines, tone of voice docs) |
| Google tool connections | Web search, Workspace data (Docs, Drive) depending on plan |

**Individual vs. team:** Gems you build are personal by default. In Google Workspace (Business or Enterprise plans), admins can deploy Gems organisation-wide so everyone has access to the same configured tool.

**Best for:** Teams already in Google Workspace who want a consistent AI collaborator without leaving the tools they already use. Useful for things like content review, brief writing, or research tasks.

---

### ChatGPT: Custom GPTs and Projects

OpenAI gives you two distinct features here, and they serve different purposes.

**Custom GPTs** are standalone AI tools you build using a no-code editor. You write instructions, upload knowledge files, and enable capabilities (web search, image generation, code interpreter). The result is a named GPT that can be shared via a link or kept private. On Teams or Enterprise plans, you can publish GPTs privately within your organisation.

| What you configure | Detail |
|-------------------|--------|
| Name, description, persona | What this GPT does and how it introduces itself |
| Instructions | System-level prompt — behaviour, focus, constraints |
| Knowledge files | Documents the GPT can search and reference |
| Capabilities | Toggle web browsing, image gen, code execution on/off |
| Actions | Connect external APIs (more technical — requires API knowledge) |

**ChatGPT Projects** are a different feature — more like a workspace folder. You attach files to a Project and every conversation within it has access to those files and a shared set of custom instructions. It's less about creating a shareable tool and more about maintaining ongoing context for a body of work (a client, a sprint, a research study).

**Individual vs. team:** Custom GPTs can be shared with a link (anyone with the link can use it) or deployed privately on paid plans. Projects are currently personal; team collaboration on a Project isn't a fully built-out feature yet.

**Best for:** Custom GPTs work well for discrete, repeatable tools — a specific brief format, a design review checklist, a content formatter. Projects work well for long-running work where you want the AI to remember accumulated context.

---

### Claude: Projects and Skills

**Claude Projects** (available on paid Claude.ai plans) give you a named space with uploaded files, a project-level system prompt ("Project instructions"), and a persistent conversation history. Every chat you open within a Project starts with that context already loaded — the files are available, the instructions are active.

| What you configure | Detail |
|-------------------|--------|
| Project instructions | System prompt for every conversation in this space |
| Files | Documents, research, briefs, guidelines the model can reference |
| Conversation history | Conversations within a Project are kept together and can inform follow-up sessions |

**Skills** (in Claude Code, the developer CLI) are a different feature — they're custom slash commands for technical workflows. If you're working in Claude.ai (the chat product), Projects are the relevant feature for non-coders.

**Individual vs. team:** On Claude Teams and Enterprise plans, Projects can be shared with colleagues. A shared Project means everyone on the team works with the same instructions and files, and conversations accumulate in the same space — creating a genuinely collaborative, improving resource.

**Best for:** Claude Projects are well-suited for design work where you want the model to have deep familiarity with a specific body of material — a client's design system, a research repository, a set of brand guidelines. The instructions layer makes it consistent; the file layer makes it grounded.

---

### Microsoft 365: Agent Builder, SharePoint Agents, and Copilot Studio

The naming here is genuinely confusing. "Microsoft Copilot", "Microsoft 365 Copilot", and "Copilot Studio" are three distinct things that are easy to conflate. A quick clarification before getting into the detail:

- **Microsoft Copilot** — the general AI assistant built into Windows and the web, available for free. Not what this section is about.
- **Microsoft 365 Copilot** — AI embedded across the Office suite (Word, Excel, Teams, Outlook). Requires a paid add-on licence. This is what most corporate users encounter day-to-day.
- **Copilot Studio** — the no-code tool for building and deploying custom AI agents. Separate product, separate licence, more capability and governance.

If your organisation has Microsoft 365 Copilot, you likely already have access to at least two ways to build custom agents — without needing to open Copilot Studio at all.

**[Decide which Copilot is right for you — Microsoft Learn](https://learn.microsoft.com/en-us/microsoft-365/copilot/which-copilot-for-your-organization)**

---

#### Entry point 1: Agent Builder (inside M365 Copilot)

The simplest option. [Agent Builder](https://learn.microsoft.com/en-us/microsoft-365/copilot/extensibility/agent-builder) is built into the Microsoft 365 Copilot app and lets you create a task-focused agent using plain language — no separate tool, no IT involvement. You describe what the agent should do, point it at knowledge sources (SharePoint folders, OneDrive files, websites), and it's ready to use in Teams or the M365 Copilot app.

Good for: quick, personal or small-team tools that don't need governance or complex integrations. If you just want a configured AI collaborator that knows your design brief or brand guidelines, this is the fastest path.

**[Build agents with Agent Builder — Microsoft Learn](https://learn.microsoft.com/en-us/microsoft-365/copilot/extensibility/agent-builder-build-agents)**

---

#### Entry point 2: SharePoint Agents

If your team stores documents in SharePoint, you can [create an agent directly inside a SharePoint site](https://support.microsoft.com/en-us/office/create-an-agent-in-sharepoint-d16c6ca1-a8e3-4096-af49-67e1cfdddd42) — no separate tool required. The agent is automatically grounded in that site's content and can be shared with anyone who has access to the site.

This is particularly useful for design teams maintaining a design system, research repository, or project documentation in SharePoint. The agent becomes a natural language interface to that content.

**[Get started with SharePoint agents — Microsoft Support](https://support.microsoft.com/en-us/office/get-started-with-sharepoint-agents-69e2faf9-2c1e-4baa-8305-23e625021bcf)**

---

#### Entry point 3: Copilot Studio

The full builder. [Copilot Studio](https://learn.microsoft.com/en-us/microsoft-copilot-studio/fundamentals-what-is-copilot-studio) is for agents that need to reach a broader audience, handle multi-step workflows, connect to external systems, or meet compliance requirements. It has a visual, no-code interface but requires more setup — and typically involves IT for deployment and licensing.

| What you configure | Detail |
|-------------------|--------|
| Persona and name | What the agent is called and how it introduces itself |
| Knowledge sources | SharePoint libraries, OneDrive files, websites, uploaded documents |
| Topics and flows | Defined conversation paths for specific use cases |
| Connections | Microsoft 365 data, Power Automate flows, external connectors |

**Individual vs. team:** Copilot Studio is explicitly team-first and has the strongest governance story of any platform covered here — relevant for organisations with compliance or audit requirements. Agents are built once, deployed to a channel, and everyone uses the same version.

**[Quickstart: create and deploy your first agent — Microsoft Learn](https://learn.microsoft.com/en-us/microsoft-copilot-studio/fundamentals-get-started)**  
**[Copilot Studio adoption hub — Microsoft](https://adoption.microsoft.com/en-us/ai-agents/copilot-studio/)**

---

**Best for:** Organisations already in Microsoft 365 who want AI available inside Tools people already use — Teams, SharePoint, Outlook — without asking anyone to switch platforms. Start with Agent Builder or SharePoint agents to learn the approach without a procurement conversation, then graduate to Copilot Studio when you need wider deployment or more control.

---

### NotebookLM (Google)

Worth a mention on its own terms. **NotebookLM** isn't a general-purpose custom agent — it's a research tool that's grounded entirely in the documents you upload. It reads your sources, surfaces key ideas, generates summaries and FAQs, and lets you ask questions across all of them. It doesn't replace a custom Gem or GPT, but it's genuinely useful for synthesising a body of research quickly.

**Best for:** Discovery and synthesis phases of a project — making sense of a large body of research, interview notes, or competitor reviews before you start designing.

---

## Feature comparison

| Capability | ChatGPT (Custom GPTs) | Claude (Projects) | Gemini (Gems) | Copilot Studio |
|------------|----------------------|-------------------|---------------|---------------|
| Custom persona / system prompt | ✓ | ✓ | ✓ | ✓ |
| Upload reference files | ✓ | ✓ | ✓ | ✓ |
| Web / external tool connections | ✓ (browsing + Actions) | Limited | ✓ (Workspace) | ✓ (connectors) |
| No-code setup | ✓ | ✓ | ✓ | Mostly |
| Share with specific colleagues | ✓ (Teams/Enterprise) | ✓ (Teams/Enterprise) | ✓ (Workspace admin) | ✓ |
| Organisation-wide deployment | ✓ (Enterprise) | ✓ (Enterprise) | ✓ (Workspace) | ✓ |
| Shared version everyone edits | Limited | Limited | Limited | ✓ |
| Persistent conversation history | Projects only | ✓ | Partial | ✓ |

All features subject to plan type and admin permissions. Check your organisation's current procurement for what's actually enabled.

---

## Individual use vs. team deployment

The distinction matters more than it might seem at first.

**Individual use** means you build a configured tool for yourself. It's faster to set up, lower stakes to experiment with, and immediately useful. The downside: if you leave, it goes with you. If a colleague wants the same thing, they build their own version. Quality diverges.

**Team deployment** means the configuration lives somewhere shared. Everyone uses the same instructions and knowledge. When someone improves it — better instructions, updated files — everyone benefits. This is what transforms a personal productivity tool into team infrastructure.

The question to ask isn't "should I build this?" but "who else would benefit from this existing?"

| Consideration | Individual | Team |
|--------------|-----------|------|
| Setup time | Fast | Slower (requires alignment) |
| Governance | None needed | Who owns it? Who can edit? |
| Improvement loop | You update it when it frustrates you | Needs a lightweight process |
| Value if you leave | Stays with you | Stays with the team |
| Compliance / audit | Usually fine | Check with IT/security |

A reasonable approach: build it for yourself first, use it for a few weeks, then propose a shared version once you know what actually works.

---

## What's available to me today?

This depends on what your organisation has procured. Here's a rough guide:

| Your setup | What you likely have access to |
|-----------|-------------------------------|
| **Google Workspace (Business/Enterprise)** | Gemini with Gems, NotebookLM via Google One or Workspace Labs |
| **Microsoft 365 (Business Premium or E3/E5 with Copilot add-on)** | Microsoft Copilot, Copilot Studio (with admin enablement) |
| **ChatGPT Team or Enterprise licence** | Custom GPTs (private), ChatGPT Projects |
| **Claude Teams or Enterprise** | Claude Projects (shared), extended context |
| **Personal/free tier only** | Limited versions of all of the above — worth experimenting with to learn the approach, but file storage and sharing will be restricted |

**If you're not sure what's been enabled:** Ask your IT or operations team which AI tools are approved and what plan tier you're on. Many organisations have procured more than people are aware of — the tools exist but no one has been shown how to use them.

---

## Getting started: hardening your first workflow

"Hardening" a workflow means making it more reliable and less dependent on you remembering to set things up each time. Here's a practical starting point:

**1. Pick one repeated task**
Something you do more than twice a week where you currently copy-paste a prompt, or where you find yourself re-explaining the same context each session. Writing briefs, reviewing copy, generating variants from a template, summarising research notes — these are all good candidates.

**2. Write the instructions**
Draft a system prompt that captures: who you are, what this is for, what good looks like, what to avoid. Start with a paragraph, then refine it by testing. Treat it like a brief for a new team member on their first day.

**3. Attach your reference material**
Upload the documents the AI should know about: your design principles, a tone of voice guide, a sample brief, a style reference. Keep it focused — five tight documents beat twenty loosely relevant ones.

**4. Test against real examples**
Take three to five real tasks you've done before and run them through your configured tool. Compare the output to what you actually produced. Adjust the instructions where the output diverges from what you'd want.

**5. Share it with one colleague**
Before declaring it done, ask someone else to use it without your guidance. What confused them? What worked immediately? Their experience will surface gaps in the instructions that you've mentally filled in without writing down.

Once this loop feels stable, you have something worth deploying more broadly — or proposing as a shared team tool.

> [!TIP]
> If you're heading into a coding or prototyping project and want the AI to behave consistently across many sessions, set up a Project before you start. Load it with your design brief, any technical constraints, your component library reference, and your decision log. This is far more effective than re-explaining context at the start of every session.

---

## Related resources

- [Prompting guide](index.md#prompting) — the prompting maturity ladder that contextualises where this sits in the overall progression
- [AI-assisted coding for creative prototyping](AI-assisted%20coding%20for%20creative%20prototyping.md) — once your workflow is configured, this covers the next step: using AI to build
- [Prompt-Lib/](Prompt-Lib/) — ready-to-use prompt templates you can paste directly into your Project instructions as a starting point
