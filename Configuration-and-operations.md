[Wiki home](https://github.com/ckcameron/kagi-object-store/wiki)

## Prepare the plan and nodes

1. Run `kagi-config` against the intended topology. The planner requires at least six servers and six disks per server. Review failure-domain assignments, protection policy, and slot ranges before configuring the cluster.
2. Mount devices at the planned paths. Prefer stable `/dev/disk/by-id` or multipath identifiers for `device_path`. Admission checks the configured device characteristics before placement can use it.
3. Start with the [annotated node YAML](https://github.com/ckcameron/kagi-object-store/blob/main/examples/node-v6.example.yaml). Set each node's ID, endpoints, peer topology, state paths, TLS material, and credentials for that node. Keep cluster admission secrets and private signing keys out of the repository.
4. Use the [installation manual](https://github.com/ckcameron/kagi-object-store/blob/main/docs/man/kagi-install.1) for bootstrap and systemd setup. Review the generated node configuration and complete the topology before starting the distributed service. Use the [node manual](https://github.com/ckcameron/kagi-object-store/blob/main/docs/man/kagi-cluster-host.1) for administrative commands.

## Add capacity and run maintenance

The leader validates capacity changes and commits a new placement epoch. Rebalance moves data in the background and updates manifests before releasing old locations. Use stable device identifiers and verify free space and health before expanding.

Configure windows and CPU, network, memory, and concurrency limits for scrub, proactive rebalance, garbage collection, and snapshot archival. Foreground requests take priority. Urgent durability repair can run outside ordinary maintenance windows.

## Console and health

The browser console uses its own user database and sessions. It presents health, telemetry, logs, and administrative views subject to the user's role. Use HTTPS and keep the API on a trusted network. When diagnosing a node, check its Raft role, peer reachability, device admission state, and recent recovery events before making changes.

See the [operator guide](https://github.com/ckcameron/kagi-object-store/blob/main/docs/OPERATIONS.md), [configuration reference](https://github.com/ckcameron/kagi-object-store/blob/main/docs/CONFIGURATION.md), and [web console guide](https://github.com/ckcameron/kagi-object-store/blob/main/docs/WEB-CONSOLE.md) for settings and commands.
