# Tend

Checks one target entry's structural health: broken cross-references,
cross-references to sections nested within other pages, fake pseudo-links, and
a missing index or nav listing. See
[classify](../classify/README.md) to review whether an entry's maturity
emoji still fits.

## Interactivity

This skill is non-interactive, so you can run it unattended. If the agent can't
identify the entry from your request, it stops and reports what it needs.

## How to invoke

> Tend event-sourcing.adoc.

> Check this entry for broken links.

> Tend the resilience entry.

## Outcomes

Clear-cut problems are fixed in the entry. The agent reports those fixes
separately from the problems that need your decision, such as a dead link with
no obvious target or a missing index listing. It leaves the changes uncommitted.

## Recommended models

A mid-tier model is sufficient.
