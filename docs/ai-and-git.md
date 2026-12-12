# AI Usage, Git & Submission

These are assessment requirements, not preferences. Missing any of them can
invalidate an otherwise good submission.

---

## 1. AI co-authorship [REQUIRED]

For **every commit where an AI tool was used** (boilerplate, tests, debugging,
docs, etc.), add the AI as a co-author. Two **empty lines** then the trailer:

```
feat: implement user registration endpoint

Used an AI assistant to draft the initial controller and service; validation
logic was written and reviewed manually.


Co-authored-by: OpenCode <opencode@users.noreply.github.com>
```

Use the truthful tool name and address for the tool actually used. If several AI
tools contributed to one commit, list each on its own trailer line.

---

## 2. "My AI Usage" README section [REQUIRED]

`README.md` must contain a section titled exactly **My AI Usage** describing:

- **Which** AI tools were used.
- **How** each was used (concrete examples: "used X to brainstorm endpoint
  structure", "asked Y to generate unit tests for the service layer").
- **Review:** how generated suggestions were checked, corrected, and tested.
- **Reflection:** how AI affected the workflow.
- Be ready to discuss this in the interview.

---

## 3. Prompt history [REQUIRED]

- A `prompts/` folder at the repository root.
- Include **every** AI session used on this assessment.
- Store exports exactly as the tool produced them (`.md`, `.json`, `.jsonl`,
  `.txt`) — **do not summarize, edit, or convert.**
- Redaction is allowed only for credentials, personal information, and local
  file paths.
- If a tool cannot export, paste a complete copy into a file and name the tool.

Suggested layout:

```
prompts/
  <tool>-<yyyy-mm-dd>-<topic>.md
  ...
  INDEX.md        # tool, date, topic, redactions applied
```

An `INDEX.md` is an index only; it must not replace or condense the sessions.

---

## 4. README deliverables [REQUIRED]

- Clear project explanation.
- Local setup for **backend and frontend**.
- Screenshots of the working app.
- **My AI Usage** section.
- Test report with suite results.
- (Optional, brownie points) deployed live link.

---

## 5. Git & repository rules [REQUIRED]

- **Fresh repository**; first commit dated after receiving the assessment.
- Commit frequently with clear, descriptive messages.
- Red-Green-Refactor visible in history.
- Never commit secrets or `.env` files.

Recommended: protect `main`, do work on short-lived branches, squash only when
it does not hide the TDD story.

---

## 6. Submission [REQUIRED]

Either:

- **Public GitHub repository link**, or
- **Git bundle:**

```bash
git bundle create <your-full-name>.bundle --all
git bundle verify <your-full-name>.bundle   # must report "okay"
```

Upload the bundle to the provided link. Anything uncommitted is not included.

---

## 7. Pre-submission checklist

- [ ] Fresh repo, first commit after assignment receipt.
- [ ] Backend + frontend run per README.
- [ ] All tests pass; report included.
- [ ] Screenshots present.
- [ ] "My AI Usage" written.
- [ ] `prompts/` complete and unedited.
- [ ] Co-author trailers on AI-assisted commits.
- [ ] No secrets in Git history.
- [ ] Repo public **or** verified bundle.
- [ ] (Optional) live deployment linked.

---

## 8. Cross-references

- Roadmap: [roadmap.md](roadmap.md) Part 9
- Requirements: [requirements.md](requirements.md) §6–7
