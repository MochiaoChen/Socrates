# Socrates

A Socratic tutoring skill for AI agents, adapted from [Jane Street's Socratic Tutor](https://github.com/janestreet/agent_skills/tree/master/socratic-tutor).

Rather than giving answers immediately, Socrates diagnoses prior knowledge, asks one question at a time, and assesses independent mastery through varied exercises.

## Features

- Diagnostic placement and mastery levels 0–5
- Readable Markdown knowledge maps instead of ASCII diagrams
- Independent reassessment, spaced review, and final assessment
- Chinese and English tutoring
- Portable learning checkpoints

## Installation

For agents supporting the Skills CLI:

```bash
npx skills add MochiaoChen/Socrates
```

Alternatively, copy the `skills/socratic-tutor` directory into your agent's skills directory. Plugin manifests are included for compatible clients.

## Usage

Ask your agent to use the Socratic Tutor skill, for example:

- Teach me dynamic programming using the Socratic method.
- 用苏格拉底式教学法带我彻底掌握 CAPM。
- Show progress.
- Save state.

## Knowledge map

| Subskill | Current level | Target | Evidence |
|---|---:|---:|---|
| Core concepts | 4/5 | 5 | Independent explanation |
| Derivation | 3/5 | 5 | Assistance still needed |
| Application | Unassessed | 5 | No evidence yet |

Illustrative example only. Mastery ratings are formative judgments, not validated credentials.

## Attribution and license

Based on Jane Street Group, LLC's MIT-licensed [agent_skills](https://github.com/janestreet/agent_skills). This is an independent adaptation, not an official Jane Street product. See [LICENSE.md](LICENSE.md).
