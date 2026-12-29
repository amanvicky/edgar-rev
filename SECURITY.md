# Security Policy

edgar-rev is a zero-dependency Python CLI that pulls a public company's
annual revenue history from SEC EDGAR filings. It reads public data only and
needs no API keys.

## Reporting a vulnerability

Please report vulnerabilities privately through GitHub's private vulnerability
reporting for this repository (Security tab). Do not open a public issue for a
security problem.

Especially in scope:

- Anything that makes edgar-rev fetch URLs other than SEC EDGAR endpoints
  (SSRF via ticker/CIK input, redirect handling, path traversal in cache or
  output files)
- Parsing filing data in a way that executes code or writes outside the
  intended output location
- Silently wrong numbers: misattributed filings, wrong fiscal years, or
  restated figures presented as originals. Data correctness bugs are treated
  as seriously as security bugs here; include the ticker and filing accession
  number so it can be reproduced.

## Fair access

edgar-rev identifies itself to EDGAR and stays within SEC fair-access rate
limits. Please do not use it to hammer EDGAR or to evade those limits; if you
need bulk data, use the SEC's bulk datasets instead.

## Supported versions

The latest code on the main branch is supported. Fixes land there first.

## Not financial advice

Revenue history is public filing data, not investment advice. Verify figures
against the original filings before making decisions with them.
