# Selected project case studies

These case studies are based on private project documentation. They summarize scope and test boundaries without publishing private code, project names, screenshots, or records. They do not identify clients or claim independently verified business results.

## 1. Mobile ordering app: release readiness

**Problem.** An ordering app needed a release check after changes to menu navigation, empty states, and order communications. Checkout and active orders still needed to behave as expected.

**Project approach.** The release scope separated changed flows from critical regression flows. Existing checkout and active-order tests remained part of the regression set. The iOS workflow paired regression tests with a TestFlight build so the candidate could be reviewed before any public release.

**What still needed a real device.** The documentation distinguished foreground chat and unread indicators from background notifications. Real exchanges across customer, merchant, and driver accounts, and background notification delivery, still needed separate device verification. A TestFlight workflow was not evidence of a public launch.

**Relevant to a client brief:** mobile release smoke checks, checkout and order-status regression coverage, and a clear handoff listing what still needs device verification.

## 2. Procurement research tool: organization matching and data validation

**Problem.** Public procurement notices and company-register entries are separate records. A supplier name alone is not enough to establish that two entries refer to the same organization.

**Project approach.** The tool separated notice collection, organization matching, and evidence review. A match had to be backed by source evidence rather than treated as a fact merely because two names looked alike.

**How verification was isolated.** The documented test suite used mock network responses and a temporary database. A separate workflow check used a synthetic record and was designed not to modify the live database. The point was to check how records move through the workflow without touching live data.

**Relevant to a client brief:** public-records research workflows, evidence checks, and testing with mock inputs rather than production data.

## Work inquiries

For a paid first milestone, send the workflow that matters most and the device, browser, or data source it depends on. See the [manual QA sample](README.md) for an example of the deliverable format.
