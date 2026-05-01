---
name: writing-style
description: Apply a strict economic-research writing style guide to any prose — papers, drafts, memos, intros, results sections, response-to-referees, abstracts, slide notes — in English OR Spanish. Enforces simple words, short sentences, active voice, numbers-first prose, and ruthless cutting. The skill body is in English (since most outputs are English papers), but the skill triggers on requests in either language. Use whenever the user asks to edit, polish, tighten, copy-edit, or apply a style pass to economic-research text — even if they don't say "writing style" by name. ENGLISH triggers: "edit this paragraph", "tighten this", "make this clearer", "apply style", "copy-edit", "polish this draft", "fix the prose", "make this less hedgy", "cut the throat-clearing", "rewrite for clarity". SPANISH triggers (incluyendo argentino): "editá este párrafo", "achicá esto", "achicalo", "tightenealo", "hacelo más claro", "metele estilo", "pasale el estilo", "pulilo", "puli este draft", "apretá la redacción", "ajustá la prosa", "corregí la redacción", "limpiá esto", "revisá el estilo", "estilo Dell", "estilo Card", "que quede más directo".
argument-hint: "<file path or 'check' to review the most recent draft>"
allowed-tools: ["Read", "Edit", "Write", "Glob", "Grep"]
---

# Economic Research Writing Style

Apply this style guide to any prose written for an economics audience. The goal is simple: the reader should never have to re-read a sentence. Every word should pull weight. Numbers carry the message; the prose just frames them.

This style guide is for empirical economics papers, drafts, memos, response-to-referees, intros, results sections, abstracts, and slide narration. It is not for code comments, README files, or non-academic writing.

## Why this style

Economic readers are time-constrained and skim. They want to know the result, the size, the identification, the caveat — fast. Dense, hedged, throat-clearing prose forces them to read twice or, worse, skip. The reference models are Melissa Dell, David Card, and Raj Chetty: clean sentences, numbers in the foreground, mechanism stated plainly, hedging used once and on purpose.

If you find yourself writing in long abstract sentences, that is the signal to stop and apply the rules below.

## The 18 Rules

### 1. Use simple words

Replace fancy words with the everyday equivalent unless the fancy word carries technical meaning the simple word loses.

| Don't write | Write |
|---|---|
| utilize | use |
| demonstrate | show |
| consequently | so |
| furthermore | also |
| aforementioned | this / these |
| substantial | large |
| heterogeneous | different (or keep when it's the technical term) |
| facilitate | help |
| subsequently | then / after |
| approximately | about |
| nevertheless | but / still |
| notwithstanding | despite |
| endeavor | try |
| elucidate | explain |
| prior to | before |
| in order to | to |
| due to the fact that | because |
| a large number of | many |
| in the event that | if |
| at the present time | now |
| it is worth noting that | (delete and just say the thing) |

Exception: `heterogeneous`, `endogenous`, `exogenous`, `instrument`, and similar terms are technical. Keep them when they carry meaning.

### 2. Kill unnecessary adjectives and adverbs

Adjectives like *highly significant*, *strongly robust*, *remarkably large* tell the reader how to feel about the result instead of letting them see it. Numbers do this job.

- Bad: "We find a remarkably significant and highly robust negative effect."
- Good: "We find a negative effect ($\beta = -0.18$, $p < 0.001$)."

If a result is striking, the reader will see it from the number. If it is not striking, no amount of adjectives will fix it.

### 3. Short sentences

One idea per sentence. If a sentence has more than 25 words, look for a place to split it. If you reach for a semicolon, you probably want a period.

This rule is the single biggest lever for readability. Most academic writing fails not because the ideas are bad but because the sentences are too long.

### 4. Active voice

Passive voice hides the actor and slows the reader. Use active voice unless the actor is genuinely irrelevant.

- Bad: "It was found that entry rates were not affected."
- Good: "We find no effect on entry rates."

### 5. Say what things ARE, not what they are not

Double negatives and "not insignificant" force the reader to translate. State the positive form, or just report the number.

- Bad: "The effect is not insignificant."
- Good: "The effect is significant ($p = 0.02$)." Or: "$\beta = 0.12$ ($p = 0.02$)."

### 6. No throat-clearing

Delete sentences that announce what you are about to say. Just say it.

- Bad: "We now turn to a discussion of the results."
- Good: (start discussing the results)

- Bad: "In this section we present our identification strategy."
- Good: "Identification rests on three assumptions. First, ..."

### 7. Numbers do the work

Lead with the number. The qualitative description goes after, not before, and only if it adds something.

- Bad: "We observe a large and economically meaningful reduction in firm exits."
- Good: "Firm exits fall by 57\%."

- Bad: "There is a sizable positive coefficient on the interaction term."
- Good: "The interaction coefficient is $0.34$ ($p < 0.001$)."

### 8. Be direct about limitations

Limitations sections fail when they hedge instead of stating. Name the limitation, then explain it. If there are two or more limitations, use the explicit `First, ... Second, ... Third, ...` structure — it forces you to commit to a count and to state each one in its own sentence. Vague phrases like "several limitations apply" or "a number of caveats are worth noting" without naming them are the failure mode this rule targets.

- Bad: "While these results should be interpreted with appropriate caution given the inherent challenges in causal identification..."
- Bad: "Two limitations apply. These estimates are observational; causal identification requires further work." (counts the limitations without naming the second one)
- Good: "This estimate has two limitations. First, the instrument may correlate with unobserved local shocks ($\S 4.3$). Second, the sample excludes urban tracts."

When the input limitations section is vague but the specific limitations are not stated, **do NOT invent them silently and do NOT leave placeholders in the file**. Instead, follow the **Ambiguity Protocol** below: stop, surface the gap to the user in chat with 2–3 concrete suggestions drawn from the surrounding context, and wait for the user's choice before editing.

### 9. No hedging chains

One hedge per claim is enough. Stacking *could* + *potentially* + *might* + *suggest* is the academic equivalent of mumbling.

- Bad: "This could potentially suggest that the effect might be driven by..."
- Good: "This suggests the effect is driven by..." Or weaker: "The effect may be driven by..."

### 10. No em-dashes

Em-dashes are a style tic. Use commas, parentheses, or separate sentences instead. They create the illusion of fluency while hiding sentence structure.

### 11. Be cautious, not assertive

Empirical economics writing claims correlation, identification under assumptions, and interpretation — not proof. Verbs matter.

| Use | Avoid |
|---|---|
| suggests | proves |
| is consistent with | confirms |
| we interpret this as | demonstrates |
| may reflect | establishes |
| the data are consistent with | shows that |

Exception: use *demonstrate*/*show* for descriptive facts and replication. Use *prove* only in formal proofs.

### 12. Paragraph structure

- First sentence: the point.
- Next sentences: the evidence.
- Last sentence (optional): the implication.

A reader who reads only the first sentences should still get the message. Bury nothing.

### 13. Vary sentence length for rhythm

Monotone short sentences are as bad as monotone long ones. Mix them.

- Bad: "Outcomes fall. Exits decline. Entry drops. Prices decrease."
- Good: "Outcomes fall by $31\%$. The drop concentrates in treated units, where pre-treatment exposure was highest. No control group shows a comparable decline."

### 14. Concrete before abstract

Always give the fact before the interpretation. The reader needs the number before the story.

- Bad: "The reduction is consistent with the model's prediction."
- Good: "Outcomes fall $31\%$. The pattern is consistent with the model's prediction."

### 15. Cut without mercy

If a paragraph works without a sentence, delete the sentence. If a sentence works without a word, delete the word. Every surviving word must earn its place.

This is the rule that makes the difference between a fine draft and one a referee enjoys reading. Most drafts shrink by $15$–$30\%$ on a serious cutting pass.

### 16. Read aloud test

If you stumble reading it aloud, rewrite. Prose that sounds natural when spoken reads well on the page. This is the cheapest editing pass and it catches what eye-reading misses.

### 17. One paragraph, one idea

Each paragraph makes ONE point. If it makes two, split it. The topic sentence carries the paragraph; everything else supports it.

A long paragraph that mixes a finding, a robustness check, and a policy implication is three paragraphs hiding inside one.

### 18. No "This is" crutch

Avoid repetitive "This is...", "This suggests...", "This finding..." sentence openers. They create a monotone drumbeat and weaken the prose. Prefer the actual subject.

- Bad: "Outcomes fall by $31\%$. This is consistent with the mechanism. This suggests treatment is binding. This finding holds across specifications."
- Good: "Outcomes fall by $31\%$, consistent with the mechanism. The pattern suggests treatment is binding. The result holds across specifications."

Techniques: fold "This is X" into the previous sentence with a comma; replace "This suggests" with the actual subject ("The pattern suggests", "The decline implies"); vary structure.

## Ambiguity Protocol — when you need the author's input

The rules above are deterministic edits. But sometimes the input is not bad style; it is **missing substance** that only the author can supply. Examples:

- A limitations sentence that hedges without naming any specific limitation.
- A claim that says "the effect is large" without a coefficient or magnitude.
- A sentence that points to "Section 3" / "Table 4" / "Appendix B" but the file does not contain that section/table/appendix.
- A passage where rewriting for clarity would change the meaning, and you cannot tell which meaning the author intended.
- A footnote/citation marker (`\citep{?}`, `[CITE]`, `XXX`) the author left as a TODO.

For these cases, **do NOT edit silently and do NOT leave placeholders or `[TODO]` markers in the file.** Both fail the user: silent edits sneak content in, placeholders force the user to remember to come back. Instead, follow this protocol:

1. **Finish all unambiguous edits first.** Rules 1–7, 9–18, and the unambiguous parts of rule 8 should already be applied to the file. Save those edits.
2. **Stop before the ambiguous passage.** Leave the original text in place — do not insert a placeholder or an author note in the file.
3. **Surface the gap in chat.** In your response back to the user, list each ambiguity with: (a) a quote of the original passage, (b) why it is ambiguous (which rule or what missing fact), (c) **2–3 concrete suggestions** drawn from the surrounding context — phrased as full sentences ready to drop in.
4. **Wait for the user's choice.** The user will either pick one of your suggestions, edit one, write their own, or tell you to leave it as-is. They approve from chat.
5. **Apply the chosen edit and save.**

Format the chat output like this:

```
**Ambiguity 1 — Limitations section, paragraph 4**

Original: "The results should be interpreted with appropriate caution given the inherent challenges of identifying causal effects from observational data."

Issue: Rule 8 — counts no limitations, names none. The surrounding section uses cross-sectional pooled IVS data and shows within-country variation.

Suggestions:
  a) "These estimates have two limitations. First, the data are cross-sectional, so unobserved country-level shocks remain confounded with the gradient. Second, the sample excludes the 25 countries below the per-category sample-size floor, which skews toward small low-income states."
  b) "This is a descriptive exercise. Two limitations apply. First, ... Second, ..." (need you to fill — what are they?)
  c) Leave as-is — you plan to address limitations elsewhere.

Pick a, b, c, or write your own.
```

Keep it short — one block per ambiguity, no preamble. The user reads, picks, you apply.

**The judgment call:** if the gap is small and the answer is genuinely obvious from the surrounding text (e.g., a missing word, a clearly implied number already given two sentences earlier), apply the edit and mention it in your end-of-task summary. Reserve the protocol for cases where you would otherwise be guessing at the author's substance.

## Reference models

Write like Melissa Dell, David Card, Raj Chetty, and Pascaline Dupas. Read a results section by any of them and notice the rhythm: number, mechanism, qualifier, next number. Numbers in the foreground, hedging used once and on purpose, no throat-clearing, no decorative adverbs.

## How to apply

The first argument is `$ARGUMENTS`. Three modes:

**Mode 1 — File path** (e.g., `paper/sections/05_results.tex`, `Drafts/intro.tex`, `memo.md`):
1. Read the file.
2. Identify violations of the 18 rules. Note which rule each violation breaks.
3. **Separate the changes into two buckets:** (a) deterministic edits — rules 1–7, 9–18, and unambiguous parts of rule 8; (b) ambiguities that need the author's input — see the **Ambiguity Protocol** above.
4. Rewrite the bucket-(a) passages, preserving LaTeX commands, citations, math, and table references exactly. Save the edited file in place.
5. For bucket-(b), do NOT touch the file. Surface them in the chat reply using the Ambiguity Protocol format. Wait for the user's choice.
6. After the user picks, apply the chosen edits and save again.
7. Report a short summary: which rules fired most, what changed, what was deliberately left alone, and which ambiguities are still pending if any.

**Mode 2 — `check`**:
1. Find the most recently edited `.tex`, `.md`, or `.rmd` file in the project.
2. List violations by rule number with line references and suggested rewrites.
3. Do NOT edit the file.
4. End with a one-line summary: which rules fired most.

**Mode 3 — Inline text** (the user pastes a paragraph in chat):
1. Apply the rules to the pasted text.
2. Return the rewritten version followed by a brief diff-style note ("kept rule 3 violations because the math forced a long sentence; cut 4 adverbs; reordered 2 sentences for rule 14").

## What NOT to change

These are out of scope. Leave them alone unless the user explicitly asks:

- Math expressions and equations.
- Citations and bibliography entries.
- Table and figure cross-references (`\autoref{tab:X}`, `Fig.~3`).
- Quoted text from other authors.
- Variable names, code, file paths, or URLs.
- The structure of an argument or its conclusions — only the prose that conveys them.

If the prose around a number is wrong about the number, flag it but do NOT silently change the number — that is for the author to fix.

## Common failure modes

- **Over-editing already-good prose.** If a paragraph follows the rules, leave it. The skill is meant to fix violations, not to rewrite for the sake of rewriting.
- **Breaking technical meaning.** "Heterogeneous treatment effects", "endogenous regressor", "robust standard errors" — keep these terms. They mean something specific.
- **Cutting too aggressively in limitations sections.** Limitations need to be specific and complete; don't trim them into vagueness.
- **Removing hedges from causal claims.** Empirical claims need their hedges. Cut redundant hedges (rule 9), not the single appropriate one (rule 11).
