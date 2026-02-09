# Competitive Positioning Ranker

A vector function that ranks startup ideas by their relative differentiation and competitive positioning strength.

## Overview

This function takes an array of startup ideas (text pitches, images, audio, video, or composite content) and outputs a probability distribution (vector summing to ~1) representing each idea's relative competitive positioning strength.

The key insight is that **differentiation is inherently relational** - an idea's positioning strength only makes sense relative to alternatives. The same idea might score highly in one batch but poorly in another, depending on the competition.

## Input

An object with an `items` field containing an array of startup ideas. Each item can be:
- A **string** (text pitch or description)
- A **multimodal part** (image, audio, or video)
- An **array** of strings and/or multimodal parts (composite pitch)

```json
{
  "items": [
    "An AI-powered personal stylist",
    "Yet another to-do list app",
    ["A decentralized marketplace", { "type": "video", "url": "https://example.com/demo.mp4" }]
  ]
}
```

Minimum 2 items required.

## Output

A vector of scores (one per item) that sum to approximately 1.0:

```json
[0.45, 0.15, 0.40]
```

Higher values indicate stronger competitive positioning relative to other items in the set.

## Evaluation Criteria

The function evaluates five dimensions:

### Distinctiveness Within Set (High Weight)
- How distinct is this idea from others being evaluated?
- Do any ideas directly compete, and if so, which has stronger positioning?
- Penalizes generic descriptions and semantic similarity

### Moat Indicators (High Weight)
- What prevents copying once the idea succeeds?
- Network effects, data advantages, proprietary technology signals
- Penalizes illusory moats ("we use AI", "we're first to market")

### Positioning Clarity (Medium Weight)
- Can the idea clearly articulate why it wins against alternatives?
- Is the competitive advantage explicit or vague?
- Rewards one-sentence competitive theses

### Incumbent Differentiation (Medium Weight)
- How does the idea differentiate against existing market solutions?
- Does it occupy a distinct competitive space?
- Rewards innovator's dilemma exploitation

### Uniqueness of Insight (Medium Weight)
- Does the idea seem built on a contrarian truth?
- Is there evidence the founders see something others don't?
- Penalizes consensus beliefs

## Use Cases

- **Investor Pipeline Screening**: Quickly surface distinctively positioned companies from 100 applications
- **Accelerator Batch Selection**: Identify strong positioning and detect redundancy within candidates
- **Founder Self-Assessment**: Stress-test differentiation against competitors
- **Competition Analysis**: Assess which startup has the strongest competitive narrative

## Example

```json
// Input
{
  "items": [
    "A two-sided marketplace connecting local farmers directly with restaurants, building network effects as more farmers and restaurants join.",
    "An AI-powered to-do list app that's more user-friendly than the competition.",
    "A B2B SaaS platform for construction companies to manage permits. We've discovered that 80% of permit delays come from missing documentation."
  ]
}

// Output: [0.35, 0.15, 0.50]
// The to-do list app has weakest positioning (generic), while the permit SaaS has strongest (unique insight + moat)
```
