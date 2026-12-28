# Entwine

Given a single garden entry, finds other entries related to it but not
cross-referenced, and adds the missing `xref:` links.

## Interactivity

This skill is non-interactive, so you can run it unattended. If the agent can't
identify the entry from your request, it stops and reports what it needs.

## How to invoke

> Entwine event-sourcing.adoc with its neighbors.

> Link this page to related entries.

> Is retry.adoc properly connected to its siblings?

## Outcomes

The entry and its related entries gain links to each other, in both directions
where that reads naturally. The agent gives a one-line reason for each link and
lists the candidates it rejected. It leaves the changes uncommitted.

If the entry is already well linked, the agent adds nothing and says so.

## Recommended models

A premium frontier reasoning model running in thinking mode is RECOMMENDED.
