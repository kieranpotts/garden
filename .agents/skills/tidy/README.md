# Tidy

Reviews a single entry against the style guide and fixes mechanical style
violations directly.

## Interactivity

This skill is non-interactive, so you can run it unattended. If the agent can't
identify the entry from your request, it stops and reports what it needs.

## How to invoke

> Tidy resilience.adoc.

> Check style on this entry.

> Give agent.adoc a style-guide pass.

## Outcomes

Mechanical style violations are fixed in the entry. The agent flags anything
that needs judgment, such as a sentence that should be rewritten, with a
suggestion. The report is grouped by style-guide section, and the changes are
left uncommitted.

## Recommended models

A mid-tier model is sufficient.
