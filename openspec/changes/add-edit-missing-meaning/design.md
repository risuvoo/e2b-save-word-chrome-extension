# Design

## Context

The popup is one page with two views. The preview view already renders a word and its meaning and
shows the meaning form when the meaning is empty. Persistence already goes through the
`update-meaning` runtime message, which runs under the service worker write lock. The dashboard
renders each saved row with a delete button.

See proposal.md for motivation.

## Goals / Non-Goals

**Goals:**

- Reuse the preview view and the existing `update-meaning` path instead of adding a second form.
- Keep every storage write in the service worker.

**Non-Goals:**

- In-place editing inside the dashboard row.
- Editing a meaning that is not empty.
- Any change to the `words` or `preview` storage shape.

## Decisions

- **Reuse the preview view.** Activating the edit control sets the popup's local `preview` state from
  the stored entry and calls the existing preview renderer. Alternative: a separate modal or inline
  editor. Rejected because the preview view already handles the empty-meaning form, focus, and
  status text.
- **Do not write `preview` to storage for edits.** The context-menu flow stages `preview` in storage
  to survive the popup opening; an in-popup edit needs no staging, so the dashboard stays the source
  of truth and no TTL applies. Alternative: persist a preview record. Rejected because a stale edit
  preview could reopen later.
- **Show the edit control only when the meaning is empty.** This matches the requirement and keeps
  the row uncluttered. Alternative: always show edit. Rejected as out of scope.
- **Style the edit control with the existing icon-button base plus an accent modifier**, matching the
  add button's hover treatment so the delete button keeps its danger hover.

## Risks / Trade-offs

- [The preview heading still reads "Saved to your list" during an edit] → Accurate for this flow;
  the word is already saved.
- [A storage change while the form is focused could rerender the view] → Existing behavior already
  skips rerendering when the meaning input has focus, so typed text is not lost.
- [Word saved from the dictionary with an empty meaning] → It appears in the dashboard with the edit
  control, which is the intended recovery path.
