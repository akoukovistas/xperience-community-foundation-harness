# How a foundation build works

This page answers the three questions people ask most:

1. [What does the agent do, and what does the build script do?](#1-who-does-what)
2. [What are the exact steps and stages?](#2-the-steps-and-stages)
3. [How is content migrated?](#3-how-content-gets-into-xperience)

The diagrams are Mermaid, so they render on GitHub and in most Markdown viewers.

## 1. Who does what

Three kinds of actor take part in a build. Only one of them talks to you.

| Actor | What it is | What it does | What it never does |
|---|---|---|---|
| **Your agent** | Claude Code in your own session, with the `kentico-foundation-builder` plugin | Reads sources no script can read (any codebase, a Figma file, notes), writes a staging folder, runs `kfb` commands, explains results, and asks you the decisions that are yours to make | Writes into the brief directly, or builds the Xperience project itself |
| **`kfb`** (the build script) | A deterministic Node CLI in this repository | Validates and merges inputs into the brief, checks readiness, compiles stage specs, provisions the project and database, starts every headless session with fixed prompts and budgets, runs the gates, decides green or failed, commits, tags and backs up | Makes a judgement call. Where it needs one, it starts a headless session and checks that session's answer against a schema |
| **Headless sessions** | Claude Code runs that `kfb` starts with `claude -p`, with no human attached | Propose the content model, write the stage specs, build each work package, judge each stage, fix what failed | Talk to you, choose their own scope, or decide that a stage passed. A gate or a schema decides that |

```mermaid
flowchart LR
    you([You])
    subgraph session[Your Claude Code session]
        agent[Your agent<br/>plugin skills]
    end
    subgraph harness[kfb: deterministic Node]
        brief[(Foundation brief)]
        pipeline[Pipeline:<br/>provision, run, gate,<br/>commit, tag]
    end
    subgraph headless[Headless Claude sessions started by kfb]
        modeler[Modeler and<br/>spec writers]
        builders[Builders]
        judges[Judges]
        fixers[Fix passes]
    end
    ws[(Xperience project:<br/>git repo + database)]

    you -- goals and decisions --> agent
    agent -- staging folder,<br/>kfb commands --> brief
    agent -- kfb build / status --> pipeline
    brief --> pipeline
    brief -- kfb model, kfb compile --> modeler
    modeler -- schema-checked answers --> brief
    pipeline -- prompts, budgets --> builders
    pipeline -- criteria --> judges
    pipeline -- blockers --> fixers
    builders --> ws
    fixers --> ws
    judges -. read only .-> ws
    pipeline -- gates, commit, tag --> ws
    pipeline -- report, status --> agent
```

### Step by step

| Step | Command | Agent | `kfb` | Headless session |
|---|---|---|---|---|
| Check the machine | `kfb doctor` | Runs it, explains the fixes | Checks tools, plugins, MCP servers, licence | None |
| Start a brief | `kfb init` | Asks you for the brand and prefix | Creates the brief folder | None |
| Bring in a codebase, Figma or notes | `kfb prepare --source staged:` | Discovers source, design and model; writes the staging folder ([STAGING.md](./STAGING.md)) | Validates every file against the brief schemas, stamps provenance, merges, records conflicts | None |
| Bring in a crawl, model JSON or Markdown | `kfb prepare --source crawl:` and others | Picks the source | Reads it with a deterministic adapter | None |
| Bring in a Kentico 13 or 12 site | `kfb ingest`, then `kfb prepare --source ingest:` | Runs the steps, relays the decisions | Reads code and database, runs the site locally, captures pages, writes records | Only to repair build errors while getting the source site running (capped per session) |
| Propose the content model | `kfb model` | Walks you through `OVERVIEW.html` | Renders the prompts, validates every answer, caches it | Modeler and verifier, tool-less, up to 2 passes |
| Check readiness | `kfb ready` | Asks you the open decisions, loops | Runs the readiness checks, refuses an incomplete brief | None |
| Compile | `kfb compile` | Shows the preview | Writes the run folder, checks each stage's build resources | Spec writers (design conventions, stage spec, stage deltas), tool-less, cached |
| Build | `kfb build --detach` | Starts it, then reports with `kfb status` | Everything in [section 2](#2-the-steps-and-stages) | Builders, judges, fix passes |
| Read results | `kfb status`, the build report | Opens the site and the report, plans follow-ups | Writes `BUILD-REPORT.md` and the Build summary admin app | None |

Two rules hold throughout:

- **`kfb` is the only writer of the brief.** Agent output arrives through a staging folder, gets validated and is
  recorded as `method: "agentic"`, so you can always tell what was read from a source and what an agent inferred.
- **A model never decides that work passed.** Gates are scripts. A judge's verdict is recomputed from its findings
  (fail if any finding is a blocker), and the criteria it grades are hash-checked before it runs.

## 2. The steps and stages

### From inputs to a built project

```mermaid
flowchart TD
    subgraph inputs[Inputs]
        design[Design:<br/>HTML/React build, captured pages, Figma]
        model[Content model:<br/>JSON, or evidence to propose one]
        notes[Custom instructions:<br/>scope, languages, constraints]
    end
    prepare[kfb prepare<br/>validate, merge, provenance]
    brief[(Foundation brief)]
    kmodel[kfb model<br/>propose the content model]
    ready{kfb ready<br/>brief complete?}
    compile[kfb compile<br/>one stage-spec.json per stage]
    build[kfb build]
    s01[Step 01: provision<br/>no model involved]
    stages[Stages 02-08<br/>in order, each must go green]
    summary[Build report +<br/>Build summary admin app]

    design --> prepare
    model --> prepare
    notes --> prepare
    prepare --> brief
    brief --> kmodel --> brief
    brief --> ready
    ready -- no: answer decisions --> brief
    ready -- yes --> compile --> build --> s01 --> stages --> summary
```

`stage-spec.json` is the single source of truth for a stage. The prompts, the requirements, the end-to-end test tables
and the judges' criteria are all rendered from it; nobody writes them by hand.

### Step 01: provisioning

Step 01 is plain code, with no model involved (`src/workspace/provision.ts`). It creates the Xperience project from
`Kentico.Xperience.Templates`, creates the database, imports the licence, creates the admin user and generates secrets
into gitignored files. It also writes the agent resources (`CLAUDE.md`, `.mcp.json`, settings) and the workspace
scripts, copies the design assets, then proves the site builds, boots and answers before the first commit and the
`stage-01-green` tag.

### The stages

Stages run strictly in order. They share one database and one Continuous Integration (CI) repository, and stage N+1
refuses to start unless stage N is green. A stage that doesn't apply to the brief is skipped, not failed.
`kfb compile --preview` shows which stages a brief enables.

| Stage | Pack | Builds | Runs when | Work packages |
|---|---|---|---|---|
| 01 | `kentico.core` | Project, database, licence, admin user | Always | None: step 01 is code |
| 02 | `kentico.brochure-site` | Content types, templates, widgets, pages and copy, navigation, design | Always | 02.1 model, 02.2 code, 02.3 content, 02.4 compose pages (3 shards), 02.5 compose |
| 03 | `kentico.localization` | Extra content languages, ported or translated | The run has extra content languages | 03.1 plumbing, 03.2 translate (one per language), 03.3 verify |
| 04 | `kentico.multi-channel` | A second website channel reusing the primary content | You confirmed a second channel | 04.1 channel, 04.2 code, 04.3 content, 04.4 compose |
| 05 | `kentico.search-maps` | Search, maps and other integrations | On by default; the compiled spec can turn it off | 05.1 search, 05.2 map, 05.3 integrate |
| 06 | `kentico.admin-localization` | Admin UI language | You chose an admin language, or there is an extra content language | 06.1 tier A, 06.2a/b/c translate (one per language), 06.3 merge |
| 07 | `kentico.forms` | Form Builder forms with placeholder recipients | A data-entry form was found | 07.1 forms |
| 08 | `kentico.migration` | Every other live page of an ingested site | The brief is a Kentico ingest with records, and you didn't narrow the scope | 08.1 migrator |

Each stage's definition, including its work packages, dependencies, budgets, timeouts and gate order, lives in
`packs/<pack>/pack.json`.

### Inside one stage

```mermaid
flowchart TD
    start([Stage N starts<br/>from stage N-1's green tag])
    render[Render prompts, requirements and<br/>e2e tables from stage-spec.json]
    up[Start the site, then check<br/>the MCP servers offer tools]
    subgraph wp[Work packages, group by group]
        A[Group A] --> B[Group B<br/>packages run in parallel] --> C[Group C ...]
    end
    gates[Gates, cheapest first]
    judges[Judges:<br/>static, read-only<br/>runtime, through Playwright]
    green{Any blocker?}
    fix[Fix pass:<br/>1st resumes the builder session<br/>2nd starts fresh from a written brief]
    out{Fix attempts left?<br/>max 2}
    checkpoint[Checkpoint:<br/>serialize content, secret scan,<br/>commit, tag stage-NN-green,<br/>back up the database]
    failed([Stage failed:<br/>later stages are blocked])
    next([Next stage])

    start --> render --> up --> wp --> gates --> judges --> green
    green -- no --> checkpoint --> next
    green -- yes --> out
    out -- yes --> fix --> gates
    out -- no --> failed
```

What happens in each part:

- **Work packages** are headless builder sessions. Each owns either `code` or `content`, and works only on its own
  package. A later group starts only when the earlier group finished. Some packages fan out: 02.4 runs three sessions
  over different pages, and the translation packages run one session per language.
- **Gates** are scripts, run cheapest first. One pass runs every gate whose prerequisite gates passed, so a fix pass
  sees every blocker at once. Stage 02's order is: `static`, `build`, `codegen`, `unit`, `e2e-lint`, `ci-store`,
  `ci-xml`, `boot`, `smoke`, `e2e`, `a11y`, `design`, `chrome`. Stage-specific gates slot in: `search` (05), `forms`
  (07), `migration` (08).
- **Judges** grade every acceptance item once. The static judge is sandboxed and read-only. The runtime judge only
  grades what the rendered site shows.
- **Fix passes** get the requirement, where it was reported and the evidence it isn't met, never a suggested fix.
- **Checkpoint**: a stage is green only when the next stage can start from it. The CI repository matches the database,
  the working tree is clean, no generated secret is in the commit, and a database backup exists.

An interrupted build continues with `kfb resume <workspace>`; green stages in the run's journal are not rebuilt.

## 3. How content gets into Xperience

Every page in the brief, in every language it has, is built as a real Xperience page with its real copy. Content is
created through the **Management API** (the Management MCP, or the workspace's `Invoke-ManagementApi.ps1` wrapper),
never by writing database rows or CI files by hand. It reaches git by being serialized into the CI repository with the
site stopped.

There are two routes. Which one a page takes depends on where the source came from.

| | Route A: designed pages | Route B: bulk migration |
|---|---|---|
| Applies to | Every source: design builds, codebases, crawls, Markdown, notes. For a Kentico ingest, the slice | Kentico 13 or 12 ingest only: every live page outside the slice |
| Stage | 02 (plus 03 and 04 for languages and the second channel) | 08 |
| Who writes the content | Builder sessions, page by page | A migrator script (`tools/migrate/run.mjs`) that a builder writes once |
| Source of the copy | `build_resources/content_source`: the verbatim copy of each source page | `build_resources/migration/records/`: one record per page, with its fields and Page Builder content |
| Proved by | `ci-xml`, `smoke`, `e2e`, `design`, `chrome` gates and the judges | The same gates plus the `migration` gate, which reruns the migrator over every record |

### Route A: designed pages (stage 02)

```mermaid
flowchart TD
    src[Source pages:<br/>crawl, codebase, design build, Markdown]
    cs[content_source/<br/>verbatim copy per page and language]
    assets[ASSET-MANIFEST.json + assets<br/>copied to the upload folder by step 01]
    m021[02.1 model<br/>content types, schemas, taxonomies]
    m022[02.2 code<br/>widgets, sections, templates]
    m023[02.3 content]
    up[1. Upload every asset<br/>as an asset item]
    items[2. Reusable content items<br/>with the real copy]
    tree[3. Page tree, parents first,<br/>each page referencing its item]
    pub[4. Publish every language variant]
    m024[02.4 compose pages x3<br/>Page Builder sections and widgets]
    m025[02.5 compose<br/>code the pages still need, tests]
    ci[Serialize to the CI repository<br/>site stopped, ci-store gate]
    git[(Commit +<br/>stage-02-green)]

    src -- kfb prepare --> cs
    src -- kfb prepare --> assets
    m021 --> m022
    m021 --> m023
    cs --> m023
    assets --> m023
    m023 --> up --> items --> tree --> pub
    m022 --> m024
    pub --> m024 --> m025 --> ci --> git
```

The rules every builder follows:

- **Copy is never invented.** Page text comes from `content_source`, and the builder doesn't paraphrase or translate
  copy a source file already holds. Wherever copy had to be adapted, it's listed in `docs/content-inventory.md`.
- **Canonical item, thin page.** Each business object (a person, an event, a service) is a reusable content item. The
  page is a wrapper that references it through a selector.
- **Links are selectors**, never hand-typed internal URLs.
- **Every page gets its `SEORouteKey` when it's created**, and every language variant is published.
- **Real assets only.** Every image in the manifest is uploaded; a generated placeholder fails the stage.

Stages 03 and 04 follow the same pattern for extra languages and for the second channel.

### Route B: bulk migration of an existing Kentico site (stage 08)

A Kentico 13 or 12 site is read rather than crawled. The slice designs the site; the records carry the rest.

```mermaid
flowchart TD
    subgraph ingest[kfb ingest, before the brief]
        scan[scan<br/>code + database, read-only:<br/>page types, widgets, forms, modules]
        run[run<br/>start the source site locally]
        capture[capture<br/>render the slice: the fewest pages<br/>covering every template, widget<br/>and page type, plus navigation]
        records[records<br/>one record per live page:<br/>tree, URL, fields, Page Builder content]
        scan --> run --> capture
        run --> records
    end
    subgraph stage08[Stage 08]
        learn[Builder compares each designed page's<br/>record with what was built for it:<br/>that pair is the mapping]
        write[Writes tools/migrate/run.mjs:<br/>idempotent, ledger per source item]
        pass1[Pass 1: every page,<br/>parents before children]
        pass2[Pass 2: content and Page Builder,<br/>links become selectors,<br/>assets downloaded once and reused]
        learn --> write --> pass1 --> pass2
    end
    capture -- design references, copy --> s02[Stages 02-07<br/>build the slice as designed pages]
    records -- MIGRATION.json + records/ --> learn
    s02 -- designed pages are<br/>the worked examples --> learn
    pass2 --> gate[migration gate:<br/>runs the migrator over every record twice]
    gate --> checks[Every record migrated<br/>2nd run changes nothing<br/>redirects answer<br/>pages sit under their parents<br/>no links or assets on the source host]
```

What makes this safe to run over thousands of pages:

- **The gate runs the migrator, not the builder.** A fix pass that changes the mapping is reapplied to every page, not
  just the ones the builder tried. A page corrected by hand would be overwritten on the next run, so builders fix the
  mapping instead.
- **Idempotent by ledger.** `.harness/migration/ledger.json` maps every source page, linked item, image and file to
  what it created. A second `--all` run must create and change nothing.
- **One bad record doesn't stop the run.** It's marked `failed` in the ledger with its error, and the gate reports it.
- **What's left behind is written down.** `docs/MIGRATION-REPORT.md` lists pages per source type, the widget mapping,
  redirects, and every value that wasn't carried over and why.

**Scope.** By default, stage 08 migrates every live page of an ingested site. It migrates only the designed pages when
you supplied your own sitemap, or when the brief's scope says `migration.decision: designed-only`
(`src/compile/migration.ts`).

### How content survives from stage to stage

The database and the CI repository are shared by every stage. At each checkpoint, the content is serialized to the CI
repository, committed with the code and tagged, and the database is backed up. The `ci-store` gate fails a stage whose
database and CI repository disagree, because content that isn't serialized doesn't exist for the next stage or for
the team that clones the result.
