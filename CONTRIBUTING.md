Thank you for your interest in EasedUP Education Skills.

We are not currently accepting contributions.

For now:
1. Explore and learn from the skills as they're published
2. Fork the repo for your own experiments. Skills are CC BY 4.0 and bundled code is Apache-2.0
   (see the License section of the [README](README.md))
3. Share the link with others who might find it useful

Though we are not accepting contributions right now, we'd still love to hear from you! If you have
feedback or suggestions, please open an issue in this repository or contact us
[here](https://easedup.com/contact). We'll open up for community contributions once we're ready,
so stay tuned!

## Adding a skill (maintainer notes)

1. Create `skills/<name>/SKILL.md` — `name` and `description` frontmatter are required;
   see [template/SKILL.md](template/SKILL.md).
2. Don't add a per-skill licence file. [REUSE.toml](REUSE.toml) covers it: prose is CC BY 4.0 and
   anything under `scripts/` is Apache-2.0. If a skill needs different terms, add an
   `[[annotations]]` entry for its path and put the licence text in `LICENSES/`.
3. Add the skill to a plugin bundle in [.claude-plugin/marketplace.json](.claude-plugin/marketplace.json)
   if it should be installable as (or part of) a Claude Code plugin.
4. `home`'s `sync-content` step picks up any `skills/<name>/SKILL.md` in this repo
   automatically — no change needed there.
