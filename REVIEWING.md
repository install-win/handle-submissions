# Reviewing handle applications

Keep questions, decisions, and outcome links on the issue so applicants can
follow their request.

Labels are mutually exclusive by application type: `handle-application` means a
payload application; `curator-application` means a curator namespace
application. Never place both on one issue. Existing issues keep their original
label and type until a reviewer explicitly changes them; never bulk-reclassify.

## Review criteria

- Check handle syntax, reserved names, the current registry, and open
  applications. Application alone does not reserve a handle. Link duplicates
  to the existing request.
- Confirm the applicant's relationship to the source and requested namespace.
  Ask for public evidence when identity or organizational authority is unclear.
- Check that the public source and script permalink match. Review the specific
  file at the stated commit. A permalink does not freeze downloads or external
  resources used by the script.
- Compare technical intent and effects with the script; request corrections
  where needed. Do not execute submitted scripts as a prerequisite to review.
- Re-review changed revisions and materially changed declarations. Acceptance
  is not blanket approval of future revisions.

## Statuses

Keep exactly one application-type label (`handle-application` or
`curator-application`) and exactly one current `status:*` label. Replace the
old status as review advances or returns for more information.

| Status | Meaning |
| --- | --- |
| `status:submitted` | Application received on GitHub. |
| `status:in-review` | Maintainer review in progress. |
| `status:needs-info` | Applicant needs to answer a specific question. |
| `status:accepted` | Accepted; publication pending. |
| `status:published` | Public registry entry and endpoint available. |
| `status:declined` | Request will not proceed; explain why. |
| `status:withdrawn` | Applicant withdrew the request. |

Keep accepted applications open. Before marking published, check the public
entry and endpoint and link the entry in the issue. Close published issues as
completed; close declined/withdrawn issues as not planned with an explanation.
Explain any change to an accepted decision before publication.

Do not request secrets or confidential information in public discussion.
Review does not certify script safety, acceptance does not guarantee immediate
publication, and no review deadline is promised.

## Curator applications

This section covers bare-root curator namespace applications (label
`curator-application`). A curator namespace indexes payloads, serves no script,
and is not executable. Acceptance becomes effective by merging the reviewed
curator record into `app/registry.json`; curators do not use the 14-day payload
reservation flow.

### Eligibility filter and ranking

Competing applications for one root are processed in two stages:

1. **Eligibility filter.** An application that fails the published eligibility
   rules (handle policy, reserved names, registry occupancy, active
   reservations, missing or invalid ownership/steward evidence) is filtered out
   before ranking, with a public reason on the issue.
2. **Ranking.** Eligible applications are ranked in this exact order:
   1. Exact control/authorization evidence (the ownership link and steward
      accounts actually demonstrating control of the name).
   2. Verifiable public use or maintenance evidence.
   3. The time at which complete materials were supplied.

   Opening time is never the tie-break; only the completion time of complete
   materials is, and only after the evidence criteria.

### Counter-evidence window

The first complete application for a root opens a **7-day public
counter-evidence window**. Stronger evidence or a material eligibility
challenge raised during that window can change the result. Record the window's
start and outcome on the issue.

### Dormancy review

A curator namespace may enter dormancy review after **24 months** without
public maintenance activity. Dormancy pauses new payload applications under the
root; existing payloads are preserved. A **60-day public notice/remediation
period** with a written public decision precedes any reclaim. Record dormancy
notices and decisions on a public issue.

### Revocation

Safety or abuse revocation follows a separate public process: a written public
reason and an appeal window are required. A namespace is revocable
stewardship, not a permanent property right; revocation never deletes the
application or review history.

### Reviewer count

One reviewer may apply these published rules with public notice and a written
reason. Two reviewers without a conflict of interest are preferred for
contested decisions when staffing permits, but are not a prerequisite for a
rule-based decision.

### Steward authorization for payloads

A payload application under a curator root cannot be accepted until a
registered curator steward publicly comments on the payload issue, naming the
complete `root.sub` and explicitly agreeing. An organization curator is
represented by its owner/admin or another publicly registered steward. Silence
is not consent: if authorization is not supplied within **14 days**, the
application closes with an explanation and may be resubmitted when
authorization exists.

A payload application received before authorization exists stays in
`status:needs-info` and cannot move to `status:accepted` until the public
authorization comment appears. An active reservation on the bare root blocks
payload applications under that root.

### Evidence policy (needs-info)

Requested evidence must follow public criteria. Ordinary applicants are never
asked for a planned payload or a maintenance history. Reviewers cannot add
unpublished evidence requirements case by case; the only extra-evidence trigger
is the published [watchlist](WATCHLIST.md), and any request made under it must
state the public criterion it applies.
