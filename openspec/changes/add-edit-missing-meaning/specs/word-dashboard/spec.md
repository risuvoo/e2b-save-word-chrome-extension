# Spec Delta

## ADDED Requirements

### Requirement: A saved word without a meaning can be edited from its row

A saved word whose meaning is empty SHALL show an edit control next to its delete control. Activating
it SHALL open the preview view for that word with the meaning form ready, and saving a non-empty
meaning SHALL persist it and update the list.

#### Scenario: Edit control appears only for empty meanings

- **WHEN** the dashboard lists a saved word with no meaning and a saved word with a meaning
- **THEN** only the word without a meaning shows an edit control next to its delete control

#### Scenario: Add a missing meaning later

- **WHEN** the user activates the edit control for a saved word without a meaning
- **THEN** the preview view shows that word with an empty meaning form

#### Scenario: Saved meaning replaces the empty state

- **WHEN** the user enters a meaning in that form and saves
- **THEN** the meaning is stored for that word, the form is replaced by the meaning, and the
  dashboard row shows the meaning and only its delete control
