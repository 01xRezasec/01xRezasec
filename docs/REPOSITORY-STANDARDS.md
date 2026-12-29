# ScaryNet Repository Standards

**Status:** Initial standard  
**Applies to:** Public ScaryNet repositories and maintained open-source projects  
**Maintainer:** ScaryNet  
**Related document:** [Ecosystem Architecture](./ECOSYSTEM-ARCHITECTURE.md)

This document defines the minimum quality bar for repositories published under the ScaryNet name. Requirements should be applied proportionately to the repository type and maturity. A small research artifact does not need the same infrastructure as a maintained security product, but every repository must be honest, understandable, safe to inspect, and reproducible to the extent it claims.

The key words **MUST**, **MUST NOT**, **SHOULD**, **SHOULD NOT**, and **MAY** are used as normative requirements.

## 1. Core principles

Every repository MUST:

- Solve or explain a clearly stated problem.
- Define intended users, supported use cases, scope, and non-goals.
- Describe what is implemented today; planned work MUST NOT be presented as an existing capability.
- State important assumptions, limitations, and safety boundaries.
- Provide enough documentation for a new visitor to understand the project and take the first useful step.
- Avoid committing secrets, credentials, private data, or unlicensed third-party material.
- Use a license appropriate to the content and clearly state when no license has been selected.
- Keep claims proportional to evidence and validation.

Prefer a small, reliable, well-documented repository over a broad collection of incomplete features.

## 2. Repository types and required depth

Classify each repository by its primary role. A repository may have secondary roles, but its primary purpose MUST be obvious.

| Type | Minimum deliverables |
|---|---|
| Software tool or library | Purpose, installation, usage, supported environment, tests, limitations, license, security reporting guidance |
| Research | Research question, scope, methodology, sources, evidence, interpretation, limitations, reproducibility notes |
| Lab or training | Learning objectives, prerequisites, isolated setup, exercise steps, expected observations, cleanup/reset, safety boundaries |
| Detection content or rules | Data/source assumptions, rule logic, test fixtures, false-positive considerations, tuning guidance, version/compatibility |
| Dataset or benchmark | Provenance, license, schema, collection/generation method, privacy review, integrity/checksum, known biases and limitations |
| Documentation or knowledge base | Audience, navigation, references, review date where freshness matters, correction path |

A repository MUST NOT claim production readiness, comprehensive coverage, exploitability, or detection certainty without evidence supporting that exact claim.

## 3. Recommended repository layout

Use a structure that fits the language and project size. Do not create empty directories merely to imitate a template.

### General software project

```text
project/
├── README.md
├── LICENSE
├── CHANGELOG.md
├── CONTRIBUTING.md
├── SECURITY.md
├── .gitignore
├── docs/
├── examples/
├── src/                 # or the language's conventional source directory
├── tests/
└── .github/
    └── workflows/
```

### Research project

```text
research-project/
├── README.md
├── LICENSE
├── research/
│   ├── methodology.md
│   ├── findings.md
│   └── references.md
├── artifacts/           # sanitized, non-sensitive evidence only
├── scripts/             # reproducibility helpers, if needed
└── data/                # synthetic or appropriately licensed data only
```

### Lab project

```text
lab-project/
├── README.md
├── LICENSE
├── lab/
├── fixtures/
├── tests/
├── docs/
└── scripts/
```

Adapt these layouts instead of forcing unrelated project types into one directory convention.

## 4. README standard

The README is the primary entry point. It MUST answer, near the beginning:

1. What is this?
2. Who is it for?
3. What problem does it address?
4. What does it do—and what does it not do?
5. What is its current status?
6. How can a reader install, run, reproduce, or inspect it?

A software README SHOULD use this order where relevant:

1. Project name and concise description.
2. Status and supported platforms/versions.
3. Key capabilities and explicit non-goals.
4. Safety notes and scope boundaries for security tools.
5. Requirements and installation.
6. Quick start with a complete, copyable example.
7. Usage, options, configuration, and representative output.
8. Testing and development setup.
9. Architecture or design notes.
10. Limitations, troubleshooting, and known issues.
11. Contribution, security reporting, license, and references.

A Research README SHOULD instead foreground the question, abstract/summary, scope, methodology, key observations, limitations, reproducibility, references, and related artifacts.

A Lab README MUST make prerequisites, environment isolation, setup, exercise flow, expected results, cleanup, and reset instructions easy to find.

Badges MAY be used only when their targets are real and maintained. Do not add decorative, misleading, or stale badges. Screenshots and diagrams SHOULD explain a meaningful workflow and MUST NOT expose secrets or private information.

## 5. Installation and first-use experience

For software projects:

- Installation instructions MUST match the current default branch or the documented release being described.
- State supported operating systems, runtimes, and version ranges where known.
- Pin or constrain dependencies when reproducibility or compatibility requires it.
- Explain virtual environments, permissions, network access, and external dependencies.
- Provide a minimal first-run command and describe expected output.
- Explain how to uninstall or remove generated state when relevant.
- Never require elevated privileges unless the feature genuinely needs them; explain why and offer a least-privilege path where possible.

Commands in documentation MUST be checked for correctness. Use placeholders clearly and distinguish them from literal commands.

## 6. Engineering and code quality

Maintained software SHOULD provide:

- Clear module boundaries and single-purpose components.
- Consistent naming, formatting, and language conventions.
- Type annotations or equivalent contracts where they improve reliability.
- Input validation at trust boundaries.
- Explicit timeout, retry, and resource limits for network or file operations.
- Predictable exit codes and actionable error messages for CLI tools.
- Structured, privacy-aware logging.
- Configuration defaults that fail safely.
- Separation between core logic, interfaces, and reporting where practical.

Avoid unnecessary abstractions, speculative frameworks, hidden side effects, and duplicated implementations. Dependencies MUST have a clear purpose; prefer maintained upstream packages and review their licenses and security posture.

## 7. Testing and validation

Tests MUST verify the behavior the project claims to support. The test strategy SHOULD cover:

- Normal successful behavior.
- Invalid and malformed input.
- Boundary and edge cases.
- Expected failure paths and unavailable dependencies.
- Regression cases for previously fixed defects.
- Security-sensitive behavior and data handling.

Tests SHOULD be deterministic and runnable without access to third-party systems. Use mocks, fixtures, local services, and synthetic data where possible. Any test requiring external infrastructure MUST be clearly separated and documented.

For security assessment tools, validation SHOULD include both positive and negative cases: a deliberately weak local fixture and a correctly configured fixture, where applicable. Document what the test proves and what it does not prove.

The README MUST provide the test command. CI SHOULD run the same core checks. A passing test suite MUST NOT be described as proof of absence of vulnerabilities or complete detection coverage.

## 8. CI and automation

Maintained software SHOULD use GitHub Actions or an equivalent CI service for repeatable checks. A proportionate pipeline SHOULD include:

- Supported runtime/version matrix.
- Dependency installation using the project's documented method.
- Formatting or lint checks where configured.
- Unit and integration tests.
- Build or packaging validation where relevant.
- Documentation or link checks where useful.

CI MUST NOT print secrets or upload sensitive artifacts. Pin third-party actions to immutable commit SHAs where practical, and grant workflows only the permissions they need. Do not add workflows that perform unrequested scans or contact arbitrary external targets.

Research and lab repositories MAY use lighter workflows, but reproducibility checks should be automated when they are stable and valuable.

## 9. Security and privacy requirements

Every security-related repository MUST document its intended authorization boundary. Tools that interact with networks, files, processes, or privileged interfaces MUST explain those behaviors.

Repositories MUST:

- Never include real credentials, API tokens, private keys, session cookies, or confidential customer data.
- Use synthetic or sanitized examples and fixtures.
- Validate untrusted input and bound resource consumption.
- Avoid unexpected network calls, telemetry, or data uploads.
- Disclose destructive or state-changing behavior before execution.
- Provide safe defaults and explicit scope controls.
- Avoid exposing sensitive values in logs, reports, screenshots, and test output.
- Document known security limitations and relevant residual risks.

External testing MUST require ownership or explicit authorization and a clearly defined scope. Public labs SHOULD default to localhost, isolated networks, containers, or intentionally vulnerable local fixtures. Any broader target mode MUST be explicit, bounded, and documented.

Each maintained software repository SHOULD include a `SECURITY.md` describing supported versions and a private vulnerability reporting route when one is available. Do not promise response times or support commitments that cannot be met.

## 10. User experience and output quality

Evaluate each tool from both a first-time user's and an experienced user's perspective.

At minimum, assess:

- Installation and time to first successful use.
- Clarity of help text, options, defaults, and examples.
- Progress and status feedback for longer operations.
- Error messages and recovery guidance.
- Output readability, machine-readable formats, and stable schemas where applicable.
- Performance and resource behavior.
- Accessibility of documentation and interfaces.
- Privacy and safe handling of user-provided data.

Reports from security tools SHOULD separate observations, findings, evidence, severity rationale, confidence, limitations, and remediation. Do not silently convert missing data or failed checks into a clean result. Represent skipped, unknown, and not-assessed states explicitly.

## 11. Documentation, evidence, and citations

Documentation MUST remain consistent with actual code and released behavior.

- Explain important design decisions and non-obvious constraints.
- Cite authoritative references for protocol, standard, vulnerability, and platform claims.
- Include dates or version context for information that may change.
- Distinguish direct observations from interpretation and hypotheses.
- Preserve reproducibility details without publishing sensitive information.
- Record known limitations, false-positive/false-negative risks, and unsupported cases.

Research reports SHOULD include environment details, tool versions, test inputs, methodology, sanitized evidence, and enough detail for independent review. Do not fabricate results, screenshots, benchmarks, or citations.

## 12. Releases and versioning

Use meaningful, validated releases—not activity-only tags.

For software with a public versioned interface, follow Semantic Versioning where appropriate:

- **MAJOR:** incompatible public interface or behavior changes.
- **MINOR:** backward-compatible functionality additions.
- **PATCH:** backward-compatible fixes.

Before a release:

- Run the documented test and build checks.
- Review user-visible changes and security implications.
- Update the changelog and version metadata.
- Confirm installation instructions and examples.
- State compatibility, known issues, and limitations.
- Ensure release assets are built from the intended tag.

Do not label experimental software stable merely because it has a version number. Research and lab repositories MAY use dated snapshots or milestone tags when SemVer does not fit.

## 13. Contribution and issue handling

A maintained repository SHOULD provide `CONTRIBUTING.md` with:

- Development environment setup.
- Formatting, test, and validation commands.
- Branch and pull request expectations.
- Documentation requirements.
- Scope and safety requirements for security contributions.

Issues SHOULD include enough context to reproduce a defect without requesting secrets or private data. Pull requests SHOULD be focused, explain rationale and impact, include tests for behavioral changes, and update relevant documentation.

Review changes for correctness, maintainability, security, usability, licensing, and scope. Be respectful and specific in review feedback. Do not merge changes that have not passed required checks or that introduce unreviewed security-sensitive behavior.

## 14. Licensing and third-party material

Every public code repository SHOULD include an explicit open-source license. Documentation, datasets, images, wordlists, and other assets may need separate licensing and attribution.

Before adding third-party material:

- Confirm redistribution and modification rights.
- Preserve required notices and attribution.
- Record provenance and version where relevant.
- Avoid committing copied code or data with unclear licensing.
- Do not assume that publicly accessible means freely reusable.

If a repository has no license, state that clearly; do not imply that users have permission to reuse its contents.

## 15. Project status and maintenance

Use the status vocabulary defined in the Ecosystem Architecture:

- PLANNED
- IN DEVELOPMENT
- EXPERIMENTAL
- UNDER REVIEW
- RELEASED
- MAINTENANCE
- ARCHIVED

Status MUST reflect the default branch, tests, documentation, and releases—not aspirations. A repository SHOULD identify its maintainer and indicate whether it is actively maintained. If maintenance stops, update the status and explain the consequences for users.

## 16. Pre-publication checklist

Before making a repository public or announcing a meaningful update, review the applicable items:

- [ ] Purpose, audience, scope, and non-goals are explicit.
- [ ] Project status reflects the implementation.
- [ ] README accurately describes installation and usage.
- [ ] Examples and commands have been checked.
- [ ] Tests cover important behavior and failure cases.
- [ ] CI is configured where proportionate and passes.
- [ ] No secrets, private data, or unlicensed material are included.
- [ ] Security boundaries, permissions, and network behavior are documented.
- [ ] Limitations and unsupported cases are visible.
- [ ] License and contribution guidance are clear.
- [ ] Release notes and version information are accurate, if applicable.
- [ ] Documentation and user experience have been reviewed.

Not every checkbox applies to every repository type. Marking a requirement not applicable SHOULD have a short rationale in the review notes for substantial projects.

## 17. Adoption and exceptions

This standard is the baseline, not a reason to add unnecessary process. Apply requirements proportionately and document justified exceptions. A repository may adopt stricter rules based on its risk, audience, or operational impact.

The standard itself should evolve when real project experience reveals gaps. Changes MUST preserve the ecosystem principles: evidence, safety, clarity, reproducibility, usefulness, and honest claims.
