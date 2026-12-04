# Reviewing handle applications

Keep questions, decisions, and outcome links on the issue so applicants can
follow their request.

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

Keep `handle-application` and exactly one current `status:*` label. Replace
the old status as review advances or returns for more information.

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
