# Project memory

## Product intent & audience

- User has an existing project built in **Lovable**; wants to import it into Bolt (via GitHub) to continue editing here.
- App idea/functionality not yet described; should come from the imported repo once available.
- User communicates in Portuguese (likely Brazilian Portuguese); project may target Portuguese-speaking users.

## Brand personality & voice

- Assistant responds in Portuguese; helpful, step-by-step guidance tone.

## Visual design & UX direction

- No explicit preferences given yet; existing Lovable project's design should be preserved on import rather than restyled.

## Decisions, constraints & rationale

- Current Bolt project is an empty shell: the Lovable→Bolt import failed (project was created as new instead of importing the repo).
- Decision: abandon this empty project; user should import the GitHub repo as a **new** Bolt project (GitHub icon on Bolt home page → select repo / Import from URL). Source: support.bolt.new/integrations/lovable-import.
- Import requirements: repo not empty, user has write access, imports on `main` branch; re-authorizing GitHub App may fix sync issues.
- Possible blocker: Lovable→GitHub sync may not have been completed or authorized; user may need to redo the Lovable→GitHub connection first.

## Open questions & assumptions

- Did the Lovable→GitHub sync succeed (is the code actually on GitHub)?
- Did the new Bolt import work after following the two-step flow?
- Confirm whether to delete this empty project after successful import.
- What the app does, target audience, and any visual tweaks desired post-import — still unknown.