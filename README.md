# PP-SPEC-041: Proof of Efficacy Mapping to OWASP Top 10 for Agentic Applications

<!-- DRAFT-BANNER -->
> **DRAFT, under revision (December 7, 2026).** This specification is being corrected. Do not implement against this version until this notice is removed.

**Status:** DRAFT v0.2  
**Author:** Craig Thomas Ellrod  
**License:** CC BY 4.0. See LICENSE.md.

**Normative specification:** [`PP-SPEC-041-OWASP-Top-10-Agentic-Applications-Mapping.md`](./PP-SPEC-041-OWASP-Top-10-Agentic-Applications-Mapping.md)

## Purpose

This repository defines a Proof Protocol mapping between the OWASP Top 10 for Agentic Applications and Proof Protocol evidence, efficacy, and proof semantics.

The OWASP risk categories are treated as pluggable inputs describing what may be tested. Proof Protocol remains framework-agnostic and independently establishes whether a selected control performed as claimed.

## Repository contents

- `PP-SPEC-041-OWASP-Top-10-Agentic-Applications-Mapping.md` — normative mapping specification
- `README.md` — repository overview
- `LICENSE` — license for original Proof Protocol material
- `CONTRIBUTING.md` — contribution guidance
- `CITATION.cff` — citation metadata

## Architectural principle

> **Threat frameworks are pluggable inputs to Proof Protocol. Proof Protocol is framework-agnostic.**

External frameworks identify what may be tested. Proof Protocol independently establishes whether a control worked and what evidence proves the result.

## Ownership and external-framework notice

This Proof Protocol mapping is independently authored. OWASP names, risk identifiers, trademarks, and upstream materials remain subject to their applicable ownership and licensing. Mapping establishes interoperability, not dependency, endorsement, or transfer of ownership.
