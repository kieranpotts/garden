# Uproot

Drops an entry whose topic is already well covered by another, deleting it and
redirecting its links to the covering entry.

## Interactivity

This skill is non-interactive, so you can run it unattended. If the agent can't
identify the entry from your request, it stops and reports what it needs.

## How to invoke

> Uproot acid.adoc — it's already covered by acid-principles.adoc.

> This entry is redundant, drop it.

> Is circuit-breaker.adoc made redundant by resilience.adoc?

## Outcomes

The redundant entry is deleted, its index and nav listings are removed, and
links across the garden point to the covering entry. The agent reports every
file it changed and any detail it salvaged. It leaves everything uncommitted, so
you can restore the file with `git restore`.

If the entry has content of its own, nothing is deleted and the agent explains
why.

## Recommended models

A premium frontier reasoning model running in thinking mode is RECOMMENDED.
