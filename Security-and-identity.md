[Wiki home](https://github.com/ckcameron/kagi-object-store/wiki)

## Peer and client trust

Kagi signs internal request metadata with ML-DSA-87 and tracks session epochs, sequence windows, and replay state. Peer signing identities are separate from HTTP console sessions and S3 access keys. Configure TLS for networked deployments and keep admission tokens, signing material, console credentials, and S3 secrets scoped to the service that uses them.

Kagi's rustls provider prefers hybrid post-quantum key exchange where peers negotiate it. Certificate signatures and compatibility transports have their own security properties. See the [security notes](https://github.com/ckcameron/kagi-object-store/blob/main/docs/SECURITY.md) and [node TLS settings](https://github.com/ckcameron/kagi-object-store/blob/main/docs/CONFIGURATION.md) before choosing a trust model.

## Directory identities and policy

Directory users resolve through the host's NSS providers. Kagi uses the resolved UID, supplementary groups, and available AD SIDs in access checks. Host services remain responsible for LDAP binds or Kerberos authentication. The [directory guide](https://github.com/ckcameron/kagi-object-store/blob/main/docs/DIRECTORY-IDENTITY.md) explains provider setup and failure behavior.

Logical-object rules run in the Kagi runtime. The optional Linux eBPF LSM path applies configured inode policy at the kernel boundary. It needs the separate BPF build, a compatible target kernel, and privileged execution. Validate it on the actual target. Use the [security policy guide](https://github.com/ckcameron/kagi-object-store/blob/main/docs/SECURITY-POLICY.md) for the rule schema, audit commands, and authenticated monitoring.

## At-rest encryption and rotation

Object fragments use authenticated encryption. The active key generation applies to new writes, while retained generation roots keep older fragments readable. Before removing a key, account for every historical version, snapshot, replica, and backup that still depends on it. See the [rotation guide](https://github.com/ckcameron/kagi-object-store/blob/main/docs/AT-REST-ROTATION.md) for the transition procedure and key-retirement limits.
