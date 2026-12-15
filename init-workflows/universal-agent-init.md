# Universal Agent Init

Initialize the current repository with the minimum useful persistent agent context. Optimize for correctness, discoverability, and low recurring token cost—not documentation completeness.

## 1. Inspect

Inspect the repository root, relevant source, manifests, scripts, tests, CI, existing rules, Skills, and documentation. Use targeted reads and verified facts; inspect history only when necessary.

This is first-time initialization, not an instruction audit. If a root `AGENTS.md` or `CLAUDE.md` already exists, leave it unchanged and report that initialization is unnecessary. Respect existing scoped instructions.

## 2. Choose the right layer

Classify candidate guidance before writing:

- **Inferable from code, types, configuration, or existing documentation:** omit; add a short pointer only if discovery is genuinely difficult.
- **Mechanically enforceable:** prefer existing types, schemas, linters, tests, scripts, or CI over prose. Flag important missing enforcement separately; do not expand initialization into a code or infrastructure refactor.
- **Specialized, recurring workflow:** reuse an applicable Skill or on-demand documentation. Create a Skill only for a demonstrated need with a supported discovery mechanism, not by default. Avoid duplicating its contents in the root guide.
- **Irreducible, durable, project-specific judgment or constraint:** retain only if it materially improves future decisions or prevents a meaningful failure.

## 3. Create `AGENTS.md`

Use one root `AGENTS.md` as the shared source of truth across coding agents. Do not create `CLAUDE.md`, aliases, imports, or tool-specific mirrors by default; add a compatibility entry only if explicitly requested and demonstrably necessary.

Keep only what earns its recurring context cost:

- Non-obvious boundaries, invariants, pitfalls, and authoritative entry points.
- Essential verified build, run, or validation commands when they are not readily discoverable.
- Concise activation conditions and paths for important on-demand resources when normal discovery is insufficient.

Aim for 150–350 tokens or fewer; exceed this soft target only when omitting essential guidance would materially harm correctness or safety. Use direct, actionable language. No fixed section template, generic engineering advice, README duplication, directory inventories, temporary progress, speculative rules, or secrets. If no useful persistent guidance exists, report that rather than inventing boilerplate.

For every retained instruction, ask: what concrete failure would become more likely if this were removed, and could an existing executable check or on-demand resource prevent it instead? Remove unjustified text. Preserve important non-enforceable domain knowledge; brevity is not permission to discard it.

## 4. Verify and finish

Verify every documented command, path, and constraint against repository evidence. Review the final guide for duplication and unnecessary context. Inspect the working tree and diff; run `git diff --check` where applicable. Preserve user changes. Do not modify product code, tests, CI, or existing instructions, or run costly ablation experiments as part of routine initialization. No subagents.

Write the necessary file directly. Commit only when authorized; never push or deploy without authorization.

Report files created, approximate context size, essential knowledge retained, any missing executable enforcement worth addressing, and verification limitations. Do not claim empirically measured benefits without an actual controlled evaluation.
