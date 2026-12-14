# Manual QA sample: signup and onboarding

**Ayoola Oluwatimilehin · Innovate With Enioluwatilehin**  
[Business website](https://innovatewithenioluwatilehin.com)

[Read two anonymized project case studies](case-studies.md) for mobile release QA and public-records validation.

This is an illustrative QA deliverable for a fictional product, not a client engagement or a record of tests run on a live site. It shows what a founder receives after commissioning a focused manual QA pass.

## Scope

One journey: landing page → signup form → confirmation → first onboarding step. Test the agreed desktop and mobile browsers with test data in an approved environment. Excludes load testing, security testing, and production changes.

## Release checklist

| ID | Scenario | Expected result |
| --- | --- | --- |
| QA-01 | Start signup on desktop and mobile | Primary button opens the correct signup step; all required fields are visible and usable. |
| QA-02 | Submit with an empty field or invalid email | Clear feedback identifies the field without erasing valid entries. |
| QA-03 | Complete signup with valid test details | Confirmation appears once and the user reaches the first onboarding step. |
| QA-04 | Retry after a simulated connection interruption | The user can tell whether submission succeeded; retrying does not create a duplicate test account. |
| QA-05 | Navigate the signup form by keyboard | Focus follows a logical order and stays visible; fields and errors have usable accessible names. |
| QA-06 | Go back after reaching onboarding | The user remains signed in and can resume from the correct step. |

## Example defect report

**QA-02 · Signup clears valid fields after a validation error**  
**Severity:** Medium. Signup is still possible, but repeat entry adds friction.  
**Context:** Illustrative mobile browser scenario. A live report would include the observed browser and OS versions, build, and a redacted screenshot or recording.

1. Open the signup form and enter a valid name.
2. Enter an email address without an `@` and select **Continue**.
3. Observe the field error and the name field.

**Expected:** The email field shows a specific error, and the valid name remains.  
**Illustrative actual:** The error appears, but the form clears the name.  
**Retest:** Check invalid email and missing email on both agreed browsers, then complete signup with valid test details. Confirm the valid name remains in both error cases and the corrected submission advances once.

## What a paid first milestone includes

An agreed test matrix for one flow, a pass/fail/blocked summary, prioritized reproduction steps, and redacted evidence for any issues found. The client supplies an approved build or staging URL and test data. Scope and a funded milestone come before testing. To request a fixed quote, share the flow you want checked and the devices or browsers that matter most.
