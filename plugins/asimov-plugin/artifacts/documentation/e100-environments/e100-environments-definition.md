---
artifact: e100-environments
maturity: assess
since: 2026-11-30
---

# Definition of E100

The written standard an E100 (environments document) must meet: what each part of an area is called in each environment it is deployed to. A product carries one E100 per area, beside that area's D100. This document defines the bar, **in step**, and the checks that show whether an E100 clears it (§6).

Read by humans (the area's owner, whoever deploys or debugs it) and by the `asimov-design` asimov-skill (its environments path) at run-time, through the authoring file beside it (`e100-environments-authoring.md`). The documentation site reads the §3 tables for its Environments page.

---

## 1. What an E100 is for

The D100 says what the parts are. The E100 says where each of them is and what it is called there, so a person holding a name from a log, a portal or a pipeline finds the part, and a person holding a part finds its name in `test`.

It answers nothing else. What a part does is the D100's; how a feature changes it is a D101's; how the infrastructure is written is the infrastructure code's, which the E100 is read from and never the other way round.

## 2. The bar

An E100 is **in step** when every name in its §3 is a name the area's D100 gives (a part in its §3, or an outside system in its §2), every part the D100 has that is deployed has a row, and every deployed name in a cell is the name the infrastructure code produces for that environment, read and not derived from a naming rule.

The bar rests on the deployment view of arc42 §7 and the C4 deployment diagram (a deployed instance is always an instance *of* a named container), on ISO 42010's correspondence rules between views (two views of one system state how their elements map), and on the Twelve-Factor App's dev/prod parity (the same parts in every environment, differing in configuration).

### 2.1 Status

The status chip carries `Draft` → `Approved` with a version that moves on every write, as the D100's does. The owner approves; no skill records it.

## 3. Relationship to other documents

| Doc | What it answers |
|---|---|
| D100 | What the parts are, by the name the E100 uses as its key |
| **E100** | What each part is called in each environment, and what differs between environments. One per area |
| Infrastructure code | The source of every deployed name; the E100 is read from it |
| D101 | A feature that adds a part adds it to the D100, and the E100 gains its row |

## 4. Required content

- **§2 Scope.** The area, what the document covers and what belongs to another area's E100, and where the deployed names were read from (the folder of the infrastructure code), in a code span.
- **§3.1 Deployable components.** One table: `Name` and one column per deployed environment, in the order they are promoted through. One row per row of the D100's §3.1 Deployable components, in its order. The cell is the deployed name in a code span.
- **§3.2 Resources.** The same table with one row per row of the D100's §3.2 Resources, in its order. A resource another system provisions is listed with its owner after the name in the cell's text.
- **§4 Per environment.** `local` first: what provisions it and how it stands in for each kind of resource. Then one sub-section per deployed environment with only what differs: the resource group or subscription, the sizing, the data it holds, who may reach it. Never the names again.
- **§5 Identity per environment**, when the area has sign-in or service identities: who is who in each environment.
- **§6 How tests target each environment**, when tests run against deployed environments.
- **§7 References.** The area's D100, the landscape E100 with the naming rules when the project has one, the infrastructure folder.

## 5. Quality rules

- **Two words on the page.** The rendered E100 says *component* and *resource*, as the D100 does, and nowhere *part*.
- **Name is the key.** The first cell of every §3 row is the part's name exactly as the D100 writes it: the short name people say (`C2DApi`), never the project's or the resource's. The D100 holds what it is; the E100 never describes a part.
- **Read, never derived.** A deployed name is what the infrastructure code produces. Where the code departs from the naming rule (an older resource, a shortened name), the cell carries the departure, since that is the name a person will meet.
- **One row per part.** No row stands for several parts with a placeholder (`adapter-{protocol}`); a pattern belongs in the landscape E100's naming rules.
- **Every cell says something.** A part not deployed in an environment reads `not deployed`. A name that could not be read from the code (a naming module outside the repository, a name set by hand in a portal) reads `unverified` after the name, and the document's scope says why.
- **`local` has no column.** It has no fixed names; it is §4's first sub-section.
- **No duplication.** Nothing in §4–§6 repeats a §3 name; a sentence that needs one names the part.

## 6. The checks

Run by the authoring file's preview before a write, and by a reviewer. One row each, Pass or Fail with one sentence.

| # | Check |
|---|---|
| E1 | §2 names the area and, in a code span, where the deployed names were read from. |
| E2 | §3.1 and §3.2 are each one table with `Name` first and one column per deployed environment, the same columns in both. |
| E3 | Every `Name` in §3 is a part of the area's D100 §3 or an outside system of its §2, spelled as there. A name the D100 lacks is a Fail of the E100 when the thing does not exist and of the D100 when it does. |
| E4 | Every row of the D100's §3.1 not marked `planned` has a row in §3.1 here, and every row of its §3.2 a row in §3.2 here; none stands in the other table. |
| E5 | No row carries a placeholder for several parts, and no cell is empty: a deployed name in a code span, `not deployed`, or a name marked `unverified`. |
| E6 | §4 opens with `local` and has one sub-section per column of §3; none of them restates a §3 name. |

## 7. Placement and naming

`documentation/E100-<area>.html`, the area as the project info names it (kebab-case), beside `documentation/D100-<area>.html`, so the site shows it under *Environments* as that area's page. The E100 naming no area is the landscape's: the naming rules and what is shared across areas (site definition §3.1); it has no §3 tables and this bar does not apply to it. An E100 an earlier form named `E100-<Project>-<Area>-environments` is found by its area all the same and keeps its name until it is rewritten.
