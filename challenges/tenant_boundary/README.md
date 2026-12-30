# Challenge 001: Tenant Boundary

**Difficulty:** beginner-friendly · **Language:** Python

**Current source inspection:** The implementation contains a tenant-ownership check and four unit-test cases. Fresh test execution is required before claiming a passing suite.

## Scenario

Two fictional organizations have separate records. A signed-in caller should retrieve only records belonging to the caller's tenant. The original exercise intentionally omitted this boundary check; the current code includes it.

## Verify locally

From the repository root:

```bash
python -m unittest discover -s tests -v
```

The current test file contains cases for:

- Tenant A retrieving its own synthetic record.
- Missing records returning `None`.
- Tenant A being denied access to tenant B's record.
- Tenant B being denied access to tenant A's record.

Historical documentation described two passing tests and one expected failure before correction. Do not treat that old result as current evidence.

## Files

- `service.py` — synthetic tenant-boundary implementation.
- `../../tests/test_tenant_boundary.py` — current regression cases.

Fictional records only; no production systems, credentials or external dependencies. See [contributing guidance](../../CONTRIBUTING.md).
