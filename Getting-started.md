[Wiki home](https://github.com/ckcameron/kagi-object-store/wiki)

## Build Kagi

Use stable Rust and a native C toolchain. Linux is the reference environment for block devices, systemd, and eBPF. The default build uses CPU paths and needs no GPU SDK.

```sh
git clone https://github.com/ckcameron/kagi-object-store.git
cd kagi-object-store
rustup component add rustfmt clippy
cargo build --locked --release
```

Run these commands from the checkout root. The release binaries are in `target/release/`. For CUDA, HIP/ROCm, OpenCL, and optional CPU libraries, see the [acceleration guide](https://github.com/ckcameron/kagi-object-store/blob/main/docs/ACCELERATION.md) for SDK requirements and runtime fallback behavior.

## Generate a topology plan

```sh
target/release/kagi-config --config examples/montecarlo-topology.yaml --output kagi.generated.yaml
```

Use `--wizard` for an interactive topology. Review `optimizer`, `policies`, and `keyspace.disks` in the result before provisioning. Keep a copy of the topology input and generated plan with the deployment configuration.

## Choose the command

| Command | Purpose |
| --- | --- |
| `kagi-config` | Topology wizard, durability simulation, and placement plan. |
| `kagi-cluster-host` | Distributed node and administration commands. |
| `kagi-host` | Host-local storage service for isolated use and validation. |
| `kagi-volume-nbd` | NBD frontend for a sparse Kagi volume. |
| `kagi-bench` | Performance measurements. |
| `kagi-run` | Opt-in scheduling wrapper. |

Use each command's `--help` and the [section 1 manuals](https://github.com/ckcameron/kagi-object-store/blob/main/docs/man/README.md) for arguments. Start with the [configuration guide](https://github.com/ckcameron/kagi-object-store/wiki/Configuration-and-operations) to bring up a cluster, or use the [VM lab](https://github.com/ckcameron/kagi-object-store/wiki/Storage-interfaces-and-deployment#vm-lab) to provision development guests.
