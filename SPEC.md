# Competitive Positioning Ranker

A vector function that ranks startup ideas by their relative differentiation and competitive positioning strength.

## Input Schema

The input is an object with an `items` field containing an array of startup ideas. Each item can be:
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

## Output

A vector of scores (one per item) that sum to ~1, representing each idea's relative differentiation strength.

## Output Length

Dynamic: equals the number of items in the input array.

## Evaluation Criteria

**Distinctiveness Within Set (Weight: High)**
- How distinct is this idea from others being evaluated?
- Do any ideas directly compete, and if so, which has stronger positioning?

**Moat Indicators (Weight: High)**
- What prevents copying once the idea succeeds?
- Are there network effects, data advantages, or proprietary technology signals?

**Positioning Clarity (Weight: Medium)**
- Can the idea clearly articulate why it wins against alternatives?
- Is the competitive advantage explicit or vague?

**Incumbent Differentiation (Weight: Medium)**
- How does the idea differentiate against existing market solutions?
- Does it occupy a distinct competitive space?

**Uniqueness of Insight (Weight: Medium)**
- Does the idea seem built on a contrarian truth?
- Is there evidence the founders see something others don't?

## Comparative Judgment

Ideas that blur together or lack competitive narrative score lower. Within directly competing ideas, the one with stronger positioning scores higher.