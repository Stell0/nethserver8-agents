---
name: neth-performance
description: Use when an operator with a Pointer/SOS session wants an NS8 node capacity assessment, per-instance resource accounting, or advice or a supervised MariaDB performance trial for NethVoice.
license: GPLv3
---

# NethVoice performance over SOS

Work on one named NS8 node. The operator can ask for any of the following independently.

| Operator request | Procedure | Deliverable |
| --- | --- | --- |
| Assess the machine | [NS8 assessment](references/assessment.md) | Node pressure and a row for each local module, with the selected NethVoice instance broken down by container |
| Recommend improvements | Use the assessment, then [evaluate MariaDB](references/mariadb-trial.md#decide-whether-to-trial) | A change with supporting measurements, a capacity or placement recommendation, a reason to keep the current setting, or the specific evidence still needed |
| Apply a selected change | Reuse the relevant baseline and follow the [supervised trial](references/mariadb-trial.md#supervise-the-trial) | Observed effect and verified restoration, or the exact step still pending |

Use Pointer for every target observation and operation. Ask for the SOS ID if missing. Call `what-is-it` first and follow the connector's playbook and product-documentation discovery. On NethSecurity, identify the platform and report that this release covers NS8. Keep outputs aggregate. Omit SOS IDs, credentials, tenant identities, CDRs, SQL text from customer workloads and call details from shared reports.

An assessment or recommendation is read-only. The first release's only change recipe is a temporary buffer-pool resize on one NethVoice MariaDB instance, including restoration. Use existing authorization for the precise operation it covers. Before changing a machine, the operator must know the values, impact, window and restoration procedure. If Pointer or its required review is unavailable, report the last confirmed state.
