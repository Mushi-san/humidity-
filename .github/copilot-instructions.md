# Copilot Instructions

## Repository state

This repository currently contains only `README.md` (`# humidity-`). There is no application source, build manifest, test suite, lint configuration, or established package structure in the tracked tree.

## Build, test, and lint

No build, test, or lint commands are defined. Do not invent or assume package-manager or framework commands.

Before choosing tooling for a new implementation, inspect the repository root and check for newly added dependency manifests and configuration files. If they exist, follow the commands declared by that tooling; otherwise run no build/test/lint step until a relevant manifest is present.

There is currently no single-test command or full-test command.

## Architecture

No application architecture exists yet. `README.md` is the only tracked file and contains only the repository title.

Treat new code as an implementation starting point rather than an extension of an undocumented subsystem. Update this file when source files or a build/test setup make the architecture and workflows concrete.

## Repository conventions

- Keep the Markdown title in `README.md` as-is unless the project or repository purpose has been intentionally changed.
- Preserve a flat, minimal repository layout unless a specific framework or implementation plan requires generated directories.
- Do not add framework, dependency, CI, or editor assumptions that are not supported by repository files or a new requirement.
- Keep `.github/copilot-instructions.md` accurate as the repository grows; remove statements such as "no source" and "no build manifest" when they become false.
