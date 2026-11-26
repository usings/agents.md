# Portable agent guides

Reusable engineering guides that help coding agents work consistently across projects.

Paste this prompt into a coding agent running in the target project.

```text
Set up the guides from https://github.com/usings/agents.md in this project.

1. Read the project's existing agent instructions and inspect uncommitted
   changes.
2. Fetch the upstream repository into a temporary directory outside the
   project. Install only AGENTS.md and .agents/ into the project root,
   preserving their relative paths. Copy missing files and merge existing
   ones. Preserve project-specific rules, custom checks, and unrelated
   changes. Use .agents/project.md and .agents/rules/ where appropriate.
   Ask me before resolving conflicting rules.
3. Verify that local links in AGENTS.md and the Markdown files under
   .agents/ resolve to the intended files and headings. Remove the
   temporary directory. Review your changes and summarize what you
   installed or merged, along with any checks you could not complete.
```

After installation, paste this prompt to see how the agent routes a task and finds project checks.

```text
I want to edit this project's README. Starting from AGENTS.md, find the
relevant guide and explain how to verify the edit. Include any
project-specific checks and point me to the files that define them. Do not
edit any files yet.
```
