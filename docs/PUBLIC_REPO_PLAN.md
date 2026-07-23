# Private-to-public repository plan

**Project:** Atlanta Libertarian Directory  
**Status:** Planning  
**Owner:** Reuben Bowlby  
**Last updated:** 2026-07-23

## Purpose

Build a small, source-first directory that helps people find Libertarian Party organizations, events, and historical context in the Atlanta metro area. Start privately so structure, sourcing, privacy, and maintenance can be reviewed before publication. The long-term goal is a useful public resource that can be shared with, corrected by, or eventually maintained in partnership with Libertarian Party organizations—without presenting itself as official party property unless that relationship is explicitly authorized.

## Recommended repository posture

- **Initial visibility:** private repository under an operator-controlled account or organization.
- **Public identity:** neutral, descriptive name; do not use LP Georgia, Libertarian Party, or affiliate marks in the repository name without permission.
- **Public relationship:** describe it as an independent community directory unless written authorization or a maintainer relationship exists.
- **Data model:** every event, contact, and historical claim gets a source URL, checked date, confidence/status, and—where relevant—an expiry or re-check rule.
- **No personal-data harvesting:** publish only organizational channels and publicly listed officers where there is a legitimate public purpose. Do not add private phone numbers, personal emails, home addresses, or inferred affiliations.

## Phased plan

### Phase 0 — Private foundation

1. Initialize Git metadata and a protected default branch.
2. Add a license decision record; do not assume that public visibility permits republishing third-party text or photos.
3. Add `CONTRIBUTING.md`, `CODE_OF_CONDUCT.md`, `SECURITY.md`, and correction issue templates.
4. Define source records with claim, source, publisher, dates, checked date, status, and notes.
5. Separate stable history from volatile events and contacts.
6. Run a privacy and attribution review over the current documents.

**Exit gate:** a second reviewer can update or challenge an entry without private chat context.

### Phase 1 — Private pilot

1. Add structured files for organizations, events, and election results while retaining readable Markdown views.
2. Add validation for required source fields, dates, URLs, and stale-event markers.
3. Use pull requests for changes; require one non-author review for public-facing factual changes.
4. Invite a local organizer, an election-data reviewer, and a privacy-minded reviewer.
5. Track corrections and disagreements in issues rather than silently overwriting history.

**Exit gate:** pilot reviewers can verify event/contact entries and use the correction path.

### Phase 2 — Public release candidate

1. Remove private notes, personal data, unpublished correspondence, tokens, and local filesystem paths.
2. Replace copied prose with short summaries and links; attribute necessary quotations.
3. Add independence language and “last checked” dates.
4. Mark stale events as historical rather than silently deleting them.
5. Add maintainer succession instructions.
6. Run secret scanning, link checks, Markdown checks, and a manual source audit.

**Release gate:** owner approval after privacy, licensing, source-quality, and identity review.

### Phase 3 — Public launch and stewardship

1. Publish only after the release gate passes.
2. Invite corrections from LP Georgia and Atlanta-area affiliates.
3. Offer handoff or shared maintenance only by explicit agreement; do not imply endorsement.
4. Re-check volatile listings on a defined cadence and record the check.
5. Publish a quarterly changelog of additions, corrections, stale removals, and unresolved questions.

## Proposed repository layout

```text
README.md
LICENSE
CONTRIBUTING.md
CODE_OF_CONDUCT.md
SECURITY.md
CHANGELOG.md
data/
  organizations.yml
  events.yml
  elections.yml
docs/
  CONTACTS.md
  EVENTS.md
  HISTORY.md
  RESEARCH.md
  SOURCES.md
  PUBLIC_REPO_PLAN.md
scripts/
  validate-directory.ps1
.github/
  ISSUE_TEMPLATE/
  pull_request_template.md
  workflows/validate.yml
```

## Governance decisions before launch

| Decision | Default recommendation | Owner approval |
|---|---|---|
| Repository name | Neutral and geographic, e.g. `atlanta-liberty-directory` | Required |
| License | Decide after source/license review; CC BY 4.0 is a candidate for original documentation only | Required |
| Official status | Independent unless written authorization says otherwise | Required |
| Maintainer model | Small maintainer group with non-author review | Required |
| Event freshness | Mark current, stale, cancelled, or historical; never silently delete | Required |
| Party contact data | Organizational channels and already-public role listings only | Required |
| Handoff | Transfer or shared maintenance only by explicit agreement | Required |

## Definition of ready for public release

- No secrets, private correspondence, or unnecessary personal data.
- Every current event and contact has a source and checked date.
- Historical claims distinguish primary, secondary, and inferred material.
- License and attribution choices are documented.
- Independence/endorsement language is clear.
- Correction, takedown, and security-report paths exist.
- Validation passes and a non-author reviewer signs off.
- Owner explicitly approves the visibility change.

## Immediate next steps

1. Decide the repository name and owner account/organization.
2. Approve the independent-resource wording.
3. Review current documents for personal data and licensing/attribution issues.
4. Initialize the private repository and add governance files.
5. Invite two or three pilot reviewers before public launch.

