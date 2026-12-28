# config0-scan-test-files — CENTRAL SOURCE for the scan E2E harness

This repo is the single source of truth for the scan E2E fixtures. It holds every
asset, every version, plus golden placeholders. **It is never scanned** — every
asset subtree lives under `assets/` (not at the repo root), so the scan classifier
(which keys on a top-level `scripts/`, `execgroups/`, or `workflows/` directory
followed by `_config0_configs`) finds nothing to classify here.

The scan E2E harness resets the tier repos, **copies** the right
`assets/<asset>/<ver>/*` subtree into the tier repo root, commits, and scans.

## Layout

```
assets/
  script/resource_wrapper/{v1,v2,v3,v4}/scripts/_config0_configs/_bin/resource_wrapper.sh
  script/resource_wrapper/perms/...    # same bytes as v4, git mode flipped (chmod-only WI1 test)
  execgroup/lambda_bundle/v1/...       # static bonus chrootfiles execgroup
  execgroup/run_terraform/{v1,v2,v3}/...
  workflow/run_test_stack/{v1,v2}/...     # add_script + add_execgroup + add_subworkflow
  workflow/vpc_substack/{v1,v2}/...       # standalone subworkflow pulled in by run_test_stack
goldens/   # NULL/placeholder assertion values; filled by phase-10's first clean scan
```

## FQNs

- script:    `williaumwu:::config0-automated-test-group0::resource_wrapper.sh`
- execgroup: `williaumwu:::config0-automated-test-group1::run_terraform`
- subworkflow:  `williaumwu:::config0-automated-test-substack::vpc_substack`

## Tier-repo composition

- group0  = script@N + lambda_bundle@v1 (static)
- group1  = run_terraform@N
- group2  = run_test_stack@N
- subworkflow = vpc_substack@N

Do not hand-edit the tier repos — the harness populates them per run from this central source.
