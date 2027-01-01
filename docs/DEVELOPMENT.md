# RosterWrapped development brief

## Purpose

RosterWrapped turns pharmacy staff roster workbooks into a year-in-review for an individual staff member. The experience should feel like a personal annual recap, not a spreadsheet viewer.

The initial source is a set of monthly XLSX workbooks supplied during development. The illustrated roster is a matrix: dates are rows, shift or department assignments are columns, and a cell can contain one or more staff names. The application does not need a public file-upload flow.

## User experience

1. A visitor enters a surname.
2. The application finds matching staff records and resolves ambiguous surname matches.
3. The visitor chooses a year if more than one is available, or sees the latest available year.
4. A chapter-based recap presents supported personal shift statistics and observations.
5. The visitor can optionally create a shareable recap.

Potential chapters include total assignments, shift/role mix, night and weekend activity, busiest month, and consecutive-workday patterns. Only show a chapter when the source has enough validated data to support it. Do not infer clinical performance, quality, or other judgments from schedule assignments.

A possible social insight is **“You were on duty with [colleague] the most.”** Count distinct dates on which both people are scheduled, and show the count as context. Confirm from the workbook structure whether “with” should mean the same date or the same shift before implementing; avoid implying simultaneous duty when the data only establishes a shared date.

## Proposed architecture

```text
Development-provided XLSX workbooks
  -> private ingestion job
  -> workbook/template adapters
  -> canonical assignments + validation report
  -> annual per-person aggregates
  -> read-only recap API
  -> web app: surname lookup -> recap chapters -> optional share export
```

### Ingestion

- Parse XLSX on the server or in a trusted development job, not in the public browser bundle.
- Use a template-specific adapter for each known workbook layout. Do not assume the first row is a header: the example has a title area and multi-row headings.
- Convert each date/shift cell into one assignment per person. Preserve the source workbook, sheet, row, and column as traceability metadata during ingestion.
- Normalize names for matching while retaining a display form only where needed. Split multi-person cells using verified template rules; whitespace alone is not a safe name delimiter.
- Validate dates, supported years, missing cells, unknown shift columns, duplicate assignments, and name parsing. Produce explicit row-level warnings rather than silently dropping uncertain data.
- Reconcile expected dates/months against imported workbooks and report missing or duplicate months before publishing annual recaps.

### Canonical data

Keep the imported representation separate from the recap model. A proposed canonical assignment is:

```ts
interface RosterAssignment {
  date: string;              // YYYY-MM-DD
  personKey: string;         // normalized matching key, not a login credential
  displayName: string;       // only if needed for surname disambiguation
  shiftCode: string;
  role: string;
  source: {
    workbook: string;
    sheet: string;
    row: number;
    column: number;
  };
}
```

`personKey` is a matching/indexing value, not authentication. Keep source details and the smallest necessary set of names out of recap responses. Build a separate annual recap model containing only display-ready aggregates.

### Public web app and API

The website is public, and the chosen access model treats individual schedules as public. Surname lookup is therefore discovery, not access control; visitors may enumerate surnames. The API should return only the requested recap, not workbook contents or arbitrary shift records.

An example API shape (not yet implemented):

- `GET /api/years` — years with a complete, published dataset.
- `GET /api/recap?year=2027&surname=...` — matching recap aggregates and any disambiguation choices.

Keep storage credentials and ingestion controls on the server. Never put service credentials in frontend code, committed files, or browser-delivered configuration. Rate limits and monitoring help protect service availability but do not make surname results private.

Before publishing real staff data, obtain approval from the roster/data owner and confirm that public, surname-searchable individual summaries are acceptable. Prefer synthetic test data. Keep source XLSX files under the ignored local `data/private/` path or in a separately access-controlled storage location; do not commit them or generated person-level data.

### Recap and analysis

Compute aggregates from validated assignments in a deterministic analysis module, separate from rendering. Candidate metrics:

- assignments by month, shift, role, and weekday;
- most frequent colleague by co-scheduled date, once the meaning of “on duty with” is confirmed from the roster layout;
- night and weekend assignments, when shift labels/dates support the classification;
- busiest month and longest consecutive-day run;
- source coverage and data-quality notes.

Document each metric's input fields and counting rule. Avoid presenting missing data as zero. Mark partial years and incomplete months clearly; compare years only when coverage is comparable.

### Sharing

Sharing should be user-initiated. Support hide-name and hide-detail options before generating cards or exports. Never include the source roster, raw assignments, or private ingestion metadata in a share artifact.

## Design direction

- **Format:** one scrolling page with dynamic content, not a tap-through story.
- **Screens:** works on both mobile and larger screens.
- **Design system:** Material 3 Expressive.
- **Typography:** oversized headlines and statistics. The prototype uses Roboto Flex.

### Prototype reference

A static HTML prototype with synthetic data illustrates the direction. These details are a starting point and can change.

- **Colour:** light and dark Material colour schemes generated from the seed `#0d5c4b`.
- **Shape and motion:** extra-large corners, cookie shapes and spring transitions. Reduced-motion preferences turn animation off.
- **Calendar:** stays pinned while scrolling through all shifts, nights, weekends and the longest streak. A connected button group shows and switches the view.
- **Layout:** one column on phones; calendar beside the text on wide screens.
- **Chapter order:** intro, total shifts, year calendar, shift mix, busiest month, top colleague, share card.
- **Sharing:** share card with hide-name and hide-details switches, plus a copyable summary.

## Initial development milestones

1. **Inspect sample workbooks:** list layouts, sheet names, date/header patterns, cell formats, and name separators using approved data.
2. **Define schema and rules:** settle shift taxonomy, name normalization, month coverage, duplicate handling, and metric definitions.
3. **Build importer:** add workbook adapters, validation output, and synthetic fixtures for each supported layout.
4. **Build recap analysis:** create deterministic annual aggregations and focused tests.
5. **Build lookup API:** serve only published aggregate recaps; keep ingestion and storage credentials server-side.
6. **Build the recap UI:** surname matching, ambiguity handling, year selection, chapter navigation, and responsive layout.
7. **Privacy and release review:** verify public data approval, API enumeration behavior, share redaction, and that no real roster data is tracked in Git.

## Decisions recorded

- Input: development-provided XLSX workbooks; no user upload is required.
- Lookup: surname entry, with explicit handling for non-unique matches.
- Product: a personal annual, Wrapped-style recap.
- Deployment: public website backed by a service that keeps storage credentials server-side.
- Access model: schedules are intentionally treated as public; surname lookup is not authentication.
- Presentation: scrolling recap for mobile and larger screens, using Material 3 Expressive with large type.

## Not decided yet

- Frontend, API, hosting, and database technologies.
- Exact annual metrics and shift taxonomy.
- Whether colleague overlap means sharing a calendar date or the same shift, and how to handle repeated names/assignments within a date.
- How staff identities are disambiguated when surnames collide.
- Whether recap data is regenerated at build time, imported on demand, or published as versioned aggregates.
- Sharing formats and whether annual recaps should be retained between releases.
