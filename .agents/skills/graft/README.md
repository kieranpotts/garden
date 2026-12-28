# Graft

Absorbs one related-but-distinct entry — the dead-head — into a target entry,
combining their content in the survivor, repointing every cross-reference to the
target, and removing the dead-head file.

## Interactivity

This skill is non-interactive, so you can run it unattended. If the agent can't
identify both entries from your request, it stops and reports what it needs.

## How to invoke

> Graft backoff.adoc into retry.adoc.

> Absorb jitter.adoc into retry-strategies.adoc.

> Merge backoff.adoc into retry.adoc.

## Outcomes

The target entry covers the combined concept, the dead-head's file is deleted,
and links across the garden point to the target. The index and nav are updated
to match.

The agent reports what it moved and every link it repointed. It leaves
everything uncommitted, so you can restore the deleted file with `git restore`.
If the two entries shouldn't be combined, it stops and explains why.

## Recommended models

A premium frontier reasoning model running in thinking mode is RECOMMENDED.
