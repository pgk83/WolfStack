# Bug Reports & Feature Requests (Homelab Usage)

## 1. [Bug] WolfDisk S3 configuration TOML parsing fails with expected string map
**Description:**
When manually configuring the WolfDisk S3 gateway in `/etc/wolfdisk/config.toml`, if a bucket is specified as an array/table like `[s3.buckets.pool1]`, the `wolfdisk` service crashes with:
`invalid type: map, expected a string`

**Impact:**
It appears the configuration parser strictly expects a string key-value map for `s3.buckets` (e.g. `pool1 = "/path"`). While this works, the error handling could be improved, or the TOML schema could support table definitions which is a common practice for defining buckets.

---

## 2. [Feature] Support S3 and SSHFS protocols in WolfStack Gateway UI (v1.1)
**Description:**
For home usage and homelab setups, it is highly desirable to expose backend storage via S3 and SSHFS directly from the WolfStack Gateway UI (Shares tab).
Currently, the v1.0 Gateway Orchestrator only supports SMB and NFS (`Protocol::Smb`, `Protocol::Nfs`). While the `Source` enum in the source code contains stubs for `Sshfs` and `S3Rclone`, these features are not yet accessible or manageable through the graphical interface.

**Impact:**
Adding these protocols natively to the Gateway orchestrator would eliminate the need for manual configuration or third-party containers (like MinIO or SFTPGo) for basic object/remote storage sharing.

---

## 3. [Feature] Auto-discovery of K3s Traefik Ingresses in Domains / Edge UI
**Description:**
When applications are deployed to the K3s cluster and exposed via Traefik Ingresses (e.g. `nextcloud.local`), these domains do not automatically populate in the WolfStack "Domains / Edge" UI. 

**Impact:**
Since WolfStack is migrating towards K3s instead of standard Docker containers, it would greatly improve the user experience if the Edge Orchestrator could parse existing Kubernetes Ingress resources and display their associated URLs/labels on the dashboard, similar to how it handled Docker labels with WolfProxy.
