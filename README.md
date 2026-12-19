![DevOps Engineer · Kubernetes, CI/CD and database recovery](assets/cover.svg)

I work on Kubernetes deployments, CI/CD pipelines and SQL Server recovery. I like to take a failure that’s hard to debug during an incident and turn it into a small test I can run before a release.

## Projects

| Project | Question it answers | CI |
| :--- | :--- | :--- |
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
