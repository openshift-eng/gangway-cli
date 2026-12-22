# Gangway CLI

A really simple quick CLI client for the gangway API. Needs some polish,
should probably handle reading the response back and calling the status
API.

Set MY_APPCI_TOKEN to your core-ci token (see "How to Get the Token" below),
and then build and call the CLI.

Example:


```
$ export MY_APPCI_TOKEN="sha256~secret"
$ go build .
$ ./gangway-cli \
    --api-url="https://gangway-ci.apps.master.ci.devcluster.openshift.com" \
    --initial "registry.ci.openshift.org/ocp/release:4.14.0-0.nightly-2023-07-05-071214" \
    --latest "registry.ci.openshift.org/ocp/release:4.14.0-0.nightly-2023-07-05-071214" \
    --job-name periodic-ci-openshift-release-master-ci-4.14-e2e-aws-ovn
```


Use --jobs-file-path to capture JobRunIdentifier JSON which can be fed into other tooling like aggregation analysis

```
$ ./gangway-cli \
    --api-url="https://gangway-ci.apps.master.ci.devcluster.openshift.com" \
    --initial "registry.ci.openshift.org/ocp/release:4.14.0-0.nightly-2023-07-05-071214" \
    --latest "registry.ci.openshift.org/ocp/release:4.14.0-0.nightly-2023-07-05-071214" \
    --job-name periodic-ci-openshift-release-master-ci-4.15-upgrade-from-stable-4.14-e2e-aws-ovn-upgrade \
    --num-jobs 10 \
    --jobs-file-path="/path/to/results/for/gangway/"
```

## What the CLI sends

The CLI issues a `POST` to `<api-url>/v1/executions/<job-name>`, authenticated
with `Authorization: Bearer $MY_APPCI_TOKEN`, and a body of:

```json
{
  "job_execution_type": "1",
  "pod_spec_options": {
    "envs": {
      "RELEASE_IMAGE_INITIAL": "<value of --initial>",
      "RELEASE_IMAGE_LATEST": "<value of --latest>"
    }
  }
}
```

`job_execution_type` is always `"1"`, which triggers a periodic job. Extra
`--env VAR=VALUE` pairs are added to `pod_spec_options.envs`; note that
multistage job parameters must be prefixed with `MULTISTAGE_PARAM_OVERRIDE_`
to take effect (see the REST guide linked below).

> **Note on the request format:** passing the job name in the URL path is the
> CLI-specific form of the create request. The
> [REST guide](https://docs.ci.openshift.org/how-tos/triggering-prowjobs-via-rest/)
> documents the canonical form as `POST /v1/executions` with `job_name` in the
> request body. The deployed core-ci service currently accepts both forms; the
> response, the env override semantics, and the execution-status query below
> are the same either way.

To check the status of a triggered run, query the REST API with the
execution ID it returned:

```
$ curl -X GET -H "Authorization: Bearer $MY_APPCI_TOKEN" \
    https://gangway-ci.apps.master.ci.devcluster.openshift.com/v1/executions/<execution-id>
```

Example input to job-run-aggregator

```
 ./job-run-aggregator analyze-job-runs \
  --timeout=7h \
   --working-dir /path/to/results/for/testaggregation \
   --google-service-account-credential-file /path/to/gcp/credentials.json \
   --job periodic-ci-openshift-release-master-ci-4.15-upgrade-from-stable-4.14-e2e-aws-ovn-upgrade \
   --payload-tag GANGWAY \
   --job-start-time 2023-10-18T13:20:13Z \ 
   --static-run-info-path=/path/to/results/for/gangway/gangway_periodic-ci-openshift-release-master-ci-4.15-upgrade-from-stable-4.14-e2e-aws-ovn-upgrade_2023-10-18T13:20:13.15912424-04:00.json

```

More info: https://docs.ci.openshift.org/how-tos/triggering-prowjobs-via-rest/

## FAQ

## How to Get the Token

Each SSO user gets a personal token from the core-ci cluster:

- Log in to the core-ci console at https://console.core.ci.openshift.org/, or
- with the core-ci cluster context selected, run `oc whoami -t`

For further information, see: https://docs.ci.openshift.org/how-tos/triggering-prowjobs-via-rest/

## What images to use?

You might want to check a build from: https://amd64.ocp.releases.ci.openshift.org/

`--initial` only needs to be different from `--latest` if you are testing an upgrade (usually not needed)

## How to Find the Jobs

You might find it easier to find the job names you want to test from Sippy:
https://sippy.dptools.openshift.org/sippy-ng/jobs

