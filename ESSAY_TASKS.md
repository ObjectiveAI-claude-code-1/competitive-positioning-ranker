# Competitive Positioning Ranker: Task Definitions

This document defines the tasks that comprise the Competitive Positioning Ranker function. Each task evaluates a specific dimension of competitive positioning across all startup ideas in the input set, producing a comparative ranking that contributes to the final probability distribution.

## Task Architecture Overview

Unlike scalar functions that evaluate a single input, this vector function must perform **comparative evaluation** across multiple items simultaneously. Each task receives the complete set of startup ideas and produces a probability distribution indicating each idea's relative strength on that dimension.

The tasks are designed to:
1. Consider all ideas in context of each other
2. Identify direct competition and redundancy within the set
3. Output normalized scores that sum to approximately 1
4. Weight ideas based on comparative advantage, not absolute quality

---

## Task 1: Distinctiveness Within Set Ranker

**Purpose:** Rank ideas by how distinct they are from others in the evaluation batch.

**Evaluation Focus:**
- Conceptual uniqueness relative to sibling ideas in the set
- Whether ideas occupy overlapping or separate market positions
- The "at a glance" distinctiveness when scanning the entire batch
- Detection of direct competition (two ideas targeting the same niche)

**Comparative Logic:**
- Ideas that stand alone conceptually receive higher allocation
- Ideas that blur together or feel interchangeable split their allocation
- When ideas directly compete, the one with clearer differentiation wins
- A highly unusual idea in a batch of similar ones receives outsized allocation

**Red Flags (Lower Ranking):**
- Generic descriptions ("another marketplace," "AI-powered X")
- Semantic similarity to other ideas in the batch
- Same target market and value proposition as a sibling idea
- Commoditized positioning that could describe many startups

**Signals of Strength (Higher Ranking):**
- Unique conceptual territory not occupied by any other idea
- Clear categorical distinction from all siblings
- Specific niche that no other idea in the set targets
- Novel approach that makes evaluators pause and say "this is different"

---

## Task 2: Moat Indicators Ranker

**Purpose:** Rank ideas by evidence of sustainable competitive advantage and defensibility.

**Evaluation Focus:**
- Network effects (product becomes more valuable with more users)
- Data advantages (proprietary data accumulation that improves the product)
- Proprietary technology signals (novel algorithms, hard-to-replicate capabilities)
- Switching costs (user lock-in once adopted)
- Brand/trust dynamics (categories where trust is hard to displace)
- Regulatory or ecosystem lock-in (certifications, partnerships, approvals)

**Comparative Logic:**
- Ideas with multiple genuine moat indicators rank higher
- Ideas with structural properties conducive to defensibility rank higher
- Ideas claiming moats that are illusory ("we use AI") are penalized
- Ideas with no discernible moat mechanism receive lower allocation

**Illusory Moats (Penalized):**
- "We have AI" (everyone does)
- "We're first to market" (fast followers often win)
- "Our team is great" (not a product moat)
- "We're cheaper" (race to bottom, no defensibility)
- Vague claims of "proprietary technology" without specifics

**Genuine Moat Signals (Rewarded):**
- Two-sided marketplace dynamics
- Data flywheel effects (more usage → more data → better product)
- Technical approaches that require specialized expertise
- High switching costs built into the product architecture
- Network effects where each user adds value for others
- Regulatory barriers that take time to clear

---

## Task 3: Positioning Clarity Ranker

**Purpose:** Rank ideas by how clearly they articulate their competitive advantage.

**Evaluation Focus:**
- Explicit statements of competitive advantage
- Clear articulation of "why us, why now"
- Concrete contrast against alternatives (not just "we're better")
- Evidence the founders can explain differentiation in a sentence
- Crispness and communicability of the positioning

**Comparative Logic:**
- Ideas with crystal-clear positioning rank higher
- Ideas where the competitive wedge is immediately apparent rank higher
- Ideas buried in jargon or vagueness rank lower
- Ideas that never explain why they win rank lowest

**Clarity Red Flags (Lower Ranking):**
- "We're more user-friendly" (how? than what?)
- "We use AI" (so does everyone—what specifically?)
- "We're building the best X" (by what measure?)
- Long pitches that never explain the competitive wedge
- Buzzword-heavy descriptions that obscure rather than clarify
- Multiple competing value propositions (trying to be everything)

**Clarity Signals (Higher Ranking):**
- One-sentence competitive thesis that is memorable
- Specific, concrete advantage (not abstract claims)
- Clear target customer and why they choose this solution
- Explicit contrast: "Unlike X, we do Y"
- The "aha moment" is immediate upon reading

---

## Task 4: Incumbent Differentiation Ranker

**Purpose:** Rank ideas by how well they differentiate against existing market solutions and established players.

**Evaluation Focus:**
- Clear contrast against current solutions in the market
- Identification of incumbent weaknesses being exploited
- Evidence of a genuine gap that incumbents aren't filling
- Understanding of why incumbents can't or won't respond
- Leverage of innovator's dilemma dynamics

**Comparative Logic:**
- Ideas that occupy distinct competitive space vs. incumbents rank higher
- Ideas that exploit structural incumbent weaknesses rank higher
- Ideas competing head-on with well-resourced incumbents rank lower
- Ideas entering crowded markets without clear differentiation rank lowest

**Weak Incumbent Differentiation (Lower Ranking):**
- "We're better than [incumbent]" without specificity
- Competing on features that incumbents can easily copy
- No awareness of existing market solutions
- Entering a market where incumbents have overwhelming advantages
- Differentiation based solely on price

**Strong Incumbent Differentiation (Higher Ranking):**
- "We're building X for Y segment that Z ignores because it's too small"
- Exploiting structural constraints that prevent incumbent response
- Serving a new market that incumbents can't address without cannibalization
- Technical approach that would require incumbents to rebuild from scratch
- Regulatory or distribution advantages incumbents can't replicate

---

## Task 5: Uniqueness of Insight Ranker

**Purpose:** Rank ideas by evidence of contrarian thinking and non-obvious insights that underpin the opportunity.

**Evaluation Focus:**
- Evidence of contrarian beliefs ("Most people think X, but actually Y")
- Timing insights ("This is possible now because...")
- Non-obvious market or technical bets
- Perspective shifts that reframe the problem space
- Evidence the founders see something competitors don't

**Comparative Logic:**
- Ideas built on contrarian-but-plausible insights rank highest
- Ideas with clear timing rationale ("why now") rank higher
- Ideas based on consensus beliefs rank lower
- Ideas with no discernible insight or "secret" rank lowest

**Insight Categories to Detect:**
- **Technical insight:** "We've discovered that X approach outperforms the standard method"
- **Market insight:** "Everyone assumes customers want A, but our research shows B"
- **Timing insight:** "This was impossible before, but [development] changes everything"
- **Problem insight:** "People frame this as an X problem, but it's actually Y"
- **Distribution insight:** "The standard channel is Z, but we've found W"

**Weak Insight Signals (Lower Ranking):**
- "Mobile/AI/cloud is growing" (consensus, not contrarian)
- No explanation of "why now"
- Following an obvious trend that everyone sees
- Premise that would be agreed upon by most in the industry
- No evidence of unique perspective or proprietary knowledge

**Strong Insight Signals (Higher Ranking):**
- Contrarian belief that is both non-obvious AND plausible
- Specific trigger event that creates the opportunity window
- Evidence of learning something others haven't (research, experience)
- Reframing that makes the opportunity obvious in retrospect
- Technical or market knowledge that competitors lack

---

## Task 6: Holistic Competitive Positioning Ranker

**Purpose:** Provide an overall comparative assessment of competitive positioning strength, integrating all dimensions and applying the "blur test."

**Evaluation Focus:**
- Overall impression of competitive positioning when viewing all ideas together
- Which ideas would an investor remember and which blur together?
- Compound effects of multiple strengths or weaknesses
- Direct competition resolution within the set
- The gestalt of differentiation strength

**Comparative Logic:**
- Apply the "blur test": ideas that feel like "more of the same" rank lower
- Reward compound strength (clear positioning + genuine moat + unique insight)
- Penalize ideas that are strong on one dimension but weak on others
- When ideas directly compete, make a definitive judgment on the winner
- Consider whether an investor would want to meet with each team

**Holistic Assessment Criteria:**
- Would this idea be remembered after reading 10 others?
- Does the positioning feel both bold and natural?
- Is there a coherent story of differentiation across dimensions?
- Could a VC partner explain the competitive thesis in one sentence?
- Does the idea occupy a clear, defensible position?

**Integration Weighting:**
- Distinctiveness Within Set: High weight
- Moat Indicators: High weight
- Positioning Clarity: Medium weight
- Incumbent Differentiation: Medium weight
- Uniqueness of Insight: Medium weight

---

## Multimodal Considerations

Each task must evaluate multimodal content when present (images, videos, audio). Positioning signals from non-textual content include:

- **Video demos:** Execution capability signals, product differentiation visible in UX
- **Product screenshots:** Differentiated interface approaches, visual branding clarity
- **Technical diagrams:** Proprietary architecture signals, complexity of moat
- **Pitch decks:** Positioning clarity through visual communication
- **Audio/video pitches:** Founder conviction and clarity in verbal articulation

Tasks should not ignore multimodal content—it often contains positioning signals that text alone misses.

---

## Output Normalization

Each task outputs a probability distribution across items. The final function combines these distributions, weighted by dimension importance:

- **High weight dimensions** (Distinctiveness, Moat Indicators): ~25% each
- **Medium weight dimensions** (Positioning Clarity, Incumbent Differentiation, Uniqueness of Insight): ~15% each
- **Holistic assessment**: Serves as calibration/integration layer

The output vector sums to approximately 1, representing the relative competitive positioning strength of each idea in the input set.
