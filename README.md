# MeinVerein — Open Edition

A German-language browser-based club administration prototype for small associations. No account, server or registration required. This is a separate implementation, not a port of an existing desktop release.

## Features

- Member list and membership status
- Financial accounts, income and expenses, multiple categories
- Chronological transaction numbers, deletion and recalculation
- Manual account balance adjustment
- Annual reports grouped by account; print to PDF
- Local JSON backup and restore

## Run locally

Serve the directory using `python -m http.server 8000` and visit `http://localhost:8000`. Or host the static files on GitHub Pages. No package installation is necessary.

## Privacy and limitations

Starts with an empty database. Data is saved in browser localStorage, not transmitted by the app. It is not encrypted, shared or synchronized. Clearing site data removes it; use backups. Avoid using on shared computers. This prototype is not certified accounting software; deletion and renumbering do not provide an immutable audit trail. No SEPA, multi-user access, or production security audit is included.

## Development

Run `node --test core.test.mjs` with Node.js 20+. Contributions and issue reports are welcome.
