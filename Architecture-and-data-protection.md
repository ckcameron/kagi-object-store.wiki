[Wiki home](https://github.com/ckcameron/kagi-object-store/wiki)

## Placement and metadata

The topology is a site, rack, host, and disk hierarchy with separate network domains. A multihomed host remains reachable in the planner while any configured path remains available. The planner divides the 64-bit keyspace into slots and uses capacity-weighted rendezvous hashing to assign disk ownership. The generated plan records the selected salt, slot ranges, and mount layout. Keep disk identities stable between planning and deployment.

Raft is authoritative for object metadata, cluster membership, and persistent reservations. A foreground mutation acknowledges after its metadata crosses the commit and apply boundary. During rebalance, the runtime writes replacement fragments, commits updated placement metadata, and then removes superseded copies.

## Protection and repair

| Scheme | Runtime role |
| --- | --- |
| Replication | Full copies with a configured write quorum. |
| Reed–Solomon | General-purpose erasure coding. |
| CLAY | Default erasure-code family for new objects. Exact repair reads selected subchunks. |
| Product-matrix MSR | Exact repair uses a projection computed by each selected helper. |
| LRC v1 | CPU codec for supported local-repair geometries. The planner models a broader family. |

The runtime persists the codec parameters needed to read existing objects. Exact repair verifies the replacement checksum before changing placement. Multiple unavailable CLAY or MSR chunks use full reconstruction when enough fragments remain. Optional acceleration uses the same persisted format and can fall back to CPU.

## Retention and snapshots

Immutable object versions support retention and holds. A snapshot initially pins historical versions. It can materialize independent copies as the retained delta grows, with progress recorded in Raft. Garbage collection observes the configured grace period, retention, and snapshot references before deleting eligible data.

See [architecture](https://github.com/ckcameron/kagi-object-store/blob/main/docs/ARCHITECTURE.md), [runtime LRC](https://github.com/ckcameron/kagi-object-store/blob/main/docs/LRC.md), and [acceleration](https://github.com/ckcameron/kagi-object-store/blob/main/docs/ACCELERATION.md) for the implementation details.
