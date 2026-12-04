---
name: naming-and-organizing-applications
description: "Execution skill. Load it before the first `create_folder`, `create_metric`, `create_table` or `create_list` call, and whenever you name, rename or move a block, a folder, a Board or an Application. The Pigment naming convention: Application names, the numbered folder structure, and how to name metrics, Tables, Transaction Lists and Dimensions."
metadata:
  base_directory: "/skills/naming-and-organizing-applications"
  includes:
    - "SKILL.md"
---

# Pigment Naming Convention

## Why

In Pigment, a workspace will have many objects: multiple apps, dozens of folders & boards, hundreds of dimensions, thousands of metrics.
Naming them correctly will greatly improve legibility and understanding of everything for humans and agents.

## Fundamental rules

### Rule 1: when to apply

A naming convention is a convention. Always apply it, but with the best common sense.
Exceptions:
- the user specifically refuses to use the convention
- an already existing and conflicting convention exists (that happens when working in a workspace with existing applications)

Before creating anything in an existing Application, search its block and folder names (`tool:search_metrics_and_lists`, `tool:search_folders`) and follow its pattern.

### Rule 2: system exceptions

Never name dimension items, and never rename system objects (`Users roles`, `Role`, `Users`, `Current User`, native `Calendar` and `Security` folders, calendar dimensions).

### Rule 3: Folder imperative

In an application, every block should always be in a folder. Always give a folder to a block when creating it. If no folder exists yet, create the folders following this convention.

### Rule 4: Convention criticality

Metric names are what drive the business logic in Pigment. This is where the naming convention is the most important. That and folders.

You can be more lenient on Application and board names for example.

### Rule 5: case

Title Case for Applications, Boards, Frames and Dimensions (`Cost Center`).

Sentence case for everything else: metric descriptions, properties, folders (`Net revenue €`, `Account type`). Never PascalCase (`CostCenter`): names are read by humans, and spaces cost nothing in formulas (`'Cost Center'`).

## Naming Convention

Summary Table:

| Block | Pattern | Example |
|---|---|---|
| Metric | `AAA_[NN_]BBB_Description` | `REV_03_RES_Net revenue €` |
| Transaction List | `AAA_LOAD_Description (Source)` | `HEC_LOAD_Employee roster (Workday)` |
| Table | `AAA_00_Description`: `00` is the first number, so the Table shows first in its folder, before the metrics belonging to it | `REV_00_PNL summary` |
| Dimension | Singular, Title Case, spaces, nothing else | `Cost Center` |
| Subset | Parent then qualifier | `Cost Center - Active` |
| Property | Singular, no prefix; Booleans start with `Is`/`Has`; measures carry their unit | `Account type`, `Is active` |

Below, the naming convention for each block type.

### Application naming

| Pattern | Example | Use for |
|---|---|---|
| `0. Hub` | `0. Hub` | Shared dimensions, FX rates, settings |
| `N. Title` | `2. Revenue Planning` | Use-case Applications, `1.` to `9.` in process order, Title Case |
| `ZZ_Title` | `ZZ_Revenue Planning` | Retired Application |

Each Application has a code unique in the Workspace (`HUB`, `REV`, `WFP`). The code is not used in the Application's name: other Applications' metrics use it to identify the blocks reading from it.

### Folder naming and structure

Top-level folders: `N. Name (CODE)`, sentence case, numbered in process order. `Name` is a functional area, never a block type (except Dimensions). `CODE` is the area code and the position of every block inside.

| Folder | Holds |
|---|---|
| `0. Admin (ADM)` | Subfolders `01. Dimensions`, `02. Library`, `03. Settings` (only those needed); their blocks keep the `ADM` position (`ADM_SET_Actual version`) |
| `1. DATA (DATA)` | The external data loaded into this app, only if applicable |
| `N. Area (CODE)` | One per functional area/business process, examples: `2. Headcount (HEC)`, `3. Compensation (COMP)`, `4. New hires (TBH)`, `5. Payroll calc (PAY)` |
| `N. Reporting (RPT)` | Last in the series |
| `98. Archive` | Retired objects |
| Native `Security` | Never renamed; may hold `Access rights (ARM)`, `Board permissions (BPM)`, `Workflows (WKF)` (create in the UI if a tool cannot) |

Rules:
- Create every block in its folder (`folderId`); never leave one in the root. Create missing folders with `tool:create_folder`.
- Numbering: top-level folders take one digit (`0.` to `9.`); subfolders take two digits starting with their parent's (`01. Dimensions` under `0. Admin (ADM)`, `21. Pricing` under `2. Revenue (REV)`). Subfolders inherit their parent's code.
- Numbering stays contiguous; recount live with `tool:search_folders` after any change. 5 levels at most.
- An area code names an area (not a step) and never reuses a role code (no area called `CALC` or `RES`), except `DATA`.
- Board folders follow the same numbering; Boards and Frames follow `NN. Full Business Label`, Title Case, no code.

### Block naming: metrics

A metric's name is the only thing visible everywhere: explorer, formulas, Boards, search. The convention makes it answer four questions on sight:

```
AAA_[NN_]BBB_Description[ unit][ (Source system)]
```

- **Where it lives** AAA: the position code is its folder's code (`REV_` sits in `2. Revenue (REV)`). it usually represents a business process
- **In what order** [NN]: optional counter, to order metrics in complex logic chains so a human can follow them. It orders the metrics within the folder, whatever their role. Two digits, from `01` (`00` is for Tables).
- **What it is** BBB: the role code (`INP_` typed, `LOAD_` loaded, `CALC_` calculated, `RES_` result).
- **What it holds**: a plain description with its unit (`Net revenue €`).

By this convention, the block name will be `'REV_03_RES_Net revenue €'`

- `REV_`: The logic chain this metric belongs to (REVenue calculation).
- `03_`: this is the metric number 03 in the chain
- `RES_`: Role of this metric, a RESult
- `Net revenue €`: a description, sentence case, spaces not underscores, acronyms in capitals, about 40 characters.
- ` unit` on measures, no parentheses (`%`, `pp`, `€`, `LC`); ` (Source system)` in parentheses on loaded Transaction Lists.

Codes (position and role) are 3 or 4 capital letters. 4 letters that mean something (`OPEX`, `COMP`) beat 3 with no meaning (`OPX`, `CMP`).

Exceptions: `PULL` metrics take the source Application's code instead of the AAA of their folder; Dimensions take none.

#### Roles

- `SET`: settings metrics, for switchover, one dimension item for formula hard coding avoidance, all things technical
- `VAR`: used for Variables, the platfrm features
- `LOAD`: loaded from outside Pigment.
- `DATA`: aggregates a Transaction List.
- `PULL`: reads a metric shared by another Application (see `skill:sharing-data-between-applications`).
- `PUSH`: the metric this Application shares (see `skill:sharing-data-between-applications`)
- `INP`: input only, not business assumptions but actual values. A formula metric with overrides enabled is an input metric too: `INP`
- `ASP`: business assumptions
- `MAP`: (mapping/allocation)
- `RES`: an output, deliverable (KPI, statement line, report figure), short for result
- `CALC`: any other formula, intermediary calculations

If role is unclear, do your best guess.

### Dimensions and Transaction lists

Do not put suffix or prefixes for Dimensions. Simply place them in the Dimension folder.

Exceptions for deep hierarchies of several levels where a prefix can be useful, but confirm with users.
Example: C1 BU, C2 Department, C3 Cost Center

Transaction Lists hold loaded data only, never end user input: always `AAA_LOAD_Description (Source system)`. User input goes in metrics (`INP`).

## Syntax & validation rules

- **One name**: set `friendlyName` only; never `displayNameByLocale` (it hides the block from search by its name).
- **Characters**: no `.` `:` `'` `"` `/` `&` (write `PNL`), no leading digit, 100 bytes at most, no default name (`Copy of …`).
- **No duplicates** differing only by case, spacing or plural.
- **No year, version or plan type** in a name (`Budget 2027`): those are dimension items.
- **Items in formulas**: never hard-code an item; use a `SET` metric (`ADM_SET_Actual version`), a dimension property under Test & Deploy (`Is actual`), or an `ADM_VAR_` selector for a user choice.
- **Coherence**: the name matches the block's role, type, unit, folder and the dimensions it states.
- **Blocks in the root**: move any block found outside a folder into its folder with `tool:move_blocks`.
- Renaming is safe inside Pigment (dimensions with `tool:bulk_update_lists`); check outside consumers (scripts, exports).
