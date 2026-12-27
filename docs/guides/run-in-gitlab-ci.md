# Run vefkit in GitLab CI

vefkit is a plain Node.js command, so GitLab CI can run it with nothing but a
`node` image. Add this to `.gitlab-ci.yml` at the top of your repo:

```yaml
default:
  image: node:22
  before_script:
    - npm install --global --no-audit --no-fund @vefkhq/vefkit@0.2.1

vefkit-scan:
  script:
    - vefkit scan . --format json > vefkit-scan.json
  artifacts:
    when: always
    paths:
      - vefkit-scan.json
    expire_in: 30 days

vefkit-lint:
  script:
    - vefkit lint
```

Both jobs run on every push. `vefkit-scan` checks the whole checkout for API
keys and tokens; `vefkit-lint` checks `CLAUDE.md`, `AGENTS.md`, skills and
`.mcp.json`. Pin the vefkit version, and raise it on purpose, so a new rule
does not fail a pipeline that passed yesterday.

## What the exit codes do to the pipeline

GitLab fails a job when its script exits with anything but `0`. The codes are
the ones `vefkit scan --help` and `vefkit lint --help` print:

| Job | `0` | `1` | `2` |
| --- | --- | --- | --- |
| `vefkit-scan` | clean: the job passes | secrets found: the job fails | usage error: the job fails |
| `vefkit-lint` | no errors: the job passes | an error finding, or more warnings than `--max-warnings`: the job fails | usage or config error: the job fails |

To see findings without failing the pipeline, add
[`allow_failure`](https://docs.gitlab.com/ci/yaml/) with `exit_codes: [1]` to
the job. The job then shows a warning for `1` and still fails for `2`.

## Keep the report

`--format json` writes one JSON document, and the job keeps it as an artifact
you can download from the job page. `when: always` keeps it when the scan fails
too, which is when you want it
([`artifacts:when`](https://docs.gitlab.com/ci/yaml/#artifactswhen)). For SARIF
2.1.0 instead, use `--format sarif > vefkit-scan.sarif` and keep that file.
Values are redacted in both, so the artifact holds no secret: only the file,
the line, the rule and a masked preview.

The job log shows nothing when the report goes to a file. To have the same
report for people in the log as well, run the scan a second time without
`--format`, or drop the artifact.

## When the scan fails

Rotate the key at the provider first; removing it from the repo does not make
it safe again. Then remove it from the file, or mark a line that is not a
secret with `vefkit-allow`; see
[The secret scan](../../README.md#the-secret-scan). A secret that is already in
git history stays there: the scan reads the files of the checkout, not the
history.
