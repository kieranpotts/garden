# Classify

Compares one target entry against its maturity emoji in the index and reports
whether the two still agree — a substantial, well-linked 🌱 Seedling ready for
promotion, or a 🌿 Budding or 🌳 Evergreen entry that has thinned or gone
stale. Maturity is an editorial call the user makes, so this skill only ever
recommends; it never changes the emoji.

## Interactivity

This skill is non-interactive, so you can run it unattended. If the agent can't
identify the entry from your request, it stops and reports what it needs.

## How to invoke

> Classify event-sourcing.adoc.

> Is the resilience entry still a seedling?

> Check the maturity of circuit-breaker.adoc.

## Outcomes

The agent reports the entry's current emoji and the evidence it weighed:
`// TODO` markers, depth, and links. It then says that the emoji still fits, or
recommends a replacement. It changes no files.

## Recommended models

A mid-tier model is sufficient.
