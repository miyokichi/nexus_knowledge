# nexus-knowledge

## Purpose

Knowledge domain, ledger, query, and Semantica-facing services for NEXUS SEED.

## Owns

Knowledge domain, append-only ledger, query/projection helpers, consolidation, principles, Semantica-facing knowledge services.

## Does Not Own

Planner decisions, project lifecycle, observer adapters, NEXUS CLI/application flow.

## Public API

Import from $(System.Collections.Hashtable.Pkg) for the supported module API. Subpackages are kept for compatibility inside this repository, but NEXUS SEED should prefer the top-level exports and explicit adapter classes.

## Dependencies

Python standard library; optional ingest extras for pptx/docx/xlsx; json-repair only through backend consumers when installed by integrator.

## How To Test

`ash
pytest
python -c "import nexus_knowledge; print(nexus_knowledge.__name__)"
`

## How NEXUS SEED Uses It

NEXUS SEED treats this repository as a capability module and wires it from the composition root. This module must remain usable without importing 
exus_seed.

## NEXUS SEED Without This Module

Without this module, NEXUS SEED can still start its integration runtime, but the capability owned here is unavailable and must not be reimplemented in the composition root.
