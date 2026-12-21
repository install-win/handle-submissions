# install.win handle applications

Apply for an install.win curator namespace or payload and follow its review here.

## Apply

1. Prepare your application at https://install.win/onboard.
2. Choose the matching application type and continue to the GitHub form to
   review the prefilled fields. A GitHub account is required to submit.
3. Confirm the declarations and submit. Save the resulting issue link to follow
   the review and answer questions.

You can also open a **Handle application** or **Curator namespace application**
from this repository's **New issue** page. If prefill is missing, copy your
application from the website and enter its values in the corresponding fields.

Use the **Handle application** for a payload under a curator namespace
(`root.sub`). It asks for the requested payload handle, applicant type,
category, source repository, exact script permalink, technical intent, and
declared effects. Use a public GitHub link to the PowerShell script at a
specific commit; press `y` in GitHub's file view to turn a branch link into a
permalink.

Use the **Curator namespace application** for a bare namespace (`@root`). It
asks for the requested namespace root, applicant type, category, namespace
scope, one public ownership link, and public steward accounts. A curator
namespace indexes payloads and serves no script, so no source repository,
script permalink, effects, or first payload is required.

Applications and discussion are public. Include only information you intend to
publish. Do not include passwords, tokens, personal contact details, or
confidential security reports.

## What happens next

A maintainer reviews the request and may ask for information. Follow the
issue's status label and discussion. Acceptance and publication are separate:
an accepted payload may still be waiting for publication, and a curator
acceptance becomes effective when the reviewed curator record is merged into
the public registry.

A payload application cannot be accepted until a registered curator steward
publicly comments on the issue, names the complete `root.sub`, and explicitly
agrees. Silence is not consent: if authorization is not supplied within 14
days, the application closes with an explanation.

A draft does not reserve a handle. An application does not register a handle or
guarantee acceptance. Review is not a guarantee of script safety, and no
response time is promised.

See [review guidance](REVIEWING.md), the [generic-name and dispute
watchlist](WATCHLIST.md), and the
[handle standards](https://install.win/protocol/handle).
