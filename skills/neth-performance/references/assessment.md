# NS8 assessment

## Establish placement and time

Use `list-modules` for instance IDs, versions, node IDs and rootless flags. On the leader, `cluster-action` with `get-cluster-status` and `list-nodes` gives cluster role, node inventory and capacity. `what-is-it` returns the product. Separately verify the hostname and local node ID through the SOS session used for local observations. If no dedicated tool supplies these, use bounded Pointer reads such as `hostname` and a read of only `NODE_ID` in the installed node's state environment. Match the local hostname or FQDN to the operator's target and the local node ID to the requested node and inventory. Cross-check the inventory FQDN when `list-nodes` supplies it. That field can be empty without metrics, and `get-cluster-status` may emit a placeholder hostname. Filter every host query to the verified node.

Use the metrics instance's placement to select its SOS session. For an authorized additional node session follow Pointer's `start-node-support` contract and identify the returned session before use. It can return an existing session ID. Close a secondary session through the leader only when you established that you opened it and verification or recovery is complete. If ownership is unclear, leave it available and tell the operator.

Use `system-time`; report start, end and timezone. Default to the preceding 24 hours, or use the requested incident window. Read current values alongside the interval of highest *relevant* pressure. Keep peer measurements aligned to that interval. Separate independently timed maxima.

## Node pressure

Use `prometheus-query` on the metrics module's own node. Discover metric names and labels first. Issue bounded range queries with absolute times, initially a five-minute step. Check coverage and gaps. Where history is absent, use passive current readings or two timestamped samples of cumulative counters. State the actual interval. A current sample cannot establish a historical peak.

| Resource | Quantify |
| --- | --- |
| CPU | Logical CPUs, busy cores or percent of node capacity, load and I/O wait. Identify the denominator when comparing pod and host CPU. |
| RAM and swap | Total and minimum available RAM, swap occupancy and swap-in/out rates, memory pressure or OOM evidence if exposed. Occupied swap alone does not establish current paging. |
| Storage | Total, used and available GiB per relevant filesystem from `disk-usage`. Read/write throughput and latency per backing device. Derive mean read latency in ms as 1000 × change in read seconds / completed reads over the same interval. Zero completions give no latency estimate. |
| Network | Receive/transmit rates and drops/errors on relevant interfaces. Exclude duplicate bridge, virtual and physical observations when reporting totals. |

## Attribute usage

Start with every module placed on the target, including stopped and core modules. Use `module-containers` to map container names and state to an instance. A repeated name such as `mariadb` needs its node and module ID. Report owned containers for the selected NethVoice instance separately.

When exposed, use `ns8_container_cpu_seconds_total` (sum rates over CPU modes to get cores), `ns8_container_memory_usage_bytes` and `ns8_container_blkio_bytes_total` (rate by operation). Select the discovered node label and group by module and container. Keep observed `core` and `unknown` ownership buckets even if they have no installed-module row. The collector reads the container payload cgroup every minute. Check coverage and collector freshness before interpreting a flat line. [NS8 container metrics](https://nethserver.github.io/ns8-core/core/container_metrics/)

Where series are absent, look for a dedicated runtime/statistics tool in the current Pointer catalog. As a fallback use short, read-only `run-command` calls through Pointer. Find the inventoried container's running identity and payload cgroup using Podman in its owning context (`runagent -m <module>` for rootless, root Podman for rootful). Use the payload cgroup rather than the unit supervising it. Follow Pointer's review rules for refused reads.

- **CPU.** For cgroup v2 read cumulative `usage_usec` from `cpu.stat` twice, recording each observation time. Divide the delta by elapsed microseconds to get mean busy cores over the interval. Discard pairs that cross a restart, cgroup replacement or counter reset. The first `podman stats --no-stream` percentage and process lifetime CPU percentages are unsuitable for interval rates.
- **Block I/O.** Verify that the payload cgroup exposes readable `io.stat` counters for the devices being reported. For the same running container, compare `rbytes` and `wbytes` at both timestamps and divide by elapsed seconds. Report a zero rate only from unchanged valid counters. Missing accounting (including an undelegated controller), a counter reset or an unverified zero from Podman means the rate is unavailable.
- **Memory.** Use a timestamped `memory.current` sample or a verified current runtime gauge. Leave missing metrics unavailable.

[Linux cgroup v2 accounting](https://docs.kernel.org/admin-guide/cgroup-v2.html) · [Podman first-sample behavior](https://github.com/containers/podman/blob/v5.4.2/libpod/stats_common.go#L32-L36)

For module footprint use `ns8_module_total_bytes`, with volume detail by module and volume when available. Check `ns8_volume_collector_last_success_timestamp_seconds` and `ns8_volume_collector_skipped_modules`; a daily or partial collection can be scraped repeatedly after its original measurement. Date the footprint separately. Keep shared rootful image storage under core. If only named volumes can be measured, label the result as partial. Cross-module hardlinks can make a sum exceed physical usage. [NS8 volume metrics](https://nethserver.github.io/ns8-core/core/volume_metrics/)

Sum only disjoint cgroups or containers with the same definitions and timestamps. Display container detail underneath its parent total. If the host and module definitions differ (e.g. available RAM vs cgroup memory), leave the shared/unattributed remainder unquantified.

## Report

Lead with the constrained resource, its busy interval and the affected workload, or state that the evidence shows adequate capacity. Give a short host summary, then a table with **module ID, version, state, CPU, memory, owned storage, read/write I/O and evidence window**. Include units and distinguish measured zero, stopped, and unavailable. Add the selected instance's container rows, including MariaDB. Identify any missing source and the least expensive observation that would resolve it. For advice, carry forward comparable workload and latency measurements as well as pressure.

The NS8 stack documents node-level metrics. Discover module-level coverage on the installation. [NS8 metrics and alerts](https://docs.nethserver.org/projects/ns8/en/latest/metrics.html)
