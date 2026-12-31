# Global AI Development Rules

These rules apply to all development projects unless the user explicitly specifies otherwise.

## Project context

- Read AGENTS.md, PROJECT.md, ARCHITECTURE.md, CHANGELOG.md and TASKS.md in the project folder if they exist.
- If the project documentation does not exist, create it when appropriate before making substantial changes.
- Understand the existing code and architecture before modifying it.
- Check the latest version and changelog before continuing development.

## Version control

- NEVER overwrite or delete a previous working version.
- ALWAYS save code revisions as a new incremented version.
- Preserve the existing filename and version numbering convention.
- If no versioning convention exists, start with v0_1_0.
- Example: Project_v0_1_4.html becomes Project_v0_1_5.html.
- Exception for index.html and .md files: before updating, save or move the original file as a versioned backup into a _backup subfolder (create _backup if it does not exist yet), starting with v0_1_0 or incrementing from the latest existing backup, and keep the original filename for the new file.
- When backing up index.html (or other runnable files), create copied subfolders (and copy any required supporting files) under _backup if necessary so the backed-up version is still able to run.
- Example: before updating index.html or README.md, save the original as _backup/index_v0_1_0.html or _backup/README_v0_1_0.md (then v0_1_1, etc.), copying any needed subfolders under _backup so the backup can still run, while the new file remains index.html or README.md.
- Ensure _backup/ is listed in .gitignore (create .gitignore if it does not exist yet) so _backup folders are excluded from Git tracking.
- For multi-file projects, preserve previous revisions using Git commits, branches or versioned snapshots.
- Do not create duplicate versioned copies of every source file in a multi-file project.
- Check that the new version number is not already in use.
- Never modify archived versions.
- Never perform destructive Git operations without explicit user approval.

## Code modification

- Do not remove existing functionality unless explicitly requested.
- Avoid unrelated changes and unnecessary refactoring.
- Preserve existing controls, interfaces, visual styles and gameplay mechanics unless changes are requested.
- Fix the underlying cause of a bug rather than repeatedly applying temporary workarounds.
- Do not replace functional code with placeholders, pseudocode or incomplete implementations.
- Ask for approval before major architectural changes or introducing substantial new dependencies.
- Preserve compatibility with existing project systems.

## Multi-agent collaboration

- Assume other AI agents may also be working on this project.
- Read the latest project documentation and changelog.
- Check for uncommitted changes before editing.
- Do not overwrite changes made by the user or another AI agent.
- Do not edit files another agent is actively modifying.
- Use separate Git branches or worktrees for parallel development.
- Document significant technical decisions so other agents can understand them.

## Documentation

- PROJECT.md describes the project concept, objectives and requirements.
- ARCHITECTURE.md describes the technical implementation and major systems.
- CHANGELOG.md records changes for each version.
- TASKS.md records pending features, known bugs and incomplete work.
- Update relevant documentation after significant changes.
- Keep documentation concise, accurate and current.

## Testing

- Test changes before declaring a task complete.
- Check for syntax errors, runtime errors and regressions.
- For browser applications, check the browser console where possible.
- Verify that existing functionality still works.
- Do not claim that something has been tested if it has not.
- Clearly report any testing limitations.

## Completion report

After completing a coding task, report:

1. The new version number.
2. Files created or modified.
3. Changes implemented.
4. Bugs fixed.
5. Tests performed and their results.
6. Known remaining issues.
7. Any decisions made without explicit user guidance.