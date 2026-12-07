# Tasks

## 1. Dashboard edit control

- [x] 1.1 Add a pencil icon button before the delete button for saved rows with an empty meaning, and
  verify the code shows the icon only when `entry.meaning` is falsy
- [x] 1.2 Add `.icon-button-edit` accent styles in `popup.css` and verify the delete button keeps its
  danger hover
- [x] 1.3 Add an `edit` click branch in the word-list handler that opens the preview view for the
  stored word with the meaning form, and verify `node --check popup.js` passes

## 2. Manual verification

- [ ] 2.1 Load unpacked, save a word that is missing from the dictionary, and confirm the dashboard row
  shows both the pencil and delete icons
- [ ] 2.2 Click the pencil, enter a Bangla meaning, and save; confirm the preview shows the meaning and
  the dashboard row now shows the meaning with only the delete icon
- [ ] 2.3 Save a word that has a dictionary meaning and confirm its row shows only the delete icon
- [ ] 2.4 Click the pencil, then "List of words" without saving, and confirm the dashboard is unchanged

## Workflow follow-up

- Archive the change after the manual checks pass.
