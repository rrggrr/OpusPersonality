# OpusPersonality

How is Claude Opus personality evolving?

This repository is a lightweight research log for observing, comparing, and
documenting changes in Claude Opus's personality over time. It is intended to
separate direct observations from interpretation and to preserve enough
context for later comparison.

## What this project tracks

- Changes in tone, warmth, directness, humor, confidence, and verbosity
- Differences in how the model handles uncertainty, disagreement, and mistakes
- Shifts in instruction-following, boundaries, and conversational initiative
- Model-version, system-prompt, interface, and date context that may explain
  observed changes

## Method

Each observation should include:

1. The date and model or product version, when known
2. The prompt or conversation context needed to reproduce the observation
3. A short excerpt or transcript reference
4. The observed behavior, stated as concretely as possible
5. An interpretation, clearly separated from the observation
6. A confidence level and possible alternative explanations

The goal is not to assign a fixed personality to a model. The goal is to make
behavioral changes easier to inspect, compare, and discuss.

## Suggested structure

```text
observations/
  YYYY-MM-DD-short-description.md
comparisons/
  version-or-period-comparison.md
prompts/
  reusable-test-prompts.md
```

The repository is intentionally starting small. Add a directory only when it
supports a clear collection of evidence.

## Observation template

```markdown
# Short observation title

- Date:
- Model/version:
- Interface:
- Context:
- Confidence: low | medium | high

## Prompt or setup

Describe the input and relevant conversation state.

## Observation

Describe what happened without inferring intent.

## Interpretation

Explain what the behavior may suggest and identify alternatives.

## Evidence

Link or quote the supporting transcript, artifact, or test result.
```

## Scope and limitations

Personality is an interpretation of behavior, not a claim about an inner
mental state. Results can vary with the model snapshot, system and developer
instructions, conversation history, tools, temperature, interface, and user
prompting. Record those variables whenever they are available.

## Status

This repository is initialized as an empty research workspace. The first step
is to add a small, repeatable prompt set and a baseline of dated observations.
