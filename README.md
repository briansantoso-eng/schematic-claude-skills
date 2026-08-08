# Schematic Claude Skills

A suite of [Claude Code](https://claude.com/claude-code) skills that turn a large,
inheritance-driven reference database into something you can ask questions of in plain
English — and that produces the Excel change requests a governance process actually
accepts.

Built for an enterprise registry system where products, areas and modules are arranged in
an inheritance tree, and where a "small" configuration change quietly implies a dozen
downstream rows. The skills query the live database, resolve the inheritance, and generate
the deliverable.

> **Note on scope.** This is a sanitised, public description of a suite I built and use in a
> corporate environment. Server names, schema details, domain codes and the reference
> document that encodes them are not included here. The architecture, design decisions and
> tooling patterns are the point.

---

## What it does

| Skill | Answers |
| --- | --- |
| **Criteria Library** | *What areas exist under this product? Which change types can this module use? What priorities are valid here?* — read-only lookups against the live registry |
| **Registry Change Designer** | *I need a new module that behaves like this existing one.* — resolves inheritance, validates the request, writes a before/after Excel sheet |
| **Release Group Routing** | *Which team does this route to? What breaks if we retire this code?* — routing lookups and retirement impact analysis |

All three read from a **single shared reference document** that describes how the data is
shaped. None of them hold data of their own.

---

## Three design decisions worth stealing

### 1. One reference file, never copied

The database structure used to live inside each skill. It drifted — the same broken query
sat in three places for months, each one confidently wrong.

Now the structure lives in exactly one document. The skills describe *what to do*; the
reference describes *how the data is shaped*. Fix it once and every skill is correct.

### 2. No hard-coded codes, anywhere

There is deliberately no list of product or area codes in the skills, the reference, or
this README. The registry changes; a written list drifts; **a drifted list is worse than
none**, because it reads as authoritative right up until it is wrong.

Every code comes from a live query, every time. When the same code means different things
in different registries — which happens — the answer states which registry it came from,
and gives both if the question is ambiguous.

### 3. Refuse rather than guess

The generators are validators first. A sheet is not written if:

- the proposed new code already exists anywhere in the registry
- the reference item has configuration that would **not** be inherited by the copy
- a row needs a human decision — those are flagged and never applied automatically

A `--summary` flag prints the full diff and writes nothing, so a change can be scoped
before it is committed to.

---

## The inheritance problem

The interesting part of this domain is that inheritance is implicit and asymmetric.

A new module *usually* inherits its behaviour from the product above it, so replicating one
takes a handful of rows. But if the parent product has no active inherited configuration,
that inheritance contributes **nothing** — and every single setting needs its own explicit
row.

The two cases look identical from the outside and differ by roughly 4× in effort. The
replication tool checks which one you are in *before* you size the job, which is the whole
reason it exists.

The same asymmetry drives the routing analysis: routing rules live outside the registry and
key on registry codes, so **retiring a code is a routing change even though no routing row
is edited**. Rules simply stop matching, and the global fallback absorbs it silently
instead of erroring. The skill surfaces that blast radius up front.

---

## How it's built

```text
.claude/
├── skills/                      Claude discovers these automatically
│   ├── criteria-library/SKILL.md
│   ├── registry-change-designer/SKILL.md
│   └── release-group-routing/SKILL.md
└── commands/                    typed /name shortcuts (thin wrappers)

reference/
└── registries.md                the single source of structural truth

tools/
├── build_registry_change.py     one new item, copying an existing one
├── build_product_replication.py one whole product mirroring another
└── template.xlsx                Excel output template
```

**Skills vs. slash commands.** A skill fires when Claude reads its description and decides
your request matches. A slash command fires when you type it. The commands here are thin
wrappers over the skills, so `/criteria-library` and *"what priorities are valid for this
area?"* reach the same place. The skills work with no slash commands at all — writing the
`description` as a **trigger** rather than a title is what makes that work.

**Runs two ways.** In VS Code the skills execute SQL and write files directly. On the web
they hand you the query to run yourself and you share the results back — same skills, no
database or filesystem access.

---

## Usage

Ask in plain English:

```text
"What areas exist under <product>?"
"Which change types can a module in <product>/<area> use?"
"Create a new module in <area> for <product>, matching <existing module>"
"What routes to team X, and what breaks if we retire <code>?"
```

Or drive the generators directly:

```bash
# Scope first — prints the diff, writes nothing
python tools/build_product_replication.py \
  --reference <SOURCE> --target <TARGET> --summary

# Then generate the sheet
python tools/build_registry_change.py \
  --product <PRD> --area <ARE> --reference <EXISTING> \
  --new <NEW> --new-desc "Description"
```

Output is a before/after comparison sheet: current state on the left, proposed state on the
right, unchanged rows carried through for context, and only the rows a reviewer actually
needs to see.

---

## Setup

Requires Python 3.11+, `openpyxl`, and `sqlcmd` on your `PATH` (the VS Code **MSSQL**
extension is the easiest way to get it).

Connection details are supplied via environment variables — nothing is committed:

```bash
export REGISTRY_DB_SERVER="your-sql-server"
export REGISTRY_DB_NAME="your-database"
```

Authentication is Windows Integrated; the tools pass no credentials of their own and hold
no connection state. Server and database are always passed explicitly on every call, so a
query cannot land on the wrong instance.

For Claude to discover the skills: `.claude/` must sit at the **root of the folder you
opened**, each skill must be its own folder containing a file named exactly `SKILL.md`, and
you must reload the window and start a new chat after any change. Discovery fails silently
on all three, which is worth knowing before you spend an afternoon on it.

---

## Stack

Claude Code (Skills + slash commands) · Python · `openpyxl` · T-SQL · SQL Server

---

**Brian Santoso** — Data Solutions Architect, Sydney
[github.com/briansantoso-eng](https://github.com/briansantoso-eng) · brian.santosoeng@gmail.com
