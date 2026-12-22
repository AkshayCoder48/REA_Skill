# Onyx skill manifest record format

The Onyx skill registry (see the OnyxAgent app, `src/lib/skills/unified-registry.ts`)
builds its index from actual `SKILL.md` files discovered in this repository.
Each record carries:

| Field | Source |
| --- | --- |
| `id` | `<category>/<skill-name>` (stable) |
| `name` | front-matter `name`, fallback directory name |
| `description` | front-matter `description` (truncated by the indexer) |
| `category` | first path segment under `skills/` |
| `path` | repo-relative path of `SKILL.md` |
| `source` | `rea` |
| `sha` | git blob SHA when synced through the GitHub API |
| `classification` | computed by Onyx at index time (`safe` / `review` / `blocked`) |

Prompt-vault entries (`docs/assets/prompts-data.js`, `window.REA_PROMPTS`) are
indexed separately by `id`, `title` and `category`.

Nothing in this file changes upstream content; it documents the Onyx-side
contract only.
