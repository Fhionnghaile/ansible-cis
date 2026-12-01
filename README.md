# ansible-cis - CIS Level 1 hardening role

[![OpenSSF Scorecard](https://api.securityscorecards.dev/projects/github.com/Fhionnghaile/ansible-cis/badge)](https://securityscorecards.dev/viewer/?uri=github.com/Fhionnghaile/ansible-cis)

<!-- at-a-glance -->
> **Hardens a Linux host to the CIS Level-1 benchmark the same way, every time.**  
> **Result:** ansible-lint clean at the production profile; idempotent — a second run reports changed=0 (verified on a real Ubuntu 24.04 EC2 host, 30 Nov 2026).  
> **Reproduce:** `ansible-lint   # idempotence: run the role twice; the 2nd run changes nothing`  
> ![CI](https://github.com/fhionnghaile/ansible-cis/actions/workflows/ci.yml/badge.svg) [![OpenSSF Scorecard](https://api.scorecard.dev/projects/github.com/Fhionnghaile/ansible-cis/badge)](https://scorecard.dev/viewer/?uri=github.com/Fhionnghaile/ansible-cis)
>
> **What this is worth:** Applies the same CIS baseline to every host, and re-runs safely on a schedule (a second run changes nothing) to stop drift.


An **idempotent** Ansible role that hardens a Debian/Ubuntu host to a **CIS Level 1** profile, plus a
compliance playbook that emits a **before/after pass-fail report**.

```bash
ansible-galaxy collection install -r requirements.yml
ansible-playbook playbooks/harden.yml          # apply hardening (run twice -> zero changes = idempotent)
ansible-playbook playbooks/compliance.yml      # -> /tmp/cis-compliance-report.md
```

## Controls
Unused filesystems (1.1) - SSH daemon (5.2) - password policy (5.3/5.4) - auditd + rules (4.1) -
network sysctls (3.x) - host firewall (3.5). Each group toggles via `roles/cis_hardening/defaults/main.yml`.

## Quality
`ansible-lint` (production profile) + `yamllint` + `--syntax-check` run clean in CI; idempotence is
verified by a second converge producing zero changes.

## Real-AWS test run (30 Nov 2026)
Run from AWS CloudShell in a dedicated sandbox account (an AWS Organization member account with guardrail SCPs, a budget alarm and no long-lived credentials), region us-east-2. Every resource was destroyed afterwards and a leftovers check came back empty.

Host: a fresh Ubuntu 24.04 LTS EC2 instance (Canonical image, t3.micro, IMDSv2, no SSH key, reached
through SSM). `playbooks/harden.yml` was run on the host twice from a fresh clone of this repo, and the
instance was then terminated.

| Attempt | Result | Fix |
|---|---|---|
| 1 | Failed at the SSH task: `sshd -t` needs `/run/sshd`, which Ubuntu 24.04 (socket-activated ssh) creates only on the first connection | Create `/run/sshd` before validating `sshd_config` (`f2cacbb`) |
| 2 | Both runs completed (failed=0), but the second run reported **changed=2**: `ufw default deny` and `ufw enable` print a "changed" message even when nothing changed | Decide both from the `ufw status` query (`10fe3dd`) |
| 3 | **PASS**. Run 1: ok=20, changed=16, failed=0. Run 2: ok=15, **changed=0**, failed=0, skipped=2 (idempotent) | — |

The CI checks hadn't caught either bug, which is why the role is also tested on a real host.

## License
MIT.

## Key decisions

- Idempotent by construction, so it doubles as drift-correction, not just first-time setup.
- Built-in modules and namespaced vars only — no external dependencies to break on someone else's machine.
- Emits a compliance report, so the run is also an audit artifact.

## Scope & limits

- CIS Level 1 (the broad baseline); Level 2 and host-specific exceptions are deployment choices.
- Hardening can break bespoke apps — test against your workload before enforcing.

