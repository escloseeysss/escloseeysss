![DevOps Engineer · Kubernetes, CI/CD and database recovery](assets/cover.svg)

I work on infrastructure automation, Kubernetes, observability and database recovery. My projects turn failure scenarios into repeatable tests, from a stale binary behind a green health check to a gap in a backup chain.

## [Kube After Dark](https://github.com/escloseeysss/kube-after-dark)

**02:17 UTC. All pods are Ready. Every checkout returns 503. What would you check first?**

I built a browser game with **20 Kubernetes incidents in 10 pairs**. On the second night the same alert fires for a different reason. Trace the failure with kubectl and PromQL, fix the release and verify that customers can place orders again.

[**Play Night 1 →**](https://escloseeysss.github.io/kube-after-dark/#checkout-1) · [Daily Challenge](https://escloseeysss.github.io/kube-after-dark/daily/) · [15-minute interview](https://escloseeysss.github.io/kube-after-dark/interview/) · [Play in Russian](https://escloseeysss.github.io/kube-after-dark/?lang=ru#checkout-1) · [Source](https://github.com/escloseeysss/kube-after-dark)

## Projects

| Project | Question it answers | CI |
| :--- | :--- | :--- |
| [**SLO Lab**](https://github.com/escloseeysss/slo-lab) <br> Prometheus · Grafana | Can I detect a checkout outage while the health check stays green? | [![SLO Lab CI](https://github.com/escloseeysss/slo-lab/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/escloseeysss/slo-lab/actions/workflows/ci.yml) |
| [**Fleet Rollout**](https://github.com/escloseeysss/fleet-rollout) <br> Ansible · systemd | What rolls back when one host serves the wrong version during a rolling update? | [![Fleet Rollout CI](https://github.com/escloseeysss/fleet-rollout/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/escloseeysss/fleet-rollout/actions/workflows/ci.yml) |
| [**Subnet Ledger**](https://github.com/escloseeysss/subnet-ledger) <br> Terraform · OpenTofu | Can I add a zone without changing the CIDRs of existing subnets? | [![Subnet Ledger CI](https://github.com/escloseeysss/subnet-ledger/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/escloseeysss/subnet-ledger/actions/workflows/ci.yml) |
| [**Rollout Kit**](https://github.com/escloseeysss/rollout-kit) <br> Kubernetes · Helm | Will the disruption budget still allow a node drain when the autoscaler scales down? | [![Rollout Kit CI](https://github.com/escloseeysss/rollout-kit/actions/workflows/test.yml/badge.svg?branch=main)](https://github.com/escloseeysss/rollout-kit/actions/workflows/test.yml) |
| [**Probegrid**](https://github.com/escloseeysss/probegrid) <br> Go · HTTP | Is the service ready, and does the metrics endpoint still reject anonymous requests? | [![Probegrid CI](https://github.com/escloseeysss/probegrid/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/escloseeysss/probegrid/actions/workflows/ci.yml) |
| [**Restore Path**](https://github.com/escloseeysss/restore-path) <br> Python · SQL Server | Which log backup is missing from a point-in-time restore plan? | [![Restore Path CI](https://github.com/escloseeysss/restore-path/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/escloseeysss/restore-path/actions/workflows/ci.yml) |

## Try a recovery drill

A database needs to go back to **02:12 UTC**. The first inventory has all four backups. The second is missing a log file. Run both with Python 3.11+ to see where the chain breaks.

```sh
git clone https://github.com/escloseeysss/restore-path.git
cd restore-path
python3 restore_path.py examples/ledger.json --at 2026-03-08T02:12:00Z
python3 restore_path.py examples/gap.json --at 2026-03-08T02:12:00Z
```

The second command reports the missing LSN range and exits with code `1`. Both examples use synthetic data and run without a database.
