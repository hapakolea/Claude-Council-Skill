# Claude Council

A Claude skill that puts your decision in front of seven expert personas. They argue, each one votes, and you get a verdict with a confidence score, three risks and five next steps.

[Install](#install) · [Example](#example) · [Famous decisions](#famous-decisions) · [Contribute](#contributing)

## The personas

| Persona | What they argue about | Sounds like |
|---|---|---|
| ⚔ Adversary | The one way this fails, told as a story | "That's not a plan. That's a hope." |
| 📈 Strategist | Market, timing, competition, return | "That's a feature, not a business." |
| 🔬 Scientist | How good the evidence is, and the cheapest test | "That's a hypothesis. Have you tested it?" |
| 🎨 Visionary | Whether you're asking the right question | "You're playing the wrong game entirely." |
| ⚙ Engineer | What breaks when you carry it out | "The hidden dependency here is..." |
| 🧘 Philosopher | Which goal is worth having, and who pays for it | "First principles: what is this actually for?" |
| ❤ Humanist | Whether the people involved can live with it | "What's the relationship cost of this decision?" |

Each persona file sets a voice, a bias and a blind spot. Every persona ends with a vote: FOR, AGAINST or CONDITIONAL. At least two must disagree with the final verdict, and the strongest dissenter gets the last word in a minority report.

Personas may not invent statistics. A number is either sourced, labeled as an estimate, or yours.

## Install

You need a Claude account on any plan, with code execution turned on (Settings → Capabilities).

1. Download this repository:
   ```bash
   git clone https://github.com/hapakolea/claude-council-skill.git
   ```
2. Make a ZIP of the inner `council` folder:
   ```bash
   cd claude-council-skill/claude-council-skill
   zip -r council.zip council
   ```
3. In Claude, open Plugins in the sidebar, choose Add, then Upload plugin, and pick `council.zip`. If your sidebar says Customize, go to Customize → Skills → + → Create skill → Upload a skill.
4. Start a chat and ask: "Should I freelance full-time or stay employed?"

For Claude Code and troubleshooting, see [INSTALL.md](claude-council-skill/INSTALL.md).

## Use it

Describe a decision in your own words. Phrases such as "Should I...", "Is this a good idea...", "Help me decide..." and "Stress-test this" start the Council. "Convene the Council" asks for it by name.

Details make the debate sharper. "Should I move to a new city?" gives the personas little to argue about. This gives them plenty: "I'm 29, in product management, and I have an offer in Austin that pays 20% more than my New York job. My partner works remotely. Should I move?"

You can also leave someone out: "Convene the Council, but skip the Philosopher."

The Council won't convene for a crisis or for grief. Claude answers those directly. For medical, legal and large financial decisions, the verdict names the professional to ask and the question to bring them.

## Example

<details>
<summary>"Should I quit my job to go full-time on my SaaS?"</summary>

```
═══════════════════════════════════════════════════════════════════
                         THE COUNCIL
     "Should I quit my job to go full-time on my SaaS?"
═══════════════════════════════════════════════════════════════════

⚔ THE ADVERSARY
Three months of building before talking to customers is exactly
backwards. You've invested enough time to feel attached to this idea,
but you still don't have one confirmed paying customer. Quitting now
doesn't solve that — it just adds financial pressure to a validation
problem. Show me 5 people who said "I would pay $X for this right now."
Without that, nothing else in this conversation matters.
STANCE: AGAINST — No one has paid yet; quitting adds pressure to an unvalidated idea.

──────────────────────────────────────────────────────────────────

📈 THE STRATEGIST
The market gap looks real — my rough read, not a sourced number, is a
multi-billion-dollar freelance finance market that's still growing. But
expense reporting might be the feature, not the product.
The strategic question isn't whether the market exists — it's whether
this is the right wedge. I want to give the context the Adversary skipped.
STANCE: CONDITIONAL — Only with a distribution plan and proof this is a product.

──────────────────────────────────────────────────────────────────

🔬 THE SCIENTIST
I don't know of a clean study here, so this is a rough estimate: for a
first-time solo founder selling to freelancers, expect $1K MRR to take a
year or more, and only a minority — maybe 1 in 5 — to reach $5K MRR within
two years. What's your Day-30 retention?
That's the only number that would update my probability estimate upward.
STANCE: CONDITIONAL — Only once retention or paying-customer data beats the base rate.

──────────────────────────────────────────────────────────────────

🎨 THE VISIONARY
Wrong question. Don't debate quit vs stay. What if this starts as a
concierge service? Charge $200/month, do the work manually, learn what
actually matters before you automate it. Build customers while employed.
Quit only when the decision is obvious — not courageous.
STANCE: CONDITIONAL — Run it as a concierge service; quit when revenue makes it obvious.

──────────────────────────────────────────────────────────────────

⚙ THE ENGINEER
The Visionary's approach is sound — but design the manual service like
it's a software spec from day one. Three months of solo development means
architectural decisions that made sense in week 2 will need undoing in
week 20. Freeze features. Instrument what you have. Find the one workflow
users actually need before building anything else.
STANCE: CONDITIONAL — Freeze features and find the one workflow users need first.

──────────────────────────────────────────────────────────────────

🧘 THE PHILOSOPHER
What does this mean to you beyond the outcome? Because if you're
optimizing for "successful business" — the others are giving you the
right advice. But if this is about autonomy, about building something
that's yours — you're making a different decision entirely. Get clear
on that first. And if it's the second, I part ways with the others:
five customers is the wrong test. Set a runway, pick a date, and go.
STANCE: FOR — If this is about owning your work, set a runway date and go.

──────────────────────────────────────────────────────────────────

❤ THE HUMANIST
You've been building nights and weekends for 3 months. What has that
cost? The people around you have been watching. Have you had the honest
conversation with your partner about what month 12 looks like when
growth is slower than expected and financial pressure is real?
That conversation matters more than anything else here.
STANCE: CONDITIONAL — Only after an honest talk with your partner about the hard months.

═══════════════════════════════════════════════════════════════════
                         THE VERDICT
═══════════════════════════════════════════════════════════════════

POSITION: CONDITIONAL — Do not quit yet. Run a 60-day concierge test
          while employed.
          Get 5 paying customers → then quit immediately.

CONFIDENCE: 74% — Strong market signals and founder conviction; drops
            to 50% if the partner conversation reveals real incompatibility.

CRITICAL RISKS:
  1. Validation Paralysis    — 60 days becomes an excuse to delay forever
  2. Undercapitalized Runway — quitting without 12 months expenses saved
  3. Feature Trap            — 3 months building = attached to wrong product

NEXT STEPS:
  1. Do 10 customer discovery interviews THIS week (not pitch — listen)
  2. Offer 3 freelancers a free 30-day manual concierge service
  3. Charge them after 30 days — even $50/month counts
  4. Have the "what does failure look like?" talk with your partner
  5. Set a hard decision date: 60 days from today, quit or pivot

MINORITY REPORT: ⚔ THE ADVERSARY
"I'd go further: nothing says freelancers will pay for this yet. Plan to
test the idea, not to quit — charge from day one. If nobody pays $20 for a
month of manual help, drop the idea, not the job."
═══════════════════════════════════════════════════════════════════
```
</details>

Full outputs:

| Question | Verdict | Confidence |
|---|---|---|
| [Quit my job for my SaaS?](claude-council-skill/examples/startup-decision.md) | CONDITIONAL: run a 60-day test first | 74% |
| [Take $130k plus 0.4% equity over a stable $160k?](claude-council-skill/examples/career-change.md) | CONDITIONAL: negotiate first | 68% |
| [Split our monolith into microservices?](claude-council-skill/examples/technical-architecture.md) | AGAINST: diagnose, then clean up | 88% |

## Famous decisions

| Decision | Verdict | Confidence |
|---|---|---|
| [Steve Jobs returns to Apple, 1997](examples/famous-decisions/jobs-return-to-apple.md) | FOR: rebuild it, don't rescue it | 79% |
| [Elon Musk buys Twitter for $44B](examples/famous-decisions/musk-buy-twitter.md) | AGAINST: the debt sinks the vision | 61% |
| [Mark Zuckerberg leaves Harvard, 2004](examples/famous-decisions/zuckerberg-harvard-dropout.md) | FOR: speed decides this market | 82% |
| [Netflix moves to streaming, 2007](examples/famous-decisions/netflix-dvd-to-streaming.md) | CONDITIONAL: build it, keep the DVDs for now | 76% |

To browse these four as a page, download the repository and open [docs/index.html](docs/index.html) in a browser.

## What's in the repository

```
claude-council-skill/
├── council/              the skill itself: SKILL.md, personas/, templates/
├── examples/             three full debates
├── INSTALL.md
├── CONTRIBUTING.md
├── VIRAL_STRATEGY.md     launch post drafts
└── LICENSE
examples/famous-decisions/
docs/index.html           demo page
```

## Contributing

New personas, new examples and sharper trigger rules are the most useful contributions. [CONTRIBUTING.md](claude-council-skill/CONTRIBUTING.md) has the persona template and the quality bar.

## Credits and license

Created by Hussain Ali. This is a modified copy of [itshussainsprojects/Claude-Council-Skill](https://github.com/itshussainsprojects/Claude-Council-Skill), under the [MIT license](claude-council-skill/LICENSE).

The Council is not responsible for the decisions you make after consulting it.
