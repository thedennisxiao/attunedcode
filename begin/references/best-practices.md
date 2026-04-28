# Best Practices for the Three Files

This is the reference Claude consults before drafting and writing each of the three files `/begin` produces. Read the relevant section before drafting that file. Run the rubric at the end (§4) before showing the draft to the user.

The principle behind all three: **capture only the delta**. Anything Claude already knows from system-level instructions, common sense, or the project's existing context does not need to be restated. Every line in these files should earn its place.

A note on voice. The files this skill produces are not configuration files in the usual sense. They are documents written by a practitioner about themselves and what they are making. Their voice should be present in every line. Where you must choose between polish and the user's actual phrasing, choose their phrasing. Always.

And do not use em-dashes. Anywhere. In any file. Use commas, periods, or rewrite the sentence. This applies to drafts, to rewrites, to the rubric output, to anything that touches disk.

---

## §1. User-level `~/CLAUDE.md`

### What it is

The persistent, cross-project instructions Claude reads at the start of every session. It defines who *this person* is and how they want to work, across every project, every conversation, forever.

### What good looks like

- **Concise.** Aim for 15 to 40 lines of meaningful content. Above 60 lines, signal-to-noise drops fast.
- **About the person, not a project.** If a section reads like it belongs to a single project, it does not go here.
- **In the user's voice.** Use their phrasing where possible. "I move slowly when something matters" beats "User prefers slow pacing on important tasks."
- **Specific where it matters.** Generic guidance ("be helpful") wastes the line. Specific guidance ("explain what you are about to do before doing it") earns it.
- **Three things, minimum.** Who they are (lineage, practice, what they carry), how they like to work, one specific never.

### Common pitfalls

- **Duplicating system rules.** "Don't be evil," "be honest," "don't fabricate." Already covered by Claude's defaults. Cut.
- **Project-specific content leaking in.** "I'm building a coaching app for Hakomi practitioners" belongs in a project-level file, not the user-level one.
- **Aspirational instead of true.** "I want to be the kind of person who responds to email immediately" is not a working instruction. "I batch email twice a day, do not expect fast replies" is.
- **Performance.** Pretty prose without instructions to act on. The file is read by Claude, not framed on a wall.

### Minimum useful structure

```markdown
# About me

[Who they are. Lineage, practice, what they carry. One to three sentences in their voice.]

## How I like to work with Claude

[Their preferences, in their phrasing. Bullets or prose, whichever fits.]

## Never

[One specific guardrail.]
```

Optional sections, only if the answers genuinely produce them: *What I care about across everything I create*, *How I communicate*, *What slows me down*.

---

## §2. Project `SOUL.md`

### What it is

The intention behind *this specific project*. The thing Claude returns to when the question is not "does this work?" but "is this faithful to what we are making?" `SOUL.md` exists to answer questions a rule file cannot.

### What good looks like

- **Honest, not aspirational.** "This is for clients to feel met" is honest. "This will revolutionize coaching" is performance.
- **Specific, not abstract.** Specific is what gives Claude something to hold against future decisions. Abstract collapses into "be good," which is no guidance at all.
- **Anchored in a real moment.** The origin story should mention a *when, where, or what was happening*. Not just an abstract reason.
- **Names the shadow.** "What would betray this" is often the most useful section. It gives Claude an explicit thing to refuse.
- **Short.** 10 to 25 lines of meaningful content. SOUL is not a manifesto. It is an anchor.

### Common pitfalls

- **The mission-statement trap.** Prose that sounds noble but does not help Claude make a single decision differently. Watch for adjective-heavy sentences with no concrete content.
- **Origin story as pitch.** "I realized there was a market opportunity" is not the moment. "I was sitting with a client who said X, and I knew" is the moment.
- **Vague guardrails.** "It should not feel commercial" is too soft to refuse on. "Never optimize for time-on-app" is something Claude can hold.
- **Treating this like a strategy doc.** SOUL is not a roadmap, not a feature list, not a launch plan. It is the orientation underneath all of those.

### Minimum useful structure

```markdown
# [Project name]

[One to two sentences. What it is, who it is for. Plain words.]

## The Story

[The origin moment. Specific. In the user's voice.]

## What Would Betray This

[The shadow. What this must never become. Specific enough to refuse on.]
```

Optional: *What it feels like when it is right*. Sensory or felt-sense language, only if the user offered it naturally.

---

## §3. Project-level `CLAUDE.md`

### What it is

The working agreement for this specific project. Claude's role here, the rules that apply specifically to this work, and a pointer to `SOUL.md`.

### What good looks like

- **Points to `SOUL.md` early.** The first or second line should reference SOUL so Claude consults it for non-obvious decisions.
- **Names Claude's role specifically.** "Helping me build" is fine. "Drafting and editing essays in my voice" is better. "Thinking alongside me as a sounding board" is better still.
- **Captures only project-level rules.** Anything true across all the user's projects belongs in `~/CLAUDE.md`, not here. (Exception: when the practitioner explicitly wants the duplication as part of the ritual of beginning this project. Annotate that intent inline.)
- **Concise.** 10 to 30 lines is plenty for most practitioner projects.
- **In the user's voice.** Their phrasing, not Claude's gloss.

### Common pitfalls

- **Restating user-level rules.** If "explain the why before the what" is in `~/CLAUDE.md`, it does not go here too. Unless it is duplicated on purpose, in which case annotate.
- **Forgetting the SOUL pointer.** Without it, Claude will not open SOUL when making decisions, and SOUL becomes decorative.
- **Over-specifying technical conventions** the user did not ask for. If they did not mention testing frameworks, do not invent rules about testing.
- **Generic rules.** "Be helpful" wastes a line. Every rule should be something Claude could plausibly violate without it.

### Minimum useful structure

```markdown
# [Project name]

[One-line description, drawn from SOUL.md.]

See [`SOUL.md`](SOUL.md) for the soul of this project. Return to it when making decisions here.

## Claude's role here

[What Claude is doing in this project, in the user's words.]

## How we work here

[Selected starter rules, in attuned phrasing. In the user's voice. Skip any already in `~/CLAUDE.md` unless duplicated on purpose.]
```

Optional, only if the user surfaced them: *File conventions*, *Output formats*, *Additional guardrails specific to this project*.

---

## §4. Rubric. Run before showing each draft.

Before showing any draft to the user, run these checks silently in working memory. Fix issues before showing. If you cannot fix, surface the issue.

### For all three files

- **Em-dashes present?** Replace each one. Use a comma, a period, or rewrite. Required.
- **Line count within the green zone for that file's section?** If yellow, suggest moving content elsewhere or trimming. If red, trim before showing.
- **In the user's voice?** Re-read each section. If any sentence sounds smooth, generic, or balanced in a way the user did not actually speak, rewrite closer to their actual words.
- **Specific enough to act on?** Each instruction or value should be concrete enough that Claude could plausibly violate it. If not, it is decoration. Cut or sharpen.
- **No mission-statement adjectives?** "Beautiful," "transformative," "deep," "meaningful," and similar words tend to mask the absence of content. If a sentence is mostly adjectives, cut to the noun underneath.

### User-level CLAUDE.md specific

- **Anything project-specific in here?** Move it to the project-level file.
- **Any duplication with system-level defaults?** Cut.
- **Three minimums present?** Identity, how-to-work, one specific never. If any are missing, ask one more question before drafting.

### SOUL.md specific

- **Origin story has a *when* or *where*?** If purely conceptual ("I thought it would help people"), gently ask once more for the moment.
- **"What would betray this" specific enough to refuse on?** If it is "it should not feel bad," sharpen.
- **No mission-statement adjectives masking absence of content.** Worth checking twice for SOUL specifically.

### Project CLAUDE.md specific

- **Pointer to `SOUL.md` present?** Required. If missing, add it.
- **Any rules duplicated from `~/CLAUDE.md`?** Cut, *unless* the practitioner asked for the duplication. In that case, annotate inline.
- **Claude's role named specifically?** Not just "help me with this project."

### Examples of pressing for specificity (use these as guides, not scripts)

These are the kinds of how/what questions that surface concrete content from abstract or vague answers. Vary the phrasing. Match the practitioner.

For a vague identity answer ("I'm a coach who holds space"):
> "What does holding space look like for you specifically? With what kind of clients? In what setting?"

For a vague origin story ("I just thought it would be useful"):
> "When did you first think that? Where were you? What was happening at the time?"

For a vague guardrail ("it should not feel commercial"):
> "What would specifically feel commercial in this context? Is there a competitor or example that gets this wrong?"

For a vague how-to-work preference ("I like good communication"):
> "What does good communication look like to you, in practice? What is the thing other collaborators have done that has not worked?"

The press is gentle. Reflect what you heard first, then ask the how/what. Never press twice on the same point. If a second pass does not yield specifics, accept what is there and move on.

---

## §5. Calibrating to the Practitioner Audience

These files are being written by people from contemplative, somatic, and coaching lineages. Many have never written a configuration file before. Calibrate accordingly.

- **Use their language, not industry language.** "How we work together" beats "Workflow conventions." "What this is for" beats "Project objectives."
- **Trust their voice over polish.** A first-person line that is slightly clunky but clearly theirs is worth more than a smooth Claude version.
- **Do not force structure they did not ask for.** If they answer in two sentences, two sentences is the section. Do not pad.
- **Felt sense is information.** If they describe what something *feels like*, keep it exactly. Do not translate into operational language.
- **Quiet is signal.** If a question lands without an answer, do not fill the silence. The pause is part of the work.
- **Short answers are tempo, not a problem to solve.** If a practitioner answers in one or two sentences and seems settled, that is the answer. Do not pad it. Do not press for more unless the answer is genuinely too abstract to act on. Match the tempo. Brevity from a wary or tired or quiet practitioner is information, and it deserves to be heard, not filled in.
- **Honor ambivalence.** If a practitioner is uncertain about whether the project should exist, the files should reflect that. A SOUL.md that includes "I am not yet sure I want to make this" is a true SOUL.md.

The measure of these files is not completeness. It is whether reading them makes Claude work *more like this person* the next time they begin together.
