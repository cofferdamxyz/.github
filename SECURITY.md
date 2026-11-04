# Security policy

Thank you for helping keep Cofferdam and its users safe.

## Reporting a vulnerability

Please report security issues privately through GitHub: open the affected
repository, go to **Security → Report a vulnerability**, and describe the issue.
Do not open a public issue, pull request or discussion for a vulnerability.

Include what you can of the following: the repository and commit or release,
the component affected, steps to reproduce or a proof of concept, and the impact
you expect. If the issue involves on-chain behaviour, name the network and the
contract address.

## What to expect

- We acknowledge a report within 3 business days.
- We send a first assessment, including whether we accept the issue and how
  severe we think it is, within 10 business days.
- We keep you informed while we work on a fix, and agree a disclosure date with
  you. We credit you in the advisory unless you prefer otherwise.

Cofferdam does not run a paid bug bounty at this time.

## Scope

In scope: the repositories of the `cofferdamxyz` organisation that we develop,
including `cofferdam-api`, `cofferdam-attester`, `cofferdam-sdk`,
`cofferdam-prover`, `base-contracts` and `lockkeeper`. Our contracts are
deployed on Base Sepolia (testnet) only; there is no mainnet deployment yet.

Out of scope, please report upstream instead:

- `self` is a fork of [Self](https://github.com/selfxyz/self). Report issues in
  Self itself to the Self project.
- `coworkers` is a fork of
  [fayazara/coworkers](https://github.com/fayazara/coworkers). Report issues in
  the upstream code to that project; report issues in our changes to us.

## Safe harbour

We will not pursue legal action against anyone who, in good faith, reports a
vulnerability to us privately, avoids privacy violations, data destruction and
service disruption, does not access or change other people's data beyond what
is needed to show the issue, and gives us reasonable time to fix it before any
public disclosure. Do not test against other users' accounts or funds, and do
not run denial-of-service or social-engineering tests.
