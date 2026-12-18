# BiyoSahan — Water Resilience Lab

A local-first civic-tech prototype for documenting water-point conditions, estimating supply coverage, and transparently organizing follow-up priorities.

## Run
Open `index.html` in a modern browser. No build step, account, API key, or backend is required.

## Features
- Water-point registry with create/edit, search, and status filters
- Browser-local persistence using localStorage
- CSV export for backup and sharing
- Water supply coverage and per-person estimate calculator
- Adjustable, explainable priority ranking
- English / Somali interface toggle
- Responsive layout for mobile and desktop

## Data integrity
The initial records and schematic markers are illustrative sample data. They are not verified reports, live sensor readings, or an accurate navigational map. The priority score is a transparent planning aid, not an official drought index. The calculator only uses values entered by the user.

## Privacy
Records remain in the current browser's local storage unless exported by the user. Clearing browser data can remove locally stored records; export a CSV backup when needed.

## Future development
A field-ready deployment would require consent and data governance, verified field reports, secure synchronization, and authoritative environmental datasets.
