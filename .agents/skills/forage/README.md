# Forage

Finds topics that are referenced or implied in one target entry but have no
entry of their own, and produces a ranked list of candidates worth planting.

## Interactivity

This skill is non-interactive, so you can run it unattended. If the agent can't
identify the entry from your request, it stops and reports what it needs.

## How to invoke

> Forage event-sourcing.adoc.

> What topics are missing from this page?

> Forage around the resilience entry.

## Outcomes

You get a ranked list of topics that have no entry, with the passages that
mention them. Doubtful candidates are flagged. The agent changes no files, and
leaves you to decide what to plant.

## Recommended models

A mid-tier model is sufficient.
