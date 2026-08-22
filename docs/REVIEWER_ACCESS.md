# Trusted Reviewer Access

Do not expose the proprietary PAIL core through the public website to let a
friend inspect it. Use one of these bounded options.

## Source reviewer

Create a private GitHub repository or private review branch containing the
specific release candidate. Add the reviewer as a read-only collaborator where
your GitHub plan permits it. Remove access after the review and rotate any test
secrets that were shared out of band.

The review package should exclude:

- customer data and local runtime databases;
- `.env`, keys, audit secrets, tokens, and Cloudflare credentials;
- generated benchmark outputs containing sensitive values;
- unrelated robotics, currency, or research projects.

## Behavior reviewer

Prefer a signed binary/wheel/container plus synthetic fixtures when the reviewer
needs to test behavior but not inspect rule implementation. Include checksums,
version, test commands, expected decisions, and a deletion script.

## Design partner

For a company evaluation, provide a dedicated tenant and private runtime rather
than public-repository access. Agree on labeled questions, expected releases and
refusals, retention, permitted data, success metrics, and closeout deletion.

## Minimum review brief

Ask the reviewer to report:

1. wrong evidence released;
2. useful answer withheld;
3. conflict missed;
4. unsupported answer generated;
5. latency and resource use;
6. confusing installation or UI step;
7. security or privacy concern.
