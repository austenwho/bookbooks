# Architecture.md

Current-state architecture of Bookbooks.org: what the system looks like now, and how its pieces relate. Maintained by the Software Project Architect (SPA) agent, kept up to date as the design evolves — this is not a historical log. For *why* a given piece of the architecture was chosen, see [Decisions.md](./Decisions.md).

## Table of Contents

1. [Overview](#overview)
2. [Infrastructure Architecture](#infrastructure-architecture)
3. [Software Components](#software-components)
4. [Data Architecture](#data-architecture)
5. [Third-Party Integrations](#third-party-integrations)

## Overview

_No architecture has been decided yet — the project is still in scaffolding stage. This section will summarize the overall system once foundational choices (cloud platform, core services, primary datastore) are made._

## Infrastructure Architecture

_Not yet decided. This section will describe the cloud platform and core infrastructure (compute, networking, data stores, messaging, etc.), and will note which software components (see [Software Components](#software-components)) run within each piece of infrastructure, linking to their detailed entries rather than duplicating them here._

## Software Components

_No components exist yet. Each component will get its own subsection here once it exists: its purpose, tech stack, how it fits into the infrastructure above, and the design pattern(s) it uses._

## Data Architecture

_Not yet decided — schema design, indexing/view strategy, replication/distribution strategy, etc. will be documented here once a primary datastore is chosen (see [Decisions.md](./Decisions.md))._

## Third-Party Integrations

_None yet._
