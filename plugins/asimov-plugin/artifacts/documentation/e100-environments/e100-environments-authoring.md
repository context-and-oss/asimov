# E100 authoring

*The method file of the E100 artifact, beside its definition and template. `asimov-design` reads it by path on its environments path and follows it as written. A file, not a skill: nothing is substituted in it, so a sibling is named and anything else is `<plugin-root>/…`, the plugin root three folders above this file.*

The method for writing or changing an E100. It tells you what to read, where every name comes from, how to render, and which invariants hold whenever an E100 changes, by a skill or by hand.

## Read first

1. **The definition**, beside this file: the bar (§2), the required content (§4), the quality rules (§5), the checks (§6), the placement (§7):

   ```
   e100-environments-definition.md — beside this file
   ```

2. **The HTML template**, beside this file; its leading comment says what the site reads and must stay exact:

   ```
   e100-environments-template.html — beside this file
   ```

3. **The repo**, in one message as parallel tool calls, before any question:
   - `project/info.html` (the areas) and `documentation/D100-<area>.html` (the part names in §3's `part-id` spans, the outside systems in §2, the environments in §5.2). An older D100 without the spans: its table of parts or components.
   - An existing `documentation/E100-*` for the area, whatever its form.
   - The infrastructure code: `**/*.bicep`, `**/*.bicepparam`, `**/*.tf`, `**/*.tfvars`, `**/Pulumi.*.yaml`, `**/values*.yaml`, and the pipelines under `.github/workflows/`, `.azure/` or `azure-pipelines*.yml`. From them: the environments by name, and per resource the name expression and what it evaluates to in each environment.

## Paths

- The E100: `documentation/E100-<area>.html`, the area from the project info in kebab-case, the same slug as the area's D100.
- An E100 in an older form (`E100-<Project>-<Area>-environments.html` or `.md`) is the source of the rewrite: its §4–§6 prose is carried over, its names are read again from the code. The new file takes the new name and the old one is deleted in the same write, after the owner's word; grep `documentation/` for the old file name and fix what points at it.

## Where a name comes from

- **The Name column** is the D100's, never yours. Take every part of the area's D100 §3 not marked `planned`: the rows of its §3.1 Deployable components are §3.1 here, under the same heading, the rows of its §3.2 Resources are §3.2 here, in the same order. A D100 with one table of parts is in an older form: say so and offer the architecture path first, since which table a part belongs to is the D100's call. An outside system the area holds a deployed resource for (a shared cluster it writes to) goes to §3.2 with its owner in the cell.
- **A thing the code deploys that the D100 does not name** is not given a name here. Report it: it is a part the D100 lacks, and the D100 is updated first (`asimov-design` with the word *architecture*), or the owner says it is not a part.
- **A part the D100 names that the code does not deploy** gets its row with `not deployed` in every cell and a line in the report.
- **A deployed name** is evaluated from the code for each environment: the expression, its parameters for that environment, a conditional that makes one environment differ. Write what a person will see in the portal.
- **A name you cannot evaluate** (a function from a module outside the repository, a name set by hand) is written as far as the code shows, marked `unverified`, and listed in the report with the expression and what is missing. Never fill it from the naming rule.

## Rendering procedure

- The template's page verbatim, placeholders substituted, the leading comment dropped. `<title>` → `E100 — {area} environments — {repo} docs`.
- The chip in the nav block → `Draft v0.1` on the first write; **every write bumps the minor version**. `Draft` → `Approved` is the owner's move.
- §3: the two tables exactly in the template's form, one column per deployed environment in promotion order, the same columns in both. Rows in the D100's order.
- §4: `local` first, from the D100's §5.1 and the host or compose file that provisions it; then one sub-section per column of §3 with only what differs.
- §5 and §6 only when the area has something to say there; omitted entirely otherwise.
- The footer line carries the version and today's date.

## Preview the checks

Before every write, answer the definition §6's six checks on the rendered text, one line each, and fix a Fail before writing. E3 and E4 are answered by listing: the names of §3 beside the names of the D100, and what stands on one side only.

## Invariants

- **Never name a part.** The Name column is the D100's.
- **Never derive a name.** A cell is read from the code or marked `unverified`.
- **Never describe a part.** What it is and does is the D100's; the E100 links there.
- **One row per part.** A row with a placeholder for several parts is split.
- **Never move the status axis.**
- **Bump on write.** The version and the date move on every write.
- **The page never says *part*.** *Component* or *resource*, as the D100's page; grep the rendered text before the write.
- **Report** the path, the environments, the row counts of §3.1 and §3.2, every `unverified` cell with its reason, every name on one side only, and every check's line.
