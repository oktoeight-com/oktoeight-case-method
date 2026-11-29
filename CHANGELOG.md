# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/), and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [1.3.1] - 2026-11-29

### Changed
- The framework table now shows each field name with a bold initial (**C**ontext) instead of "C — Context".
- The README and the Agent Skill now say what CASE stands for, as the CORE Method does.

## [1.3.0] - 2026-11-28

To upgrade a 1.2.0 record, apply the requirements below.

### Changed
- Symptom now gives the expected and actual result for wrong behavior, lists the options and names the recommended one for a choice, and labels an unconfirmed diagnosis as a hypothesis.
- Evidence now gives the frequency and minimal reproduction steps for wrong behavior, or says that it could not be reproduced. The sender re-runs any reproduction steps when it is safe and practical.
- The Vague symptom check now covers a missing expected or actual result and a missing recommended option. The Unsubstantiated evidence check now covers missing frequency and reproduction steps for wrong behavior.
- The worked example now recommends PostgreSQL 16.

## [1.2.0] - 2026-11-28

The CORE, CASE, and FAST Methods now share one version number.

### Changed
- Aligned the recipient wording in "Use CASE when" with the template: a named person or public support destination.
- The README now gives the same S1, S2, S3 selection order as the Agent Skill.
- The README template uses the same `[...]` placeholders as the Agent Skill.
- The Agent Skill description now says "concrete blocker", as the README does.
- Aligned the Related methods, Conditional routing, and worked-example currency wording with the CORE and FAST Methods.
- Contribution rules now require `SKILL.md` to match the README.

### Fixed
- The worked example no longer claims that the SQLite restore held all 1,000 records after 37 writes failed.

## [1.1.1] - 2026-08-30

### Changed
- Updated the worked example to use USD and clarified that CASE accepts any clearly stated currency.

## [1.1.0] - 2026-08-29

### Added
- Added a standalone Agent Skill for applying the CASE Method in Agent Skills-compatible clients.

## [1.0.0] - 2026-08-29

### Changed
- Limited CASE to outbound requests for help, approval, or a decision when a concrete blocker exists.
- Defined the required request record, C/A/S/E field order, and evidence standard.
- Defined severity by current impact and put immediate safety or containment action before the request.
- Replaced the previous examples with a self-contained S2 approval example.
- Simplified contribution requirements to focus on clear and reproducible changes.

### Removed
- Removed response targets and role-based responsibility rules.

## [0.2.0] - 2026-01-04

### Added
- Added "Operating Logic", "Data Structure", and "Responsibility Model" sections to README.
- Added comprehensive structural standards (Power of Three, 8-Point Hierarchy) to `CONTRIBUTING.md`.

### Changed
- Refactored `CONTRIBUTING.md` to align with CASE method terminology and framework standards.
- Standardized README structure, replacing blockquotes with tables for examples.
- Updated "Integrity Check", "Severity Levels", and "Glossary" in README.
- Update copyright year to 2026.

### Fixed
- Updated author link in documentation.
- Improved readability formatting for examples.

## [0.1.0] - 2025-12-28

### Added
- Initial release of **The CASE Method** documentation.
- Core framework definition: **Context**, **Action**, **Symptom**, **Evidence**.
- "Why CASE?" rationale, comparing structured requests vs. "lazy questions".
- Responsibility Model explanation to clarify ownership of technical requests.
- Implementation examples for both Software (debugging) and Hardware (instrumentation).
- "Abbreviations" reference table in README.
- Contribution guidelines in `CONTRIBUTING.md`.

[Unreleased]: https://github.com/oktoeight-com/oktoeight-case-method/compare/v1.3.1...HEAD
[1.3.1]: https://github.com/oktoeight-com/oktoeight-case-method/compare/v1.3.0...v1.3.1
[1.3.0]: https://github.com/oktoeight-com/oktoeight-case-method/compare/v1.2.0...v1.3.0
[1.2.0]: https://github.com/oktoeight-com/oktoeight-case-method/compare/v1.1.1...v1.2.0
[1.1.1]: https://github.com/oktoeight-com/oktoeight-case-method/compare/v1.1.0...v1.1.1
[1.1.0]: https://github.com/oktoeight-com/oktoeight-case-method/compare/v1.0.0...v1.1.0
[1.0.0]: https://github.com/oktoeight-com/oktoeight-case-method/compare/v0.2.0...v1.0.0
[0.2.0]: https://github.com/oktoeight-com/oktoeight-case-method/compare/v0.1.0...v0.2.0
[0.1.0]: https://github.com/oktoeight-com/oktoeight-case-method/releases/tag/v0.1.0
