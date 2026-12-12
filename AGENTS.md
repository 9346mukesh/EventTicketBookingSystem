# Project Instructions & Engineering Standards

## 1. Source of Truth & Zero-Hallucination Policy (CRITICAL)
Before planning or writing any code, read all specification files in the `docs/` directory (`@docs/`).
- **Never Guess or Hallucinate:** If any requirement, edge case, schema, API contract, or UI behavior is missing, ambiguous, or unclear, **STOP immediately and ask me to clarify** before writing any tests or code. Do not invent features or assume defaults.
- **Document Conflict Resolution:** If you find contradictions or conflicts between files inside `docs/` (e.g., mismatched field names, conflicting API routes, or differing business rules):
  1. **STOP** and list the exact conflicting files, sections, and details.
  2. **Ask me** which version is the intended source of truth.
  3. **Once I confirm**, update the outdated/conflicting markdown file(s) in `docs/` to remove the conflict so all documentation stays aligned, then proceed.

## 2. Tech Stack & Documentation Standards
- **Backend:** Python with **FastAPI** (follow the latest FastAPI best practices, Pydantic v2 schemas, dependency injection, and clean separation of concerns: routers, services, repositories, and models).
- **Frontend:** **React (JavaScript)** (follow modern React functional components, hooks, and clean component architecture).
- Always adhere to the latest official documentation patterns for both React (JS) and FastAPI.

## 3. Test-Driven Development (TDD) — Mandatory Workflow
Strictly follow the **Red-Green-Refactor** cycle for every feature, especially backend logic:
1. **RED:** Write failing unit/integration tests first (e.g., using `pytest` for FastAPI) before writing implementation code. Run the tests to confirm they fail.
2. **GREEN:** Write the minimum clean code required to make the tests pass. Run the tests to confirm they pass.
3. **REFACTOR:** Clean up the code while keeping all tests green.
- Aim for high test coverage with meaningful edge-case tests, not trivial assertions.

## 4. Code Quality & Design Principles
- Follow **SOLID principles** and clean architecture.
- Write readable, maintainable code with clear naming conventions.
- Add meaningful comments and docstrings explaining *why* complex logic exists.

## 5. Git & Version Control Workflow
- Commit frequently after each logical step in the TDD cycle (e.g., separate commits for documentation fixes, failing tests, passing implementation, and refactoring).
- Write clear, descriptive commit messages that narrate the development journey using conventional prefixes (`docs:`, `test:`, `feat:`, `refactor:`, `fix:`).

## 6. AI Usage & Co-Authorship Policy (CRITICAL)
Whenever you execute a `git commit` command, you **MUST** include the AI co-author trailer at the very end of the commit message, separated by **two empty lines**:

```text
<type>: <short descriptive summary>

<brief explanation of what was done and how AI assisted>


Co-authored-by: OpenCode <opencode@users.noreply.github.com>
```

**Example command format:**
```bash
git commit -m \$'docs: Resolve schema conflict in docs\n\nUpdated docs/api-contract.md to match user clarification using OpenCode.\n\n\nCo-authored-by: OpenCode <opencode@users.noreply.github.com>'
```
*(Never skip the two blank lines before `Co-authored-by:`.)*
