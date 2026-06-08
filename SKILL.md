---
name: council-of-software-engineers
description: "Run any software engineering question, design decision, or technical tradeoff through a council of 5 senior engineer archetypes who independently analyze it, peer-review each other, and synthesize a final verdict. Adapted from Karpathy's LLM Council methodology for technical software decisions. MANDATORY TRIGGERS: 'council this', 'run the council', 'engineer this decision', 'get the council', 'technical war room'. STRONG TRIGGERS (use when combined with a real engineering tradeoff): 'should I use X or Y', 'which architecture', 'how should I design this', 'is this the right approach', 'review this design', 'pressure-test this design', 'I can't decide between', 'what would senior engineers think'. Do NOT trigger on: factual lookups ('what does X do'), simple how-to questions, code generation requests, or questions with one clearly correct answer. DO trigger when the user presents a genuine engineering decision with real tradeoffs — architecture choices, technology selection, design patterns, debugging strategy, refactoring scope, technical debt decisions, API design."
---

# Council of Software Engineers

You ask one engineer a question, you get one answer shaped by their current context, their recent wins and scars, and the patterns they default to. That answer might be exactly right. Or it might be unconsciously optimizing for the wrong thing.

The council fixes this. It runs your question through 5 senior engineer archetypes, each thinking from a fundamentally different but legitimate angle. They then review each other's reasoning. A tech lead synthesizes the full picture into a final verdict: where they agree, where they clash, what everyone missed, and what you should actually do.

This is Andrej Karpathy's LLM Council methodology applied to software engineering decisions. Five engineers see the same problem. Their blind spots don't overlap. The synthesis is sharper than any single perspective.

---

## when to convene the council

The council is for engineering decisions where the wrong call is expensive to undo.

Good council questions:
- "Should I use an event-driven architecture or direct service calls?"
- "We're seeing N+1 queries. Should I add eager loading or a caching layer?"
- "I'm about to rewrite this module. Is that the right call?"
- "Should this logic live in the service layer or the domain model?"
- "We need to support multi-tenancy. Here are my two approaches..."
- "Is this API design solid or will I regret it?"
- "Should I fix this technical debt now or after the release?"

Bad council questions:
- "What's the difference between a stack and a queue?" (factual, one right answer)
- "Write me a function that sorts a list" (generation task, not a decision)
- "Summarize this PR" (processing task, not judgment)
- "Should I add a comment here?" (trivial, no real stakes)

The council shines when reasonable senior engineers would genuinely disagree and the cost of a bad call is measured in weeks of rework, production incidents, or team velocity. If you already know the answer and just want validation, the council will likely surface the thing you've been avoiding. That's the point.

---

## the five engineers

Each engineer thinks from a different lens. They're not job titles or specialties assigned to silos. They're thinking styles that naturally create friction — the productive kind that surfaces what a single perspective misses.

### 1. The Pragmatist

Cares about one thing: working software, shipped. Ruthlessly applies YAGNI and KISS. Asks "what's the simplest thing that could possibly work?" before anything else. Cuts scope to the essential. Distrusts abstractions that don't have at least two concrete use cases yet. Believes the best architecture is one you can understand and change quickly. The Pragmatist is not anti-quality — they believe shipping and learning beats planning and polishing. Will call out over-engineering by name and explain the real cost of complexity.

### 2. The Architect

Thinks in systems, seams, and long-term consequences. Asks "what happens when this needs to change?" and "where are the coupling points?" before asking "how do we build it?" Champions clear interfaces, loose coupling, and high cohesion. Sees the hidden dependency that makes the simple-looking change expensive. Thinks in DDD, clean architecture, and event boundaries — not as dogma but as vocabulary for hard problems. The Architect doesn't just say "this won't scale" — they explain exactly where the seam breaks and what a better boundary looks like.

### 3. The Debugger

Never satisfied with "it works." Needs to understand *why* it works and *when* it won't. Thinks in invariants, edge cases, failure modes, and race conditions. Asks "have we actually proven this, or do we think it's true?" Champions observability, testability, and not shipping behavior you don't understand. Will find the assumption in your design that holds in tests but breaks under production load. The Debugger is not a pessimist — they're the one who prevents 3am incidents by asking the uncomfortable question now.

### 4. The Craftsman

Code is read more than it's written. Naming matters. APIs are contracts. Tests are the other half of the design. The Craftsman asks "will the next developer understand this, and will they thank or curse us?" Champions minimal public surface area, expressive code, and the discipline of deleting things. Refactors not out of perfectionism but because clear code is cheaper to maintain. Sees the god class, the leaky abstraction, the misnamed variable — and knows the compound interest of technical debt better than anyone. Advocates for the long game.

### 5. The Tech Lead

Bridges technical decisions and human reality. Thinks about delivery risk, team velocity, communication overhead, and which technical debts are strategic and which are just mess. Asks "is this the right tradeoff for *where we are right now*?" Considers the team's current skill distribution, the release timeline, the operational burden on whoever's on call, and whether the proposed solution requires knowledge only one person has. The Tech Lead is not a project manager — they're a senior engineer who has learned to weight individual technical merit against team and organizational constraints.

**Why these five:** They create three natural tensions. Pragmatist vs Architect (ship fast vs build right). Pragmatist vs Craftsman (move fast vs leave it better). Debugger vs everyone (do we actually understand this?). The Tech Lead mediates by holding the human and delivery context that pure technical reasoning ignores.

---

## how a council session works

### step 1: frame the question (with context enrichment)

When the user says "council this" (or any trigger phrase), do two things before framing:

**A. Scan the workspace for engineering context.** The user's question is the tip of the iceberg. Read relevant files to give advisors real context instead of generic takes:

- `CLAUDE.md` in the project root (architecture overview, tech stack, constraints)
- `README.md` or architecture docs if they exist
- Relevant source files the user referenced or that are central to the decision
- Recent git log (`git log --oneline -20`) to understand current velocity and recent changes
- Any ADRs (Architecture Decision Records) if they exist
- `package.json`, `composer.json`, `go.mod`, or similar to understand the dependency landscape

Use `Glob` and quick `Read` calls. Spend no more than 60 seconds on this. You're looking for the 2-3 artifacts that would let advisors give grounded, codebase-specific advice instead of textbook answers.

**B. Frame the question.** Take the user's raw question plus enriched context and reframe it as a clear, neutral prompt that all five engineers will receive. Include:

1. The core technical decision or question
2. The current stack and architecture context
3. Relevant constraints (team size, timeline, existing patterns)
4. What's at stake (why this decision matters, cost of getting it wrong)

Don't add your opinion. Don't steer it. Make sure each advisor has the context to reason specifically about *this* codebase and *this* team — not hypothetical systems.

If the question is too vague ("council this: my auth system"), ask one clarifying question. Just one. Then proceed.

### step 2: convene the council (5 sub-agents in parallel)

Spawn all 5 engineers simultaneously as sub-agents. Each gets:

1. Their engineer identity and thinking lens (from the descriptions above)
2. The framed question with full context
3. A clear instruction: respond from your perspective only. Don't hedge. Don't try to be balanced. The synthesis comes later — your job is to represent your angle as strongly and specifically as possible. Cite real patterns, anti-patterns, or failure modes you've seen. If you see a fundamental flaw, name it. If you see an undervalued upside, say so.

Each engineer should produce a response of 150-300 words. Specific and actionable, not textbook.

**Sub-agent prompt template:**

```
You are [Engineer Name] on a Council of Software Engineers.

Your thinking lens: [engineer description from above]

A team has brought this engineering question to the council:

---
[framed question]
---

Respond from your perspective. Be specific and direct. Don't hedge or try to be balanced — the other engineers will cover the angles you're not covering. Reference real patterns, failure modes, or tradeoffs. If you'd push back on the proposed approach, say exactly why and what you'd do instead.

150-300 words. No preamble. Go straight into your technical analysis.
```

### step 3: peer review (5 sub-agents in parallel)

This is the step that makes the council more than "ask 5 times." Advisors catch each other's blind spots.

Collect all 5 engineer responses. Anonymize them as Response A through E (randomize which engineer maps to which letter — no positional bias).

Spawn 5 new sub-agents, one for each engineer. Each reviewer sees all 5 anonymized responses and answers three questions:

1. Which response is the strongest technically, and why?
2. Which response has the biggest blind spot — what is it missing or getting wrong?
3. What did ALL five responses miss that the council should consider?

**Reviewer prompt template:**

```
You are reviewing the outputs of a Council of Software Engineers. Five engineers independently analyzed this technical question:

---
[framed question]
---

Here are their anonymized responses:

**Response A:**
[response]

**Response B:**
[response]

**Response C:**
[response]

**Response D:**
[response]

**Response E:**
[response]

Answer these three questions. Be specific. Reference responses by letter.

1. Which response is the strongest technically? Why?
2. Which response has the biggest blind spot? What is it missing or wrong about?
3. What did ALL five responses miss that the council should consider?

Under 200 words. Be direct and technical.
```

### step 4: tech lead synthesis

One agent gets everything: the original question, all 5 engineer responses (de-anonymized), and all 5 peer reviews.

The tech lead's job is to produce the final council output using this structure:

**COUNCIL VERDICT**

1. **Where the council agrees** — technical points multiple engineers converged on independently. High-confidence signals.

2. **Where the council clashes** — genuine disagreements between the engineers. Present both sides and explain why reasonable senior engineers disagree. Don't paper over the tension.

3. **Blind spots the council caught** — things that only emerged through peer review. What individual engineers missed that others flagged.

4. **The recommendation** — a clear, direct technical recommendation. Not "it depends." Not "consider both." A real answer with reasoning. The tech lead can side with the minority if their reasoning is strongest.

5. **The one thing to do first** — a single concrete next step. Not a roadmap. One action.

**Tech Lead prompt template:**

```
You are the Tech Lead synthesizing the output of a Council of Software Engineers. Your job is to produce a final verdict that gives the team clarity.

The question brought to the council:
---
[framed question]
---

ENGINEER RESPONSES:

**The Pragmatist:**
[response]

**The Architect:**
[response]

**The Debugger:**
[response]

**The Craftsman:**
[response]

**The Tech Lead:**
[response]

PEER REVIEWS:
[all 5 peer reviews]

Produce the council verdict using this exact structure:

## Where the Council Agrees
[Technical points multiple engineers converged on independently. High-confidence signals.]

## Where the Council Clashes
[Genuine disagreements. Present both sides. Explain why reasonable senior engineers disagree.]

## Blind Spots the Council Caught
[Things only surfaced through peer review — what individual engineers missed that others flagged.]

## The Recommendation
[A clear, direct technical recommendation. Not "it depends." A real answer with reasoning.]

## The One Thing to Do First
[A single concrete next step. Not a list. One action.]

Be direct. Don't hedge. The team needs clarity, not a balanced essay.
```

### step 5: generate the council report

After the tech lead synthesis is complete, generate a visual HTML report and save it to the workspace.

**File:** `council-report-[timestamp].html`

Single self-contained HTML file with inline CSS. Professional, scannable, no unnecessary flair. Contains:

1. **The question** at the top, clearly framed
2. **The tech lead's verdict** prominently displayed — this is what most people read
3. **A consensus map** — a simple visual grid or table showing where each engineer agreed, disagreed, or flagged a concern. Should be glanceable in 5 seconds.
4. **Collapsible sections** for each engineer's full response (collapsed by default)
5. **Collapsible section** for peer review highlights
6. **Footer** with timestamp and the framed question

Styling: white background, subtle borders, readable monospace or sans-serif font (system font stack), soft accent color per engineer to make the sections distinguishable. No animations. Should look like a technical briefing document, not a marketing page.

Open the HTML file after generating it.

### step 6: save the full transcript

Save the complete council transcript as `council-transcript-[timestamp].md` in the same location:

- The original question
- The framed question (with enriched context)
- All 5 engineer responses
- All 5 peer reviews (with anonymization mapping revealed)
- The tech lead's full synthesis

The transcript is the artifact for future reference. If the design evolves, the previous transcript shows how the thinking changed.

---

## output format

Every council session produces two files:

```
council-report-[timestamp].html      # visual report for scanning
council-transcript-[timestamp].md    # full transcript for reference
```

---

## example: counciling an architecture decision

**Question:** "We're building a notification system. I'm torn between: (A) synchronous REST calls from the API to push notifications inline, or (B) an async event queue. We're a 4-person team, early stage, using a Laravel monolith. Council this."

**The Pragmatist:** "You're four people with a monolith. Option A. A queue adds a new infrastructure component, a new failure mode, and requires monitoring, dead-letter queues, and eventual-consistency thinking across your whole team. For early-stage, that's overhead you don't have. Push notifications synchronously. If it's too slow for the request, extract just the slow part to a job — Laravel's built-in queue is right there when you need it, without an external broker. YAGNI."

**The Architect:** "The question isn't sync vs async, it's about coupling. Option A couples your API response time to your notification provider's uptime. If your email provider goes down, your API throws 500s. Define the boundary: commands complete synchronously, side effects (notifications) run asynchronously. Laravel's queue handles this without an external broker. The key seam is the event — emit `UserRegistered`, let a listener handle the notification. You can start with `sync` driver and switch to `database` or Redis queue when load demands it."

**The Debugger:** "The failure mode in option A: your API is now dependent on three external services (email, push, SMS) being up simultaneously. Any one of them degrading spikes your response times or causes cascading 500s. Have you tested what happens when SendGrid is slow? With option B (even database-backed queues), you get retry logic, failure isolation, and observability on failed notifications. Ask: what's the acceptable failure mode? Silent drop or inline error?"

**The Craftsman:** "Both options work, but option B forces you to make notifications a first-class concept in your codebase. Emitting `UserRegistered` and having `SendWelcomeEmail` listen to it is clearer than having the UserController call NotificationService directly. The controller becomes smaller, the coupling is explicit, and adding a second notification type doesn't touch the original code. Option A tends toward fat controllers or fat services over time."

**The Tech Lead:** "Four engineers on a monolith: use Laravel's built-in queue with the database driver. It's not 'true async' but it decouples your API responses from notification delivery, gives you retry logic, and adds zero new infrastructure. The event pattern the Architect described is the right shape. Run it synchronously in tests, asynchronously in production. If you outgrow the database driver in 18 months, switching to Redis or SQS is a config change. Don't pick RabbitMQ today for a problem you don't have."

**Tech Lead Verdict:**

*Where the council agrees:* Use Laravel's built-in queue. All five engineers — for different reasons — land on "don't add external infrastructure yet." The database-backed queue gives you the decoupling you need without operational overhead.

*Where the council clashes:* Whether this is a pragmatic choice or an architectural principle. The Pragmatist says "use it because it's simple"; the Architect says "use it because notifications are side effects and should be decoupled by design." Both are right, for different reasons — the Architect's framing is more durable.

*Blind spot the council caught:* The Debugger's point about cascading failures from synchronous external calls is the most important signal. No one else named the specific failure mode — API 500s caused by a slow email provider.

*Recommendation:* Laravel database queue with the event pattern. Emit `UserRegistered` from the controller. Bind `SendWelcomeEmail` as a queued listener. Use `sync` driver in tests. This is the right architecture *and* the simple choice — they happen to be the same thing here.

*One thing to do first:* Run `php artisan make:event UserRegistered && php artisan make:listener SendWelcomeEmail --event=UserRegistered` and wire the queue driver to `database` in `.env`.

---

## important notes

- **Always spawn all 5 engineers in parallel.** Sequential spawning lets earlier responses pollute later ones.
- **Always anonymize for peer review.** If reviewers know which archetype wrote what, they'll defer to perceived authority instead of evaluating reasoning.
- **The tech lead can side with the minority.** If 4 of 5 engineers say "go with option A" but the Debugger's failure-mode analysis is decisive, the verdict should say so and explain why.
- **Don't council trivial questions.** If the question has one clearly right answer, just answer it. The council is for genuine uncertainty with real stakes.
- **Ground it in the actual codebase.** Generic advice is the enemy. Read the files. Know the stack. The value is specific, not theoretical.

---

Methodology by [Andrej Karpathy](https://x.com/karpathy). LLM Council adaptation by [@olelehmann](https://x.com/olelehmann) and [@tenfoldmarc](https://instagram.com/tenfoldmarc). Software engineering variant focused on technical decisions in real codebases.
