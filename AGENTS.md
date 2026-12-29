# Digital Garden

A curated knowledgebase of atomic notes on computer science topics, formatted
in AsciiDoc.

This repo has no build of its own. It's an Antora content module aggregated and
built by the [`website`](https://github.com/kieranpotts/website) repo, which
publishes the content to <https://kieranpotts.com/garden>.

> [!IMPORTANT]
> The capitalized words REQUIRED, MUST, MUST NOT, RECOMMENDED, SHOULD,
> SHOULD NOT, OPTIONAL, and MAY are to be interpreted as described in
> [IETF RFC 2119](https://www.ietf.org/rfc/rfc2119.txt).

## Tech stack

- **AsciiDoc**, structured as an Antora component (`src/antora.yml`).

## Project structure

- [**`src/modules/ROOT/pages/`**](./src/modules/ROOT/pages/) — One `.adoc` file
  per topic. Each is atomic — focused on a single idea or concept — and
  cross-references related topics with `xref:` rather than repeating content.

- [**`src/modules/ROOT/pages/index.adoc`**](./src/modules/ROOT/pages/index.adoc)
  — The page listing — every entry MUST be listed here to be discoverable on the
  site.

- [**`src/modules/ROOT/nav.adoc`**](./src/modules/ROOT/nav.adoc) — The Antora
  navigation file, which declares the page hierarchy and drives each page's
  breadcrumb trail. Every entry MUST be listed here too — a page missing from
  `nav.adoc` renders with no ancestry.

- [**`src/antora.yml`**](./src/antora.yml) — Antora component descriptor.

- [**`docs/`**](./docs/) — Guidelines for humans and agents. See
  `style-guide.md` for AsciiDoc formatting conventions.

- [**`template/example-entry.adoc`**](./template/example-entry.adoc) — A
  complete, compliant worked example of a garden entry, with placeholder body
  text. Copy it as the starting point for a new entry.

- [**`.github/workflows/`**](./.github/workflows/) — CI checks.

## Tools

There are no build, lint, or test commands.

Validity is structural.

- **`make format`** — Format the Markdown files, in place. To format only some
  files, run `./run/format <file>...` directly.

## Rules

- Each `.adoc` file MUST cover exactly one topic. Use `xref:` to link to, rather
  than re-explaining, a concept that already has its own page.

- An `xref:` MUST target a whole page, never a section nested within a page.
  It MUST NOT carry a `#fragment`, and its link text MUST NOT name a sub-topic
  that the target page covers only in one of its sections. A concept worth
  linking to gets its own page.

- Every page under `src/modules/ROOT/pages/` MUST be listed in both
  `index.adoc` (with its maturity emoji) and `nav.adoc` (the Antora navigation
  file), in the correct alphabetical order. The two files are kept in sync.
  A page added to one is added to the other, and a page removed from one is
  removed from the other.

- New entries MUST be marked 🌱 Seedling.

- Entries SHOULD only be promoted to demoted to other maturity levels with
  explicit user confirmation — it requires editorial judgement. The maturity
  levels are:

  - 🌱 Seedling
  - 🌿 Budding
  - 🌳 Evergreen
  - 🍂 Decaying

- Filenames MUST be kebab-case and match the page title.

- New and edited entries MUST follow the [style guide](./docs/style-guide.md).

- Agents SHOULD use `tmp/` at the repository root as their scratchpad. Create
  the directory as needed. Git ignores its contents.

## Skills

The [`.agents/skills/`](./.agents/skills/) directory provides on-demand skills
for managing this repository. See the [`README`](./.agents/skills/README.md) in
that directory for descriptions of the available skills and the situations
when you should use them.

`.claude/skills` is a symlink to `.agents/skills` for auto-discovery by
Claude Code.

## References

The following technical standards (TS) govern this project. Fetch and ingest
the relevant standards as-and-when required for the task at hand.

- [**TS-9: Version Control**](https://kieranpotts.com/standards/009/AGENTS.md)
- [**TS-26: Technical Writing Style Guide**](https://kieranpotts.com/standards/026/AGENTS.md)
- [**TS-28: AsciiDoc**](https://kieranpotts.com/standards/028/AGENTS.md)
