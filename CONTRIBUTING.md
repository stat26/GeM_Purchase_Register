# Contributing

Feedback from procurement users and developers is welcome. You do not need coding experience to suggest a practical improvement.

## Feedback

Search existing Issues first. Use the bug or feature template, keep one topic per issue, and use fictional or redacted data. Do not post credentials, actual internal purchase records, patient information or sensitive links. For a security or privacy vulnerability, avoid publishing exploit details; seek a private contact channel with the maintainer first.

## Code contributions

1. Discuss substantial changes in an issue before implementing them.
2. Fork the repository, create a branch and edit `index.html`.
3. Open the file locally in a browser; no build is needed.
4. Keep changes focused, preserve offline functionality and existing third-party notices, and avoid unnecessary external dependencies.
5. Update README and the Unreleased changelog if behaviour changes.
6. Open a pull request describing the change, reason, tests and any limitations. Do not include real procurement data.

## Manual test checklist

- [ ] Add, remove, reorder and reuse items and alternatives; check undo behaviour.
- [ ] Test compatible units, rounding, incompatible units and manual quantity overrides.
- [ ] Test valid HTTPS URLs, malformed URLs and QR scanning against the entered URL.
- [ ] Check incomplete entries, review mode and ordering-view selections.
- [ ] Export JSON, reload it, and check quantities, links, comments and formatting; test a malformed backup.
- [ ] Test optional draft saving, restoration and deletion.
- [ ] Inspect A4 landscape and portrait print previews, long text and multi-page registers.
- [ ] Test locally without internet; note browser-dependent features and any untested areas.

Keep the interface clear for non-technical staff. Changes affecting quantities, storage or print output deserve particular care. Contributions are subject to maintainer review and the adopted project licence.
