Kagi is an experimental distributed object store with a deterministic 64-bit keyspace, Raft-backed metadata, and object, filesystem namespace, and sparse block-volume interfaces. The repository also includes a topology planner, an operations console, and deployment tools for a KVM lab and Kubernetes CSI storage.

| Start here | What it covers |
| --- | --- |
| [Getting started](https://github.com/ckcameron/kagi-object-store/wiki/Getting-started) | Build Kagi, run the planner, and find the command manuals. |
| [Architecture and data protection](https://github.com/ckcameron/kagi-object-store/wiki/Architecture-and-data-protection) | Placement, metadata, codecs, repair, and snapshots. |
| [Configuration and operations](https://github.com/ckcameron/kagi-object-store/wiki/Configuration-and-operations) | Node configuration, admission, capacity, maintenance, and console access. |
| [Storage interfaces and deployment](https://github.com/ckcameron/kagi-object-store/wiki/Storage-interfaces-and-deployment) | Native storage, S3, NBD, the VM lab, and Kubernetes CSI. |
| [Security and identity](https://github.com/ckcameron/kagi-object-store/wiki/Security-and-identity) | Peer authentication, encryption keys, directory users, and enforcement boundaries. |
| [Planning and SysML](https://github.com/ckcameron/kagi-object-store/wiki/Planning-and-SysML) | Simulation, topology constraints, checkpointing, and model exchange. |
| [Development and validation](https://github.com/ckcameron/kagi-object-store/wiki/Development-and-validation) | Source map, tests, CI, and platform-specific validation. |

For exact flags and defaults, use the [command manuals](https://github.com/ckcameron/kagi-object-store/blob/main/docs/man/README.md), the [configuration reference](https://github.com/ckcameron/kagi-object-store/blob/main/docs/CONFIGURATION.md), and the example files at the revision you are running. The [README](https://github.com/ckcameron/kagi-object-store/blob/main/README.md) tracks the current source edition and implementation status.