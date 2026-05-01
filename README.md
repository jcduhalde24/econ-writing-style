# econ-writing-style

A [Claude Code](https://claude.com/claude-code) skill that enforces a strict writing style guide for empirical economics prose — papers, drafts, memos, response-to-referees, abstracts, slide notes. Triggers on requests in **English or Spanish**.

The goal is simple: the reader should never have to re-read a sentence. Every word pulls weight. Numbers carry the message; the prose just frames them.

The reference models are Melissa Dell, David Card, Raj Chetty, and Pascaline Dupas — clean sentences, numbers in the foreground, mechanism stated plainly, hedging used once and on purpose.

---

## What the skill does

Applies 18 deterministic rules to economic-research prose:

1. Use simple words (`utilize` → `use`, `consequently` → `so`, `prior to` → `before`, ...)
2. Kill unnecessary adjectives and adverbs (`remarkably significant`, `highly robust`)
3. Short sentences (>25 words → split)
4. Active voice
5. Say what things ARE, not what they are not (no `not insignificant`)
6. No throat-clearing (`We now turn to...`)
7. Numbers do the work (lead with the coefficient)
8. Be direct about limitations (name them with `First, ... Second, ...`)
9. No hedging chains (`could potentially suggest that ... might`)
10. No em-dashes
11. Be cautious, not assertive (`suggests` not `proves`)
12. Paragraph structure (point → evidence → implication)
13. Vary sentence length for rhythm
14. Concrete before abstract (number first, then story)
15. Cut without mercy
16. Read aloud test
17. One paragraph, one idea
18. No "This is..." crutch

Plus an **Ambiguity Protocol**: when the input is missing substance the author needs to supply (vague limitations, missing numbers, dangling cross-references), the skill stops, surfaces the gap to the user in chat with 2–3 concrete suggestions, and waits for approval — it never silently fabricates content or leaves placeholders in the file.

See [`SKILL.md`](./SKILL.md) for the full guide.

---

## Install

Drop the skill into your Claude Code skills directory:

```bash
# Linux / macOS
mkdir -p ~/.claude/skills/writing-style
curl -L https://raw.githubusercontent.com/jcduhalde24/econ-writing-style/main/SKILL.md \
  -o ~/.claude/skills/writing-style/SKILL.md
```

```powershell
# Windows (PowerShell)
$dst = "$env:USERPROFILE\.claude\skills\writing-style"
New-Item -ItemType Directory -Force -Path $dst | Out-Null
Invoke-WebRequest `
  -Uri https://raw.githubusercontent.com/jcduhalde24/econ-writing-style/main/SKILL.md `
  -OutFile "$dst\SKILL.md"
```

Or just clone and copy:

```bash
git clone https://github.com/jcduhalde24/econ-writing-style.git
cp econ-writing-style/SKILL.md ~/.claude/skills/writing-style/SKILL.md
```

The skill is now available in any Claude Code session — global scope, no per-project setup needed.

---

## Use

Three modes, all triggered by natural language. You don't need to call the skill by name.

### Mode 1 — Edit a file in place

```
> apply writing style to paper/sections/05_results.tex
> polish the intro at Drafts/intro_v3.tex — there's too much hedging
```

In Spanish:

```
> metele estilo a Drafts/martin_two_channels.tex
> achicame paper/sections/01_introduction.tex, está re Latin
```

The skill reads the file, applies deterministic edits, saves it. For ambiguous passages (e.g. limitations that name no specific limitation), it leaves the file untouched and asks you in chat with 2–3 concrete suggestions you can pick from.

### Mode 2 — Inline text

Just paste a paragraph in chat:

```
> metele estilo a esto: The pooled education × democracy gradient
> hides two patterns. The IVS data support a two-channel reading...
```

The skill returns the rewritten paragraph plus a short note on what changed and why.

### Mode 3 — `check`

Read-only review of the most recently edited prose file:

```
> writing-style check
```

Returns a list of violations by rule number with suggested rewrites — no edits.

---

## Examples

See [`examples/before.tex`](./examples/before.tex) and [`examples/after.tex`](./examples/after.tex) for a side-by-side of a typical Results paragraph before and after the skill.

The before is full of throat-clearing, passive voice, hedging chains, em-dashes, and decorative adjectives — the kind of prose that wastes the reader's time. The after is roughly half the length and leads with the number.

---

## Trigger phrases (any language)

The skill's description tells Claude when to fire. It triggers on:

**English:** *edit this paragraph, tighten this, make this clearer, apply style, copy-edit, polish this draft, fix the prose, make this less hedgy, cut the throat-clearing, rewrite for clarity*

**Spanish (incluyendo argentino):** *editá este párrafo, achicá esto, achicalo, hacelo más claro, metele estilo, pasale el estilo, pulilo, puli este draft, apretá la redacción, ajustá la prosa, corregí la redacción, limpiá esto, revisá el estilo, estilo Dell, estilo Card, que quede más directo*

You don't have to memorize these. Any request that asks Claude to edit, polish, tighten, or apply a style pass to economic-research text will fire the skill.

---

## What the skill will NOT do

It is opinionated about what is in scope and what is not:

- It does not change math, citations, table cross-references, quoted text, or filenames.
- It does not invent specific limitations the input did not name. Per the Ambiguity Protocol it asks you instead.
- It does not edit code comments, READMEs, or non-academic writing.
- It does not over-edit prose that already follows the rules. Restraint is a feature.

---

## Adapting it for your domain

The skill is calibrated for empirical economics. To adapt it for a different field:

1. Edit the **Reference models** section in [`SKILL.md`](./SKILL.md) — replace Dell/Card/Chetty with the field's clearest writers.
2. Edit Rule 11 — the `Use / Avoid` verb list reflects econ's epistemic norms (correlation, identification, interpretation). Other fields will draw the line differently.
3. Update the trigger description in the YAML frontmatter to match how researchers in your field talk.

Most rules (1–7, 9–10, 12–18) generalize to any quantitative academic writing.

---

## License

MIT. See [`LICENSE`](./LICENSE).

If you publish a paper after using this skill, no attribution required — but I'd love to hear about it.

---

## Author

Juan Cruz Duhalde · UCEMA / Princeton
[`Jcduhalde24@ucema.edu.ar`](mailto:Jcduhalde24@ucema.edu.ar)

Built iteratively with Claude Code's `skill-creator` workflow. Three iterations of subagent testing across real paper drafts (homicide policy, education–democracy) refined the rules and the Ambiguity Protocol.
