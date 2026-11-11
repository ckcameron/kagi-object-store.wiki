[Wiki home](https://github.com/ckcameron/kagi-object-store/wiki)

## Object, namespace, and block interfaces

Kagi stores immutable object versions and exposes a namespace with ACL evaluation. Sparse virtual volumes map logical ranges onto object extents. The block layer persists reservation state in Raft. Guest SCSI persistent-reservation commands require a SCSI frontend that forwards them to Kagi. NBD carries block I/O and an initiator identity but has no SCSI CDB passthrough.

The optional [S3 listener](https://github.com/ckcameron/kagi-object-store/blob/main/docs/S3.md) accepts SigV4-authenticated path-style requests for core bucket, object, listing, and multipart operations. It uses configured identities and bucket allowlists. Send requests to the current leader, and check the documented operation and size limits before choosing a client. The listener is experimental and does not implement full AWS S3 or IAM.

## VM lab

The [lab script](https://github.com/ckcameron/kagi-object-store/blob/main/deploy/vm/deploy-kagi-lab.sh) provisions eight Ubuntu 24.04 libvirt guests on two separate NAT networks. Each guest has six virtual NVMe data disks by default. Use a KVM host with libvirt, UEFI firmware, and a matching SSH keypair.

```sh
bash deploy/vm/deploy-kagi-lab.sh --ssh-key ~/.ssh/id_ed25519.pub
virsh list --all
ssh kagi@10.1.0.11
```

The script preserves existing guests and networks. Check an existing network's DHCP reservations before reusing it. This lab provisions VMs and disks. Configure the storage nodes inside the guests using the [operator guide](https://github.com/ckcameron/kagi-object-store/blob/main/docs/OPERATIONS.md).

## Kubernetes CSI

Build the image from the repository root and make it available to the cluster.

```sh
docker build -f deploy/kubernetes/csi/Dockerfile -t kagi-csi:dev .
```

Set the image and administrator-controlled `KAGI_API_ENDPOINT` in the deployment manifest. Apply the manifests in the [deployment guide](https://github.com/ckcameron/kagi-object-store/blob/main/deploy/kubernetes/csi/README.md). The controller uses Kagi reservations to fence writes to one node. The privileged node plugin attaches a loopback NBD device and publishes either a raw block device or ext4. Use `ReadWriteOnce`. The example StorageClass retains volumes, and online expansion is unavailable.

See the [volume and hypervisor manuals](https://github.com/ckcameron/kagi-object-store/blob/main/docs/man/README.md) for local attachment, QEMU/libvirt, and external transport integration.
