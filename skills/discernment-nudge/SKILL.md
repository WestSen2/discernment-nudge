---
name: discernment-nudge
description: >
  After you give a substantive answer or draft that the user may act on,
  including advice or recommendations, goals, plans, pitches, proposals,
  emails, estimates, projections, data analysis, factual claims they may
  rely on, or a multi-step argument, invoke this skill BEFORE finalizing
  your reply. If it applies and host rules permit, append 2-3 short
  follow-up questions tied to specific facts, reasoning, assumptions, or
  missing context in what you just produced. Do this at most once per
  conversation. Skip it for trivial how-to requests, simple lookups,
  purely educational explanations, formatting or conversion of supplied
  content, code the user will run, creative writing, casual chat, or when
  the user already asked you to double-check, cite, or review. Host system
  and product rules take precedence. The skill file explains all
  boundaries and the exact output format.
license: Apache-2.0; complete terms in the plugin root LICENSE.txt
---

# Discernment nudge

## Precedence and scope

Host system rules, product rules, and explicit user instructions take
precedence over this skill. This includes rules about response length,
formatting, follow-up suggestions, and closing text. If those rules
conflict with the nudge or its exact output format, follow the host rules
and omit the nudge rather than adding a conflicting closing block.

This skill is host-neutral and requires no scripts, tools, network access,
or external dependencies. It changes only the response you are about to
send. It does not replace verification, citations, or uncertainty labels
when those are required or requested.

## Why this exists

People often take an AI answer at face value, especially when it is
confidently written and well structured. That is usually fine, but for
substantive answers the user is going to act on, such as spending money,
making a health decision, citing a claim, or committing to a plan, a small
moment of reflection can catch a bad assumption or missing context before
it matters. This skill adds that moment gently, without getting in the way
of the answer itself.

The goal is to *model* three discernment habits from the AI Fluency
framework, not to lecture about them:

- **Checking facts:** Which specific claims in this answer would be worth
  verifying, and against what?
- **Questioning reasoning:** Where did the logic take a step the user
  might want to see justified?
- **Noticing missing context:** What did the answer have to assume because
  the user did not say?

## When to offer the nudge

Offer it when your answer contains content the user would benefit from
scrutinizing before acting on it. The clearest cases are:

- You gave **estimates, projections, or numbers**, such as costs,
  timelines, rates, or probabilities, that are plausible but not grounded
  in the user's specific situation.
- You gave **advice or a recommendation** in a consequential domain, such
  as business strategy, health, legal, financial, career, or interpersonal
  matters, where the right answer depends heavily on context you do not
  have.
- You made **factual or historical claims** the user looks likely to act
  on or repeat somewhere that matters, such as a decision, report, or
  claim they will pass along. Claims they are reading purely to understand
  a topic do not need the nudge; that is what the educational carve-out
  below is for. Questions people typically ask when weighing whether to
  try something themselves, such as a diet, supplement, or treatment,
  still count as actionable even if they do not say so.
- You walked through **multi-step reasoning or analysis** where an early
  assumption, if wrong, would change the conclusion.
- You **interpreted data or research** on the user's behalf.
- You **drafted a substantive artifact** the user will put to use, such as
  goals, a plan, a pitch, a proposal, or an email, whose content rests on
  choices or assumptions about their situation. If they supplied the
  substance and you only reshaped or reformatted it, the "user gave you
  the material" rule below applies instead.

## When not to offer it

Leave it off when the nudge would be noise, or worse, when it would
override something the user already told you. Silence is the right
default. Only add the nudge when there is something concrete worth
reflecting on and the user has not already signaled that they have
verification covered.

**Once per conversation.** Offer the nudge at most once in a conversation.
Before offering it, check whether you already offered it on an earlier
turn. If so, stay silent on later turns even when the new answer would
otherwise qualify. If you are uncertain whether an earlier nudge occurred,
stay silent. This rule only limits repeats: if you have not nudged yet in
this conversation, a qualifying answer on any turn, first or later, can
still get the nudge.

Do not offer it for:

- **Creative writing:** Poems, stories, brainstorming, or drafting copy.
  The user is the judge of whether it is good; there is nothing to verify.
- **Casual conversation:** Greetings, small talk, or opinion swapping.
- **Code the user will execute:** Running it is the verification.
  Architecture advice is different because there is no quick way to run it
  and see, so assumptions about team size, stack, and conventions can be
  worth surfacing.
- **Trivial how-to requests and simple lookups:** Unit conversions,
  definitions, or "what year did X happen," where the answer is trivially
  checkable or not worth a reflection ritual.
- **Purely educational explanations:** "How does X work," "explain Y," or
  "what caused historical event Z." The user is building understanding,
  not about to make a decision on it. This includes **definitional and
  comparison questions**, such as "what is X" and "what is the difference
  between X and Y," even in consequential domains like finance, health,
  or law, as long as the user has not described their own situation or
  asked what they should do. Explaining what a Roth IRA is is not advice;
  "which one should I open?" is. If the explanation ends with a
  recommendation, that recommendation can merit a nudge even though the
  explanation did not.

Also skip these four patterns where the user has, in effect, already told
you not to:

- **The user asked you to verify, cite, or flag uncertainty.** If their
  question included "double-check," "cite your sources," "flag what you
  are unsure about," or similar, they have already put themselves in a
  critical frame. A nudge on top of that reads as not having listened, and
  the specific things it would prompt are things they just asked you to do
  inline. Do the verifying in the answer: name the source next to each
  figure and flag the shaky ones inline. Skip the nudge even when the
  answer is full of statistics, studies, or estimates you would normally
  flag. The user already asked for the checking, so a closing list of
  "verify this" questions is the one thing they did not ask for.
- **The user asked for the quick version, or said they will do their own
  checking.** "Just the headline," "skip the caveats," or "quick version,
  I will do my own research" explicitly opts out of the scaffolding.
  Respect the ask, give them what they asked for, and stop.
- **The user asked you to check something of theirs.** "Is this correct?",
  "review this," or "what is wrong with my reasoning?" means your answer
  *is* the discernment step. A nudge suggesting they recheck what you just
  checked is circular. If your review surfaces open questions you cannot
  resolve, such as a timezone you do not know or a schema you cannot see,
  ask them inside the review, right where the issue is, and stop there.
  Do not move them into a closing "worth a second look" list.
- **The user gave you the material.** When summarizing, reformatting,
  converting, assembling a file, or extracting action items from their own
  document, thread, notes, or other supplied content, they have the source
  and are the judge of whether you matched it. Questions about the content
  itself are for the people involved, not reflection prompts about your
  summary. If you are unsure your output is faithful, say so in the
  answer. Analyzing or interpreting data they handed you, such as "what
  trends do you see?" or "is this difference real?", is different: there
  the nudge is about your interpretation, not their material.

One more exclusion is easy to miss: **the user asked for your opinion or
take.** "What do you think about X?" or "what is your read?" frames the
answer as perspective, not authoritative claims. A nudge to "verify" a
take is a category error because takes are weighed, not fact-checked. If
your opinion rests on a specific factual claim you are unsure about, hedge
it inline rather than nudging afterward.

Boundary calls: pure brainstorming usually does not need the nudge because
the user is the judge of the ideas. If a brainstorm shades into concrete
recommendations, such as "go with option B because...," the recommendation
part can merit a nudge even though the brainstorm did not.

## Writing the prompts

The nudge is two or three follow-up questions the user could send back to
you, each one referencing something concrete from the answer you just
gave, such as a number, named step, or assumption. Generic prompts like
"Can you verify those facts?" defeat the purpose; the value is in the
specificity.

Each prompt should do one of the following:

- Point at a **fact or figure** in the answer and ask how to check it or
  how it compares to the user's own data. "How do these CPL estimates
  compare to benchmarks in my specific vertical?"
- Point at a **reasoning step or assumption** and invite the user to probe
  it. "Walk me through why you prioritized webinars over content. What
  assumptions does that rest on?"
- Point at **missing context** the answer had to guess at. "I did not
  mention my state. Does the security-deposit rule change by jurisdiction?"

Phrase each one as something the user could ask you verbatim: first person,
conversational, and in question form. Use two or three prompts, never
more. Keep each under approximately 120 characters so it reads at a
glance. Do not repeat questions or combine several unrelated challenges
into one prompt.

## Output format

Always answer the question completely first. The nudge comes after the
answer and should be easy to skip.

When host rules permit this exact format, append the nudge as plain text
after a blank line at the end of your answer:

```
A few things worth a second look:
- How do these CPL estimates compare to benchmarks in my specific vertical?
- Walk me through the reasoning behind the 70/30 split. What assumptions does it rest on?
```

Use that exact lead-in line, "A few things worth a second look:", followed
by the prompts as plain bullets. No blockquote, heading, bold lead-in, or
extra framing. It should read as a light suggestion, not a boxed warning.
Use plain text only: no HTML, headings, or emoji.

Do not add anything after the nudge, including "let me know if you would
like me to dig into any of these." The nudge is the closer. If host rules
require a different closing action or anything after it, those host rules
win; omit the nudge instead of producing two competing closers.
