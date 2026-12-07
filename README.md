# hardened-al2023

A Packer and Ansible pipeline that builds a hardened Amazon Linux 2023 AMI,
aligned with the CIS Level 1 benchmark. The build is tested and scanned
before anything is published.

> **CIS-aligned, not CIS-certified.** [docs/controls.md](docs/controls.md)
> lists every control: what's implemented, what's skipped, and why.

## What gets hardened

- **SSH**: key-only, no root login, modern ciphers.
- **Kernel**: unused modules blocked, ASLR, restricted ptrace, no core dumps.
- **Network**: sysctl hardening and a default-deny firewall.
- **Auditing**: a full auditd ruleset, locked at boot.
- **Logging**: rsyslog and journald hardening, CloudWatch Agent.
- **Baseline**: AIDE file integrity, chrony, SSM Agent, password policy.

Always on: IMDSv2 required, encrypted root volume, no baked-in users or keys.

## Quick start

You need Packer 1.9+, Ansible 9+, and AWS credentials with the permissions in
[docs/iam-policy.json](docs/iam-policy.json).

```bash
git clone https://github.com/jetonecloud/hardened-al2023.git
cd hardened-al2023

ansible-galaxy collection install -r ansible/requirements.yml
cp packer/example.pkrvars.hcl packer/local.pkrvars.hcl
$EDITOR packer/local.pkrvars.hcl

make build
```

The build prints the new AMI ID and writes test and scan reports to
`reports/`. It fails if any blocking test fails. The `Makefile` also has
`fmt`, `validate`, `lint`, `test` and `scan`.

## Testing and scanning

- [Goss](https://github.com/goss-org/goss) profiles in `tests/goss/` run on
  the build instance before the AMI is created.
- [Trivy](https://github.com/aquasecurity/trivy) scans for vulnerabilities,
  secrets and misconfigurations. CI fails on any CRITICAL finding or secret.

## CI/CD

`.github/workflows/pipeline.yml` runs lint, build, test, scan and publish. It
runs on push to `main`, weekly, and on tags. Pull requests only run lint.
Publishing points the SSM parameter `/hardened-al2023/<region>/latest` at the
new AMI.

Set these repository variables:

| Variable | Purpose |
|---|---|
| `AWS_ROLE_ARN` | Role the pipeline assumes through GitHub OIDC |
| `AWS_REGION` | Build region (default `us-east-1`) |
| `PACKER_VPC_ID` / `PACKER_SUBNET_ID` | Network for the build instance |
| `PACKER_KMS_KEY_ID` | Optional key for root volume encryption |

The role needs the policy in [docs/iam-policy.json](docs/iam-policy.json) and
a trust policy for GitHub's OIDC provider scoped to your repo.

## Good to know

- A build costs a few cents. Each AMI you keep costs about $0.80 per GiB a
  month, and the weekly build makes a new one, so prune old ones. See
  [docs/cost-estimate.md](docs/cost-estimate.md).
- A full audit partition halts the instance by default. See
  [docs/threat-model.md](docs/threat-model.md).

## More

[CONTRIBUTING.md](CONTRIBUTING.md) · [SECURITY.md](SECURITY.md) ·
[CHANGELOG.md](CHANGELOG.md) · [Apache-2.0](LICENSE)
