# Requirements

## Functional Requirements

### Overtime Records

- Create an overtime record with date, start time, end time, reason, and notes.
- Calculate total overtime duration.
- Allow records to move through basic statuses.
- Preserve enough information for later review.

### Review Workflow

- Support a simple approval flow.
- Show pending records that require action.
- Record who reviewed an item and when.
- Keep rejection reasons visible to the submitter.

### Reporting

- Show summaries by person, date range, and status.
- Export records in a format suitable for review or further processing.

## Non-Functional Requirements

- Keep the first version simple enough to build and test quickly.
- Use clear field names and predictable status labels.
- Avoid coupling the first version to a specific payroll system.
- Keep data structures ready for later expansion.

## Open Questions

- Is this project mainly a web app, spreadsheet workflow, internal dashboard, or document system?
- Who submits overtime records?
- Who approves them?
- What fields are legally or administratively required?
- What export format is needed first?
