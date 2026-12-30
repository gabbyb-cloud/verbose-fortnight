# Verbose Fortnight

A small open-source Python quality lab for reproducing defects, designing regression tests and reviewing focused corrections.

[Try the portfolio simulation](https://gabbyb-cloud.github.io/gabbyb-portfolio-2027/demos/verbose-fortnight.html?mode=try) · [Contributing](CONTRIBUTING.md) · [Security guidance](SECURITY.md)

## What it demonstrates

- Tenant isolation and authorization boundary testing.
- Reviewing a deliberately introduced defect and its correction.
- Small, reproducible Python unit-test cases.

## Current repository state

Challenge 001 is a synthetic tenant-boundary exercise. The current implementation checks that the requested record belongs to the caller's tenant, and four test cases cover own-tenant access, missing records and both cross-tenant directions.

The historical challenge deliberately introduced the defect. See the [challenge guide](challenges/tenant_boundary/README.md) for the current verification procedure. No fresh test execution is claimed.

**Stack:** Python · unittest.

## Run locally

Python 3.10 or newer; no additional dependencies. Run `python -m unittest discover -s tests -v`.

## Scope and license

Fictional records only; not production authorization software. Maintainer review required for changes. [MIT license](LICENSE) · [Code of conduct](CODE_OF_CONDUCT.md).
