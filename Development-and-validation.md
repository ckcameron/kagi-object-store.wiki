[Wiki home](https://github.com/ckcameron/kagi-object-store/wiki)

## Find the implementation

| Area | Entry point |
| --- | --- |
| Topology simulation and CLI | [src/main.rs](https://github.com/ckcameron/kagi-object-store/blob/main/src/main.rs) |
| Distributed node and API | [src/bin/kagi-cluster-host.rs](https://github.com/ckcameron/kagi-object-store/blob/main/src/bin/kagi-cluster-host.rs) |
| Placement, object versions, and fragment storage | [src/cluster.rs](https://github.com/ckcameron/kagi-object-store/blob/main/src/cluster.rs) |
| Metadata and membership | [src/raftmeta.rs](https://github.com/ckcameron/kagi-object-store/blob/main/src/raftmeta.rs) |
| Codecs and repair | [src/erasure.rs](https://github.com/ckcameron/kagi-object-store/blob/main/src/erasure.rs) |
| Block volumes and reservations | [src/block.rs](https://github.com/ckcameron/kagi-object-store/blob/main/src/block.rs) |
| Kubernetes CSI | [deploy/kubernetes/csi/main.go](https://github.com/ckcameron/kagi-object-store/blob/main/deploy/kubernetes/csi/main.go) |

See the [code map](https://github.com/ckcameron/kagi-object-store/blob/main/docs/CODEMAP.md) for subsystem boundaries and supporting modules.

## Run the checks

```sh
cargo fmt --all -- --check
cargo check --locked --all-targets
cargo test --locked --all-targets
cargo clippy --locked --all-targets -- -D warnings
```

`scripts/test-all` runs a broader host-dependent matrix. Use the [testing guide](https://github.com/ckcameron/kagi-object-store/blob/main/docs/TESTING.md) for coverage and feature lanes. The [Actions page](https://github.com/ckcameron/kagi-object-store/actions) shows the CI, security, SysML, and CSI runs for specific revisions.

Hardware, kernel, and privileged deployment tests have separate prerequisites. Record the actual backend used, hardware and toolchain, and command result. A successful compile or CPU fallback does not establish accelerator execution. See [hardware validation](https://github.com/ckcameron/kagi-object-store/blob/main/docs/HARDWARE-VALIDATION.md) and [security validation](https://github.com/ckcameron/kagi-object-store/blob/main/docs/SECURITY-VALIDATION.md).
