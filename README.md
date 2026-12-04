# Gaia

A Claude Code plugin that forges bespoke AI factories. Run `/gaia` once,
answer an interview, and she raises a custom **temple** — a pantheon of
specialized agents, laws, and workflows tuned to your account's tools,
standards, and goals.

One account can hold many temples, each shaped by its own answers: which
decisions pause for a human, which gods are rostered, which laws bind. A
temple can be strict about security and relaxed about prose, the reverse, or
exacting about both — the interview sets the dials; nothing is preordained.

See [SPECIFICATION.md](SPECIFICATION.md) for the full design.

![Gaia - Bespoke AI Factory Builder](./assets/gaia-banner.png)

## How Gaia works

Gaia is a *factory builder*, not a factory. Installing the plugin gives you
one skill, `/gaia`, which forges temples in three phases:

1. **The terrain survey.** Gaia inspects the account before asking anything:
   MCP servers, plugins, skills, agents, CLIs on PATH. Everything found
   becomes a *divine gift* candidate — a tool the temple's gods may wield.
   Sparse account? Gaia switches from surveyor to **guide**, looking up
   current best-in-class tools per category (live, from the MCP registries —
   never from stale memory) and offering to help set them up. A temple with
   few gifts is still a working temple.

2. **The interview.** Nine steps, one topic at a time: name & purpose,
   pantheon, gifts, laws, canon & roster, heraldry, review surface, cost
   tiers, and poetics (when a Muse is rostered). Every answer is drafted into
   the exact text that will land in the temple's files, shown for revision,
   and saved — you can pause after any step and resume later. Gaia never
   invents an answer you didn't give; an open question becomes a dated "not
   yet ruled" marker, not silent best practice.

3. **The forging.** The template renders into a preview directory for your
   inspection. Only on your explicit yes does anything land in `~/.claude/` —
   agents, the temple's entry skill, and its codices. Collisions stop the
   forge; nothing is ever overwritten silently.

The forged temple then answers to `/<temple>` in any repository the account
opens. On first use in a repo it **calibrates** — a read-only survey of that
repo's build commands, test runner, and conventions, cached as a profile the
gods are briefed with. Temples also carry a **temple editor** back in
`/gaia`: roster a god later, retire one, amend a codex, re-skin to a new
pantheon, or upgrade the engine when the plugin updates — all without
touching your laws.

## The pantheon

Roles are fixed; gods are skins. A temple staffs some or all of fifteen
fixed roles, and the pantheon you choose (Greek, Roman, Norse, Hindu, or your
own table) only decides their names. The **core seven** run the assembly
line:

| Role | Greek default | Duty |
|---|---|---|
| **Orchestrator** | Zeus | The main session. Decomposes, dispatches, enforces limits. Writes no production code. |
| **Architect** | Athena | Turns a request into spec + plan + tasks, with a mandatory test strategy. |
| **Builder** | Hephaestus | Implements one approved task at a time, on an isolated branch. |
| **Test hunter** | Artemis | Writes and runs tests; hunts edge cases and regressions. |
| **Reviewer** | Apollo | Independent, read-only review of the finished diff. |
| **Law-keeper** | Themis | Enforces the temple's laws: standards, canon, security, conventions. |
| **Herald** | Hermes | Commit messages, PR descriptions, changelogs — in the temple's registered style. |

The **reserve bench** is rostered when the temple's purpose calls for it:

| Role | Greek default | Duty |
|---|---|---|
| **Chronicler** | Mnemosyne | Decision log — records why choices were made. |
| **Steward** | Hestia | Housekeeping — dependencies, dead code, hygiene. |
| **Deep-keeper** | Poseidon | Data & infrastructure — databases, migrations, environments. |
| **Healer** | Asclepius | Debugger — root-causes failures the Test hunter can't explain. Staffed by default — dormant until a fix loop sticks. |
| **Victor** | Nike | Certifies the assembled whole against the original request before the Herald may draft its PR. Staffed by default — factories that skipped independent certification regretted it. |
| **Muse** | The Muses | Creative generation — narrative, design, game content. |
| **Reveler** | Dionysus | Playtester — experiences the product as a user would. |
| **Oracle** | Pythia | Researcher — answers one named question with a cited brief, so research never fills another god's context. Staffed by default — it costs nothing until a plan names a researchable question. |

Three **iron rules** bind every temple regardless of its answers: humans hold
the merge gate, writers write alone (one writing god per set of files, and
reviewers are read-only), and every god's brief must stand alone — dispatched
gods never see the Orchestrator's conversation, so everything a god needs
rides in its brief.

## How the gods work together

A request enters at the Orchestrator and moves down the assembly line. Each
stage has a playbook in the temple's `references/`, and each god is briefed
from the codices in its remit — the `.md` files holding *your* answers, which
no engine upgrade ever touches.

```mermaid
flowchart TB
    classDef god fill:#4a3b8c,stroke:#2c2259,color:#fff
    classDef reserve fill:#4a3b8c,stroke:#2c2259,color:#fff,stroke-dasharray:5 3
    classDef gate fill:#b8860b,stroke:#7a5a08,color:#fff
    classDef codex fill:#1f6f54,stroke:#144937,color:#fff
    classDef cache fill:#12707e,stroke:#0b4a54,color:#fff
    classDef engine fill:#555,stroke:#333,color:#eee

    REQ([Request]) --> ORCH

    subgraph LINE["The assembly line"]
        direction TB
        subgraph ORCH["Orchestrator — Zeus"]
            o1["calibrate.md"]:::engine
            o2["config.json"]:::codex
            o3["gifts.md"]:::codex
        end
        subgraph ARCH["Architect — Athena"]
            a1["plan.md"]:::engine
            a2["laws.md"]:::codex
        end
        GATE1{{"★ HUMAN GATE<br/>plan approval"}}:::gate
        subgraph BUILD["Builder — Hephaestus"]
            b1["build.md"]:::engine
            b2["canonical.md"]:::codex
            b3["repo profile"]:::cache
        end
        subgraph TEST["Test hunter — Artemis"]
            t1["build.md"]:::engine
            t2["repo profile"]:::cache
        end
        subgraph REV["Reviewer — Apollo"]
            r1["review.md"]:::engine
        end
        subgraph LAW["Law-keeper — Themis"]
            l1["review.md"]:::engine
            l2["laws.md"]:::codex
            l3["canonical.md"]:::codex
        end
        subgraph VICT["Victor — Nike"]
            v1["review.md"]:::engine
        end
        subgraph HER["Herald — Hermes"]
            h1["review.md"]:::engine
            h2["heraldry.md"]:::codex
        end
        GATE2{{"★ HUMAN GATE<br/>merge — always human"}}:::gate

        ORCH -->|"spec + plan + tasks"| ARCH
        ARCH --> GATE1
        GATE1 -->|"per approved task"| BUILD
        BUILD --> TEST
        TEST --> REV
        TEST --> LAW
        REV -->|"verdicts"| VICT
        LAW -->|"verdicts"| VICT
        VICT -->|"VICTORY declared<br/>(whole vs. original request)"| HER
        HER --> GATE2
    end

    style LINE fill:#f0f0f7,stroke:#9a93c4,color:#333
    class ORCH,ARCH,BUILD,TEST,REV,LAW,HER god
    class VICT reserve
```

```mermaid
flowchart TB
    classDef reserve fill:#4a3b8c,stroke:#2c2259,color:#fff,stroke-dasharray:5 3
    classDef codex fill:#1f6f54,stroke:#144937,color:#fff
    classDef cache fill:#12707e,stroke:#0b4a54,color:#fff
    classDef engine fill:#555,stroke:#333,color:#eee
    classDef note fill:#8a8a8a,stroke:#666,color:#fff,stroke-dasharray:2 2
    classDef purpose fill:#e9dcb5,stroke:#b8860b,color:#333

    subgraph BENCH["Reserve bench (rostered when needed)"]
        direction LR
        subgraph HEAL["Healer — Asclepius"]
            direction TB
            hp["unexplained failures"]:::purpose
            e1["build.md"]:::engine
            e2["repo profile"]:::cache
            hp ~~~ e1
            hp ~~~ e2
        end
        subgraph ORAC["Oracle — Pythia"]
            direction TB
            op["researchable questions"]:::purpose
            q1["cited briefs"]:::note
            op ~~~ q1
        end
        subgraph DEEP["Deep-keeper — Poseidon"]
            direction TB
            dp["data & infra tasks"]:::purpose
            d1["build.md"]:::engine
            d2["canonical.md"]:::codex
            dp ~~~ d1
            dp ~~~ d2
        end
        subgraph STEW["Steward — Hestia"]
            direction TB
            sp["hygiene passes"]:::purpose
            s1["laws.md"]:::codex
            s2["gifts.md"]:::codex
            sp ~~~ s1
            sp ~~~ s2
        end
        subgraph CHRON["Chronicler — Mnemosyne"]
            direction TB
            cp["decisions worth keeping"]:::purpose
            c1["docs/decisions/"]:::note
            cp ~~~ c1
        end
        subgraph MUSE["Muse — The Muses"]
            direction TB
            mp["creative tasks"]:::purpose
            m1["poetics.md"]:::codex
            mp ~~~ m1
        end
        subgraph REVL["Reveler — Dionysus"]
            direction TB
            xp["play-through"]:::purpose
            x1["review.md"]:::engine
            xp ~~~ x1
        end
    end

    style BENCH fill:#f0f0f7,stroke:#9a93c4,stroke-dasharray:5 3,color:#333
    class HEAL,ORAC,DEEP,STEW,CHRON,MUSE,REVL reserve
```

```mermaid
flowchart TB
    classDef codex fill:#1f6f54,stroke:#144937,color:#fff
    classDef cache fill:#12707e,stroke:#0b4a54,color:#fff
    classDef engine fill:#555,stroke:#333,color:#eee

    subgraph KEY["The files themselves"]
        direction LR
        subgraph CODICES["Codices — your answers, never touched by upgrades"]
            LAWS[("laws.md<br/>constitution + noise list")]:::codex
            CANON[("canonical.md<br/>one blessed way per need")]:::codex
            GIFTS[("gifts.md<br/>tools granted & untouched")]:::codex
            HERALDRY[("heraldry.md<br/>signed summary, attention, standards")]:::codex
            POETICS[("poetics.md<br/>creative codex + gate rulings")]:::codex
            CONFIG[("config.json<br/>roster, review surface, limits")]:::codex
        end
        subgraph ENGINE["Engine playbooks — references/, replaced by upgrades"]
            PLAN_MD["plan.md<br/>plan stage + Oracle dispatch"]:::engine
            BUILD_MD["build.md<br/>build loop + Healer dispatch"]:::engine
            REVIEW_MD["review.md<br/>tribunal, victory, herald, merge gate"]:::engine
            CALIB_MD["calibrate.md<br/>first-run survey + patches"]:::engine
        end
        subgraph CACHE["Cached — rebuilt on demand"]
            CALIB[("calibrations/&lt;repo&gt;.md<br/>the repo profile")]:::cache
        end
    end

    style KEY fill:#fafafa,stroke:#bbb,color:#333
    style CODICES fill:#eaf4ef,stroke:#1f6f54,color:#333
    style ENGINE fill:#ededed,stroke:#888,color:#333
    style CACHE fill:#e8f3f5,stroke:#12707e,color:#333
```

Reading the diagram: solid arrows are the assembly line. The small boxes
inside each god are the files it works from — gray for the engine playbook
it loads, green for the codices that ride into its brief, teal for the
cached repo profile built on first use in a repository. A dashed purple
border marks a bench-dwelling god, and the gold box atop each one names
what summons it — the Orchestrator dispatches these gods only when that
trigger appears, and only if they are rostered. The Victor is drawn on
the line because of a deliberate coupling: **the Herald may not draft a PR
until the Victor has declared VICTORY** on the assembled whole against the
original request (or the human has waived it). Without a Victor rostered,
the Orchestrator runs its own labeled checklist at that spot instead — the
gate remains, only the god changes.

Every god also has a standing remit file of its own — its agent definition in
`~/.claude/agents/<temple>-<god>.md`, with its mandate, its musts and
must-nots, and the shape of what it returns. Those are engine files: an
upgrade or a roster change re-forges them; your codices it never touches.

## What lands where

A forged temple is a handful of files with three distinct classes:

| Class | Files | Ownership |
|---|---|---|
| **Engine** | `skills/<temple>/SKILL.md`, `references/*`, `agents/<temple>-*.md` | Gaia's — replaced wholesale by upgrades and roster changes |
| **User data** | `laws.md`, `canonical.md`, `gifts.md`, `heraldry.md`, `poetics.md`, `config.json` | Yours — written only through interview flows, never by an upgrade |
| **Cached** | `calibrations/` | Disposable — rebuilt on demand |

Two invariants make upgrades safe to offer freely: no interview answer is
ever written into an engine file, and no engine content into a user-data
file.

## Repository layout

```
.claude-plugin/        plugin + marketplace manifests
skills/gaia/
  SKILL.md             the generator: routing, phases, hard rules
  references/          survey.md, interview.md, forge.md, editor.md
  scripts/             check_name.py (temple-name collision check)
  assets/
    pantheons.json     role → deity tables (Greek, Roman, Norse, Hindu)
    template/          the parameterized temple Gaia forges from
SPECIFICATION.md       the full design, with the settled-questions log
```
