# 0003 – English as the only repository language

- Status: Accepted
- Date: 2026-12-22
- Affects rules: GEN-01

## Context

The project is meant as an open-source community project. Contributors and AI agents work best with one consistent language.

## Decision

Everything in the repository is written in English: code, identifiers, comments, documentation, ADRs, agent prompts, commit messages, issue and PR texts.

Exception: the existing documents in `research/` stay in German. They are background only and not binding.

## Consequences

- Positive: open to the community; consistent prompts and docs.
- Negative: research documents must be translated when their content becomes binding (move it into an ADR or the architecture document).
