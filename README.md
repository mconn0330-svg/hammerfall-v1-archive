# hammerfall-v1-archive

Pre-refounding pipeline work from Hammerfall Solutions, preserved for historical
reference and future Feat restoration.

## What is this?

This repository contains the autonomous software development pipeline that
Hammerfall Solutions originally built — the five-agent coordination system
(project_manager, ux_lead, be_dev, fe_dev, qa_engineer) operating under Helm's
technical direction, plus the research and design agents (Scout, Muse) that
supported them.

During the April 2026 refounding, Hammerfall pivoted from "Autonomous AI
Organization for software development" to "Ambient intelligence (Helm) that can
also operate a software development pipeline." The pipeline work was not wrong;
it became one capability among many. This repository preserves it.

## When will it return?

The pipeline will be restored as Helm's **Software Development Feat** when the
Feats framework is built in Stage 4 of the Helm Roadmap (see
[hammerfall-solutions/founding_docs/Helm_Roadmap.md](https://github.com/mconn0330-svg/hammerfall-solutions/blob/main/founding_docs/Helm_Roadmap.md)).

At that point, Scout, Muse, and the project agents return as tools Helm uses
when operating in software-development mode — not as siblings to his cognitive
architecture, but as capabilities within a Feat he invokes.

## Do not modify

This repository is a historical artifact. The work here is complete as of
refounding. Changes to pipeline machinery happen in the main
hammerfall-solutions repo when the Software Development Feat is restored, not
here.

## Contents

- `bootstrap.sh` — pipeline project bootstrapper (v4.1)
- `staging_area/` — project requirements drop zone + Dummy Task project outputs
- `project_structure_template/` — per-project agent template
- `agents/muse/` — pipeline UX agent
- `agents/scout/` — pipeline research agent
- `agents/shared/session_protocol.md` — shared pipeline session mechanics
- `scripts/sync_projects.sh` — pipeline project sync
- `active-projects.md` — pipeline project registry
- Historical pipeline project artifacts

## Companion repository

[hammerfall-solutions](https://github.com/mconn0330-svg/hammerfall-solutions) —
the main Helm development repository.
