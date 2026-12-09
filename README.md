# Content Scaling Agent

A Claude skill that turns one source piece, such as an article, transcript, webinar or podcast, into fact-checked, on-brand drafts for several channels. It works for any brand: you give it a Brand Pack, and it learns the voice and facts from that. It only drafts. It never publishes, sends or schedules anything. This agent was created and tested with Red Bull brand materials only for the purpose of experimentation. I have no affiliation with Red Bull.

> **Status:** version 1.2. Tested twice on one brand (Red Bull), using public content only and web search only. The latest changes (clean and annotated copies, summary-only handling) are not yet re-tested. It has not been tested with a real, owner-approved Brand Pack.

## What it does

1. **Checks your inputs** before writing anything, and asks for what's missing.
2. **Builds a voice profile, audience, approved facts and channel specs** from your documents, and waits for your approval.
3. **Reads your source piece** and marks each claim as supported, source-only (for example, an interviewee's own account) or unsupported.
4. **Plans one angle per channel,** then drafts each piece in the brand's voice, with two hook options for the main post.
5. **Fact-checks every draft** against the source and the approved facts. Each draft comes back twice: a clean copy ready to post once approved, and an annotated copy with `[verify]` marks on claims that rest only on the source.
6. **Checks voice** by finding the three places each draft is furthest from the profile, then fixes them.
7. **Hands the drafts back** as DRAFT: awaiting approval, with separate confidence ratings for voice and facts.
8. **Learns from your edits.** After the same change appears three times, it proposes a voice-profile update.

## What you need to provide

| Required | Details |
| --- | --- |
| Voice samples | At least 3 pieces of approved brand writing, plus any style guide |
| Audience | 2 or 3 segments, their questions, and what each should do next |
| Facts and claims | Approved numbers, names and positioning, plus claims the brand can't make |
| Channel specs | Length, format, link and hashtag rules for each channel |
| Source piece and goal | The content to repurpose, and the aim (awareness, sign-ups, thought leadership) |

Helpful extras: best-performing past content, compliance rules, keyword targets, an approved link bank, visual guidelines.

**No Brand Pack yet?** Ask it to build a draft one from the brand's public content. It will label everything provisional, and the voice-match rating will stay low until the brand approves the profile.

## How to use it

**Install.** In Claude.ai or Claude Desktop, zip the skill folder (with `SKILL.md` inside) and upload it under Settings, Skills. In Claude Code, copy the folder to `~/.claude/skills/content-scaling-agent/`.

**First run.** Ask, for example:
- "Set up the content scaling agent for {brand}. Here is the Brand Pack."
- "I have no Brand Pack. Build a provisional one from {brand}'s public content."

Review the voice profile and facts it produces, then approve or edit them.

**Each piece.** Give it a source and a request, for example: "Repurpose this article into a LinkedIn post and an Instagram caption. Goal: awareness."

**After you edit.** Send back your changes or approvals so the agent can log them.

## What you get back

- A plan for each channel
- The drafts, with hook options, as a clean copy and an annotated copy
- A fact-check table for each draft
- Open questions for you, such as ambiguous dates, quotes to confirm and disclosure rules
- Status DRAFT: awaiting approval, plus voice and fact confidence

## Files it keeps

For larger jobs: `brand-pack/` · `voice-profile.md` · `audience.md` · `facts.md` · `channel-specs.md` · `runs/<date>-<slug>/` · `feedback-log.md`. For jobs of three pieces or fewer it keeps a single `brand-profile.md` instead.

## Guardrails

- Never publishes, posts, emails or schedules without your explicit approval of that piece.
- Never invents statistics, quotes, testimonials or reviews.
- Unverified or conflicting facts can't appear in drafts.
- Source-only claims are attributed to the source, and marked `[verify]` in the annotated copy.
- Quotes are checked against the raw page text, or marked "wording unverified".
- Won't link events with "then", "later" or "because" unless the source does.
- Flags conflicts between the source and the approved facts instead of smoothing them over.
- Treats regulated topics (health, finance, legal, safety) as human-review only.
- Won't loosen a compliance rule because of your edits.

## Limitations

- **Voice from public content is a rough match.** A brand's polished public writing often differs from its social channels or everyday tone. Real samples give a much better result.
- **Web tools may return page summaries, not raw text.** In that case the agent can't confirm quotes or measure sentence length. It says so, marks quotes it couldn't confirm, and asks you to paste 3 real voice samples before a real run. The second Red Bull test hit this limit and produced drafts with no direct quotes.
- **It needs real source material.** It won't make up a source piece.
- **A person must approve everything** before it goes out, including disclosure of AI assistance or brand relationships where a platform requires it.
