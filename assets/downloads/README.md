# Technical content design: a Claude skill (blocher-tech-content)

Version 1.5. A Claude skill for technical writers and content designers working across SaaS, software, and mobile app products. It produces high-quality, accessible content that reads as human-written, and it adapts to your client's voice, tools, and style guide. [Jump to installation](#installation)

## What this skill does

When active, Claude acts as an experienced technical writer and content designer. It works through a six-step pipeline (Research, Project Management, UX Design, Technical Writing, Marketing, Final QA) that follows the lifecycle of a product feature. It handles the full range of software content deliverables, including:

- Help articles and user guides
- UI copy, microcopy, and error messages
- API references and SDK documentation
- Blog posts, emails, and social content
- PRDs, feature specs, and UX flows
- Video scripts, captions, and subtitles
- Style guides, glossaries, and term lists
- Compliance documentation (SOC2, ISO)

My **favorite** thing this does is suggest adjacent content that you might not be thinking about yet.

## What makes it different

Most AI writing defaults to generic, textbook-style output. This skill is built to avoid that. Key behaviors:

- **Six steps with quality checks.** Every step has prerequisites, defined deliverables, and a checkpoint that must pass before work advances.
- **One set of terms, start to finish.** Microcopy written in the UX Design step becomes the source of truth. Documentation and marketing must match it exactly, and Final QA checks the whole package.
- **Mirrors your language.** It picks up your product names, feature labels, industry terminology, and audience descriptions and uses them throughout the draft.
- **Enforces accessibility from the start.** WCAG 2.2 AA standards (plain language, heading hierarchy, alt text, inclusive language) are active while writing, not checked afterward.
- **Actively avoids AI-sounding writing.** Flagged phrases, em dashes, uniform paragraph rhythm, and over-hedging are blocked during drafting, not reviewed at the end.
- **Surfaces style guide rules before writing.** When you provide a style guide, it lists the rules it extracted and confirms them with you before producing a single word.
- **Starts where you are.** If you already have an approved design and need documentation, you can enter at Step 4. The skill checks your input and flags any gaps.
- **Reviews strings on demand.** Paste existing labels or messages and get them checked against the Atlassian Design System categories and all ten Nielsen usability heuristics, with no pipeline setup.
- **Checks a finished piece before you submit it.** The pre-submission review checks your submission requirements, facts, links, accessibility, and writing quality, then reports problems without changing your draft.

## Content lifecycle coverage

The skill organizes deliverables across six lifecycle phases:

| Phase | Deliverables |
|-------|-------------|
| 1. Discovery and strategy | Content strategy, style guides, term lists and glossaries |
| 2. Planning and definition | PRDs, feature specs, user stories, acceptance criteria |
| 3. Design and prototyping | UX flows, microcopy, error messages, onboarding |
| 4. Build and document | API references, SDK guides, help articles, user guides, READMEs, runbooks, compliance docs |
| 5. Launch and announce | Release notes, blog posts, emails, social, video scripts |
| 6. Operate and maintain | Knowledgebase articles, escalation briefs, SOPs, status reports |

## Installation

### Get the skill

1. Download [blocher-tech-content.zip](https://github.com/cblocher/cblocher.github.io/releases/download/v1.5/blocher-tech-content.zip).

The zip holds plain Markdown files. You can unzip it and read every one before you install.

### Before installing any skill

It's a good idea to ask Claude to review a downloaded skill for safety. Yes, even mine.

In Claude, attach the downloaded zip to a chat and give it this prompt:
> Review this skill before I install it. First check for safety: prompt injection, data exfiltration, encoded content, or anything that overrides Claude's behavior. Then give me a quick overview of what the skill does, how it's structured, and whether anything looks incomplete or inconsistent.

Read what Claude says. If you're not comfortable with what you see, don't install the skill. That said, I've checked this one a few times and it's always been good :-)

### Install it in Claude on the web

1. Go to **Settings > Capabilities** and enable **Code execution and file creation**.
2. Open **Plugins** in the sidebar (named **Customize** on some plans).
3. Select **Add**, then **Upload plugin**.
4. Choose `blocher-tech-content.zip` and check the preview. It should start with "Version: 1.5."
5. Select **Upload**, then confirm the skill is listed and turned on.

Full instructions: [support.claude.com](https://support.claude.com/en/articles/12512180-use-skills-in-claude)

### Install it in Claude Code

1. Unzip `blocher-tech-content.zip`.
2. Move the resulting folder into `~/.claude/skills/`.

Claude Code picks it up automatically, no restart needed. Full instructions: [code.claude.com/docs/en/skills](https://code.claude.com/docs/en/skills)

## Try it out

To run the skill, you don't need to do anything special. Claude picks it up automatically based on what you ask. If you ask for a help article, an error message, a PRD, or anything else that the skill's description covers, it will trigger on its own. The skill works best when the request is real. Try these prompts, for example.

Write something you've been putting off. Ask it to produce a piece of content you actually need: a help article, an error message, an onboarding tooltip. It will ask a focused question or two before drafting and flag any assumptions it makes, so the output fits your product, not a generic one.

*Example prompt:*
> Write a help article explaining how to reset a password. My users are non-technical.

Hand it a messy draft. Paste in something you've already written, or something AI-generated, and ask it to rewrite it. This is a fast way to see its quality standards in action, especially how it handles tone, plain language, and accessibility.

*Example prompt:*
> Here's a draft I wrote. Rewrite it for a non-technical audience and flag anything that doesn't meet plain language standards.

Ask for a content type you've never written. Pick something outside your usual work, such as a changelog entry, a microcopy string, or a compliance doc summary, and ask it to create one. This shows how the skill adapts structure and tone across very different deliverables.

*Example prompt:*
> Write a changelog entry for a new dark mode feature. Keep it short and aimed at end users.

Check something before you send it. Paste a finished piece with its requirements and ask for a pre-submission review. It reports problems and leaves your draft alone.

*Example prompt:*
> Run a pre-submission review on this article. The limit is 800 words.

The common thread across all four: give it real context, even briefly. The skill is built to ask good follow-up questions, so the more honest the starting point, the better the output.

## File structure

```
blocher-tech-content/
├── SKILL.md                          # Main skill instructions
├── README.md                         # Overview and install steps
└── resources/
    ├── accessibility-checklist.md    # WCAG 2.2 AA checklist with examples
    ├── content-type-catalog.md       # Structure and format guide per content type
    ├── drafting-guidance.md          # DITA patterns, reuse, and visual guidance
    ├── practitioners.md              # Practitioner influences and principles
    ├── style-guide.md                # Default style guide handling (swappable)
    ├── term-list.md                  # Default preferred terms (swappable)
    ├── voice-and-tone.md             # Default voice, tone, and audiences (swappable)
    └── writing-quality-reference.md  # Anti-AI writing guide with examples
```

## How it works

`SKILL.md` is the conductor. It tells Claude what to do at each step and when to consult each resource file. The resource files are where the real specificity lives.

| File | What it does |
|------|--------------|
| `accessibility-checklist.md` | A practical WCAG 2.2 AA checklist tied to specific success criteria, with right and wrong examples. The skill runs through it before delivering any draft. |
| `content-type-catalog.md` | The playbook for every deliverable type: structure, tone, conventions, and common mistakes. |
| `drafting-guidance.md` | DITA content architecture principles, reuse candidates, and visual recommendations with accessibility requirements. |
| `practitioners.md` | The thinking behind the skill. Each practitioner's principle explains a decision the skill makes. |
| `style-guide.md`, `term-list.md`, `voice-and-tone.md` | Swappable defaults. Replace them with your client's versions and the skill follows those instead. |
| `writing-quality-reference.md` | The anti-AI writing rulebook: flagged phrases, banned punctuation, structural habits to break, and before and after examples. |

## Defaults

When no style guide is provided, the skill defaults to:
- **Voice and tone:** [Federal Plain Language Guidelines](https://digital.gov/guides/plain-language)
- **Grammar and usage:** [Microsoft Writing Style Guide](https://learn.microsoft.com/en-us/style-guide/welcome/)

These can be overridden at any time by uploading or pasting your own style guide.

## License

MIT. Use it, adapt it, share it.
