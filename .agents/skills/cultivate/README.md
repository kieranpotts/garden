# Cultivate

Reads one target entry and triages it, recommending which skills — watering,
fertilizing, dividing, entwining, tending, tidying, pruning, grafting,
uprooting, or classifying — would improve it, with a one-line reason per
recommendation.

## Interactivity

This skill is non-interactive, so you can run it unattended. If the agent can't
identify the entry from your request, it stops and reports what it needs.

## How to invoke

> Cultivate event-sourcing.adoc.

> What does this entry need?

> Give me a triage of the resilience entry.

## Outcomes

You get a list of recommended skills, strongest first, each with a one-line
reason. Every other skill is marked "no action", so you can see that the triage
was complete. Skills that depend on a second entry are listed as candidates to
confirm. The agent changes no files.

## Recommended models

A mid-tier model is sufficient.
