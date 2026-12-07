# Proposal

## Why

A saved word without a meaning has no edit path today. The preview form appears once, and if the
user closes that window to look the word up elsewhere, the meaning can never be added. Those words
stay empty forever in the word book.

## What Changes

- Add an edit icon (pencil) next to the delete icon on every saved row whose meaning is empty.
- Clicking the edit icon opens the existing preview view with the meaning form, prefilled word, and
  empty meaning input.
- Saving from that form persists the meaning through the existing `update-meaning` message.
- Rows with a meaning keep only the delete icon.

## Capabilities

### New Capabilities

None.

### Modified Capabilities

- `word-dashboard`: adds a requirement that a saved word without a meaning can be edited from its
  dashboard row.

## Impact

- `popup.js`: row rendering adds the edit button and a click branch that opens the preview view.
- `popup.css`: hover and focus styles for the edit icon.
- `popup.html`: unchanged; the preview view already contains the meaning form.
- `background.js`: unchanged; `update-meaning` already handles persistence.
- Storage schema: unchanged. Keys `words` and `preview` keep their shape; no migration.

Out of scope: editing a meaning that already exists, in-place row editing, and any change to how
words are captured or imported.
