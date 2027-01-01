# Epsilon Runtime Eclipse - Project Documentation

## Project Overview


**Repository:** BlackBeltTechnology/epsilon-runtime-eclipse
**License:** Eclipse Public License 2.0 (EPL-2.0)
**Java Version:** 21 (Zulu JDK)
**Build System:** Maven 3.9.4 with Tycho 4.0.13

1. Packages the [Eclipse Epsilon](https://www.eclipse.org/epsilon/) model transformation framework (version 2.8) as installable Eclipse features
2. Produces a P2 update site aggregating 112+ artifacts (Epsilon engines, model connectors, and third-party libraries)
3. Provides a custom runtime feature (`epsilon-runtime.feature`) that wraps the `hu.blackbelt.epsilon.runtime-execution` plugin
4. Supports model-to-model transformation, code generation, model validation, comparison, migration, and refactoring using Epsilon language dialects (EOL, ETL, EVL, EGL, EGX, EML, ECL)

## Code Instructions

1. First think through the problem, read the codebase for relevant files.
2. Before you make any major changes, check in with me and I will verify the plan.
3. Please every step of the way just give me a high level explanation of what changes you made.
4. Make every task and code change you do as simple as possible. We want to avoid making any massive or complex changes. Every change should impact as little code as possible. Everything is about simplicity.
5. Maintain a documentation file that describes how the architecture of the app works inside and out.
6. Never speculate about code you have not opened. If the user references a specific file, you MUST read the file before answering. Make sure to investigate and read relevant files BEFORE answering questions about the codebase. Never make any claims about code before investigating unless you are certain of the correct answer - give grounded and hallucination-free answers.
7. For implementation use TDD (Test-Driven Development): write or update tests first to define the expected behaviour, verify they fail, then write the minimal implementation to make them pass.
8. Use DRY (Don't Repeat Yourself): extract reusable logic into separate classes, utilities, or components. If the same pattern appears in multiple places, refactor it into a shared helper.

## Directory Structure

```
epsilon-runtime-eclipse/
├── pom.xml                              # Parent POM (version, modules, profiles, plugin management)
├── .mvn/                                # Maven Wrapper config and JVM settings
├── epsilon-runtime.feature/             # Custom BlackBelt runtime feature
├── org.eclipse.epsilon.core.feature/    # Epsilon core runtime
├── org.eclipse.epsilon.core.dt.feature/ # Epsilon core development tools
├── org.eclipse.epsilon.emf.feature/     # EMF model connector
├── org.eclipse.epsilon.emf.dt.feature/  # EMF development tools
├── org.eclipse.epsilon.emc.*.feature/   # Model connectors (CSV, GraphML, HTML, JDT, Spreadsheets)
├── org.eclipse.epsilon.*.dt.feature/    # Development tool features (matching each connector)
├── org.eclipse.epsilon.flexmi.feature/  # FlexMI support
├── org.eclipse.epsilon.hutn.feature/    # HUTN (Human Usable Textual Notation)
├── org.eclipse.epsilon.picto.feature/   # Model visualization
├── org.eclipse.epsilon.simulink.feature/# Simulink model connector
├── org.eclipse.epsilon.uml.feature/     # UML model connector
├── org.eclipse.epsilon.sirius.widget.feature/ # Sirius widget integration
├── org.eclipse.epsilon.evl.emf.validation.feature/ # EMF validation
├── org.eclipse.epsilon.ewl.emf.feature/ # EWL/EMF integration
├── org.eclipse.epsilon.ewl.gmf.feature/ # GMF editor integration
├── org.eclipse.epsilon.eunit.dt.emf.feature/ # EUnit testing for EMF
├── site/                                # P2 update site (category.xml + aggregation POM)
├── .github/workflows/                   # CI/CD pipelines
└── logback-test.xml                     # Test logging configuration
```

## Core Modules

### Custom Runtime

| Module | Type | Purpose |
|--------|------|---------|
| `epsilon-runtime.feature/` | Eclipse Feature | Wraps `hu.blackbelt.epsilon.runtime-execution` — the BlackBelt Epsilon execution engine plugin |

### Epsilon Core Features

| Module | Type | Purpose |
|--------|------|---------|
| `org.eclipse.epsilon.core.feature/` | Eclipse Feature | Core Epsilon parsers and execution engines |
| `org.eclipse.epsilon.core.dt.feature/` | Eclipse Feature | Eclipse IDE development tools for Epsilon languages |

### EMF Integration Features

| Module | Type | Purpose |
|--------|------|---------|
| `org.eclipse.epsilon.emf.feature/` | Eclipse Feature | EMF-based model management |
| `org.eclipse.epsilon.emf.dt.feature/` | Eclipse Feature | EMF development tools for Eclipse |
| `org.eclipse.epsilon.evl.emf.validation.feature/` | Eclipse Feature | EMF model validation using EVL |
| `org.eclipse.epsilon.ewl.emf.feature/` | Eclipse Feature | EWL wizard integration with EMF |
| `org.eclipse.epsilon.ewl.gmf.feature/` | Eclipse Feature | GMF graphical editor integration |
| `org.eclipse.epsilon.eunit.dt.emf.feature/` | Eclipse Feature | EUnit testing tools for EMF models |
| `org.eclipse.epsilon.flexmi.feature/` | Eclipse Feature | FlexMI flexible model import |
| `org.eclipse.epsilon.flexmi.dt.feature/` | Eclipse Feature | FlexMI development tools |

### Model Connector Features

| Module | Type | Purpose |
|--------|------|---------|
| `org.eclipse.epsilon.emc.csv.feature/` | Eclipse Feature | CSV file model connector |
| `org.eclipse.epsilon.emc.csv.dt.feature/` | Eclipse Feature | CSV development tools |
| `org.eclipse.epsilon.emc.graphml.feature/` | Eclipse Feature | GraphML model connector |
| `org.eclipse.epsilon.emc.html.feature/` | Eclipse Feature | HTML model connector |
| `org.eclipse.epsilon.emc.html.dt.feature/` | Eclipse Feature | HTML development tools |
| `org.eclipse.epsilon.emc.jdt.feature/` | Eclipse Feature | Java source code model connector via JDT |
| `org.eclipse.epsilon.emc.jdt.dt.feature/` | Eclipse Feature | JDT development tools |
| `org.eclipse.epsilon.emc.spreadsheets.feature/` | Eclipse Feature | Spreadsheet model connector (generic) |
| `org.eclipse.epsilon.emc.spreadsheets.excel.feature/` | Eclipse Feature | Excel-specific spreadsheet connector |
| `org.eclipse.epsilon.emc.spreadsheets.excel.dt.feature/` | Eclipse Feature | Excel development tools |

### Additional Features

| Module | Type | Purpose |
|--------|------|---------|
| `org.eclipse.epsilon.hutn.feature/` | Eclipse Feature | HUTN (Human Usable Textual Notation) parser |
| `org.eclipse.epsilon.hutn.dt.feature/` | Eclipse Feature | HUTN development tools |
| `org.eclipse.epsilon.picto.feature/` | Eclipse Feature | Picto model visualization |
| `org.eclipse.epsilon.simulink.feature/` | Eclipse Feature | Simulink model connector |
| `org.eclipse.epsilon.simulink.dt.feature/` | Eclipse Feature | Simulink development tools |
| `org.eclipse.epsilon.sirius.widget.feature/` | Eclipse Feature | Sirius widget for embedding Epsilon in Sirius |
| `org.eclipse.epsilon.uml.feature/` | Eclipse Feature | UML model connector |
| `org.eclipse.epsilon.uml.dt.feature/` | Eclipse Feature | UML development tools |

### Update Site

| Module | Type | Purpose |
|--------|------|---------|
| `site/` | P2 Site | Aggregates all features + 112 third-party artifacts into a P2 repository; uses `p2-maven-plugin` and `category.xml` for categorization |

## Technology Stack

### Core Technologies
- **Eclipse Epsilon 2.8** — upstream model transformation framework (sourced from `download.eclipse.org/epsilon/updates/2.8`)
- **Eclipse Tycho 4.0.13** — Maven plugin for building Eclipse plugins, features, and P2 sites
- **Eclipse EMF** — core modeling framework required by Epsilon
- **p2-maven-plugin 2.1.0** — generates the P2 update site from Maven artifacts

### Build & Quality
- **Maven 3.9.4** with Maven Wrapper (`./mvnw`)
- **flatten-maven-plugin 1.1.0** — CI-friendly `${revision}` versioning
- **JaCoCo 0.8.16** — code coverage
- **SonarQube (sonar-maven-plugin 3.9.1.2184)** — static analysis
- **Surefire 3.5.1** — test execution with JDK 21 module opens
- **Logback 1.5.12 / SLF4J 2.0.15** — logging
- **Lombok 1.18.48** — boilerplate reduction (with delombok plugin)

## Build Commands

```sh
# Full build (all modules + P2 site)
./mvnw clean install

# Run tests only
./mvnw clean test

# Build a single module
./mvnw clean install -pl <module-name>

# Skip tests
./mvnw clean install -DskipTests

# Build with artifact signing
./mvnw clean install -Psign-artifacts

# Deploy to judong Nexus
./mvnw clean deploy -Prelease-judong

# Upload P2 site to judong
./mvnw clean deploy -Prelease-p2-judong
```

### Maven Profiles

| Profile | Purpose |
|---------|---------|
| `sign-artifacts` | GPG-sign artifacts using `sign-maven-plugin` |
| `release-dummy` | Deploy to local `/tmp/` directory for testing |
| `release-judong` | Deploy to judong Nexus (`nexus.judo.technology`) |
| `release-central` | Deploy to Maven Central via Sonatype OSSRH |
| `release-p2-judong` | Upload P2 repository to judong Nexus via WebDAV |
| `generate-github-asciidoc-diagrams` | Generate PNG diagrams from AsciiDoc using PlantUML |
| `update-source-code-license` | Update EPL-2.0 license headers in all source files |

## Key Configuration Files

| File | Purpose |
|------|---------|
| `pom.xml` | Parent POM: module list, dependency management, plugin configuration, profiles |
| `.mvn/jvm.config` | JVM arguments for Maven builds (`-Xms1024m -Xmx2048m`, `--add-opens` flags) |
| `.mvn/extensions.xml` | Maven wagon extensions for file and WebDAV artifact transport |
| `logback-test.xml` | Logback configuration for test execution (console appender, INFO level) |
| `site/category.xml` | P2 update site category definitions (17 categories) |
| `site/pom.xml` | P2 site generation: 112+ artifact list, p2-maven-plugin configuration |
| `*/src/main/resources/feature.xml` | Eclipse feature descriptors (included plugins, imported dependencies) |
| `.github/workflows/build.yml` | Main CI pipeline: build, test, deploy, release |
| `.github/workflows/release.yml` | Release orchestration: creates PRs to master and develop |

## Development Environment

**Required:**
- Java 21 JDK (Zulu distribution recommended)
- Maven 3.9.4+ (or use the included `./mvnw` wrapper)
- Git

**Optional:**
- Eclipse IDE (for working with feature.xml files)
- Access to `nexus.judo.technology` (for deployment)

## Git Workflow

- **Main Branch:** `develop`
- **Stable Branch:** `master`
- **Versioning:** `2.8.0-SNAPSHOT` using `${revision}` CI-friendly versioning
- **Strategy:** GitFlow — feature, release, bugfix, support, and hotfix branches
- **Commit Rule:** Every commit must reference a JIRA ticket (`JNG-xxx`)
- **Branch Naming:** `feature/JNG-NUMBER_short_summary`, `bugfix/JNG-NUMBER_short_summary`
- **Issue Tracking:** [JIRA](https://blackbelt.atlassian.net/jira/) (JNG project)

## Important Notes

1. This project contains **no custom Java source code in most modules** — the feature modules are descriptors that package upstream Eclipse Epsilon plugins. The only custom plugin is `hu.blackbelt.epsilon.runtime-execution` referenced by `epsilon-runtime.feature`.
2. The `site/pom.xml` is the most complex file (800+ lines) and defines the full artifact dependency graph for the P2 site. Changes to Epsilon version or adding new features typically require edits here.
3. Version updates are handled via CI — the `${revision}` property in the parent POM is overridden by the build pipeline. Do not hardcode version numbers in module POMs.
4. The build requires significant memory (`-Xmx2048m`) due to the size of the P2 site generation.
5. Upstream Epsilon artifacts are sourced from the P2 repository at `https://download.eclipse.org/epsilon/updates/2.8` — the version is controlled by the `epsilon-version` property (`2.8.0.202502191012`).

## Related Documentation

- [README.md](README.md) — Project overview and Epsilon language reference
- [CONTRIBUTING.md](CONTRIBUTING.md) — Development setup and submission guidelines
- [CI Flow](.github/CIFLOW.md) — Branching strategy, version numbering, and CI/CD pipeline details
- [Eclipse Epsilon Book](https://www.eclipse.org/epsilon/doc/book/) — Comprehensive guide to Epsilon languages

<!-- dox-doctrine -->
## Documentation Update Protocol (WRITE discipline)

Per-directory `AGENTS.md` files form a tree. Each directory `AGENTS.md` is the
per-file record for the files in that directory. This module-root `AGENTS.md`
holds doctrine + architecture pointers only — never a per-file index.

**Keep the root lean.** This file loads into every agent turn — every byte costs
tokens on every turn. A verbose root file buries the rules the model must follow
(signal dilution) and measurably degrades adherence; a lean file keeps doctrine
salient. Default assumption: your update does NOT belong in the root — route it
by the table below.

**Route every doc update by kind:**

| Kind of update | Goes in |
|---|---|
| New file in a directory, or its per-file detail / change history | Nearest directory `AGENTS.md`. Add a `` | `<basename>` | <purpose> | `` row, path-alphabetical. |
| Data flow, protocol, architecture rationale | `docs/architecture.md` or a `docs/<topic>.md` |
| End-user / developer setup | `README.md` |
| Cross-cutting rule every agent needs every turn (rare) | this module-root `AGENTS.md` |

**Read before editing (chain walk).** Before editing a file, read the nearest
`AGENTS.md` chain root→leaf so you know the file's recorded purpose, contracts,
and change history. Do not edit blind.

**Update after editing (closeout pass).** After changing a file, update its row
in the nearest directory `AGENTS.md`: find the file's row, update its purpose in
place; if absent, add it in path-alphabetical order. New directory → scaffold
its `AGENTS.md`. One row per file. The purpose carries a one-line summary, key
exported symbols, contracts/invariants, and `See change: <id>` history.

**Row style (caveman).** Short declarative fragments. Drop articles. Subject →
verb → object, present tense. One fact per row. Prefer concrete tokens (paths,
symbols, env vars) over prose. Keep identifiers verbatim.

**Size rule — split an over-large directory `AGENTS.md` file-based.** pi
auto-injects a directory `AGENTS.md` on every turn when cwd sits at/below it, so
an over-large directory `AGENTS.md` is not supported. Split it file-based: a row
exceeding the length threshold promotes to a per-file `<File>.AGENTS.md`
sidecar carrying that file's full detail (including every `See change:`). The
sidecar is pull-only — its name is not `AGENTS.md`, so pi never auto-injects it
— yet it stays search-indexed (`agents` doc_type). The directory `AGENTS.md`
keeps a one-line summary plus a `→ see `<File>.AGENTS.md`` pointer. Rows within
the threshold stay verbatim (lossless).

## Finding docs (READ discipline)

`kb_*` tools are faster and cheaper than raw search — they return a one-line
purpose + key exports per file, not raw bytes. **This fires on the ACTION, not
the intent** — before you `grep`/`rg` for a symbol, `cat`/read a file to learn
what it does, or chase an import, the kb call goes first. It fires **even
mid-task when you already know the file**; knowing the file does not exempt you.
When your reflex is the left column, run the right column instead:

| You're about to… | Do this FIRST instead |
|---|---|
| `grep -rn "SymbolName" src/` — find where a fn / type / const lives | `kb_search --doc-type agents "SymbolName"` — tree indexes key exports per file |
| `grep -rn "feature\|topic" src/` — how does X work / where's X handled | `kb_search "feature topic"` |
| `cat` / read a file just to learn its purpose before editing | `kb agents <path>` — one-line purpose + exports + change history |
| chase imports / callers across files | `kb_neighbors <path\|heading>` |
| read one doc section in full | `kb_get <path> <section>` |

**Fall-through (explicit):** if the kb call returns nothing relevant, `rg` /
source read is allowed — then add the missing directory `AGENTS.md` row per the
WRITE discipline. kb does NOT replace grep; it goes first.

<!-- dox-check -->
## Pull request check for `AGENTS.md` rows

Which files need a row: files in a directory that has an `AGENTS.md`. Files in the repository root need none, and files
in an existing directory without an `AGENTS.md` need none until it gets one; never add them to this file. A new source
directory gets its own `AGENTS.md`. Without the `kb_*` tools, search with `rg` and read the files directly.

`.github/workflows/dox.yml` reports on a pull request: a changed file whose row was not updated, a deleted file that still
has a row, and in `src/` also a new file without a row, a new directory without an `AGENTS.md`, and a new row that
names a missing file. It does not ask for changes to `pom.xml` rows. With `--mode warn` in the workflow it only reports, with `--mode fail` it fails the pull request.
Run it before you push: `python3 .github/scripts/check-dox.py --base origin/develop` (`origin/master` in a repository
without `develop`).

Rows still right after the change? End a commit message with an empty line and then this line:
`Dox-Unchanged: <reason>`
It counts for every unchanged row of the pull request, so read them all first.
