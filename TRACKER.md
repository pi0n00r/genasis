<!--
AI-NOTICE:Schema-Version=0.1
AI-NOTICE:Copyright-Holder=Transcend Spectrum Inc.
AI-NOTICE:License=AGPL-3.0-or-later
AI-NOTICE:Project=geNASis
AI-NOTICE:Repository=https://github.com/pi0n00r/genasis
-->

# geNASis release tracker

| Release | Scope | Status |
| --- | --- | --- |
| [`26.0.0`](https://github.com/pi0n00r/genasis/releases/tag/26.0.0) | 25.04.2.6 source without the legacy NVIDIA extension | Experimental source release |
| [`26.0.1`](https://github.com/pi0n00r/genasis/releases/tag/26.0.1) | NVIDIA 580.173.02 open module build path | Experimental source release |
| [`26.0.2`](https://github.com/pi0n00r/genasis/releases/tag/26.0.2) | First installer; Linux 6.12.113, OpenZFS 2.3.9, Kubernetes migration cleanup | Source release; installer asset withdrawn |
| [`26.1.0`](https://github.com/pi0n00r/genasis/releases/tag/26.1.0) | Community edition; Debian 13 operating-system base, NFS over RDMA | Source release; installer asset withdrawn |
| [`26.1.1`](https://github.com/pi0n00r/genasis/releases/tag/26.1.1) | Golden Gate bug fixes | Source and installer release; see ACL erratum |
| [`26.1.2`](https://github.com/pi0n00r/genasis/releases/tag/26.1.2) | Corrected Nextcloud rsync ACL handling | Current Community source and installer release |
| `26.2.0` | <em>Planet Forbidden</em> Edition; OpenZFS 2.4.5; carries forward the 26.1 baseline. The [edition comparison](README.md#edition-comparison) identifies capabilities included or absent. | In development; no installer published |

## Versioning

The 26.1.x and 26.2.x lines receive bug fixes only. Each bug-fix release advances the patch number. New capabilities begin with 26.3.0.

## Parked for 26.3

- **First provider: Backblaze B2 Cloud Backup.** Add B2 through the existing S3-compatible Cloud Backup path, keeping Cloud Backup Tasks separate from Cloud Sync Tasks. This is feature work, not a 26.2.x patch. Use existing NAS Cloud Sync tasks and PVE rclone remotes as configuration references, not as a request to modify or migrate live jobs.
- **Configuration boundary:** Existing sync tasks demonstrate B2 credentials, push/copy/sync modes, scheduling, chunk size, fast-list, and encryption choices. Existing PVE rclone remotes use the native B2 backend and `hard_delete=true`. These are not Cloud Backup repositories. Verify the B2 S3 endpoint, region, and appropriately scoped application-key permissions independently; use a distinct repository prefix, and do not inherit rclone deletion behavior as backup retention policy or copy credentials into source, tests, logs, or release artifacts.
- **Provider guidance and acceptance:** Follow [Backblaze's TrueNAS B2 integration guide](https://www.backblaze.com/docs/cloud-storage-integrate-truenas-with-backblaze-b2) for bucket privacy, application-key scope, credential verification, task scheduling, chunk/fast-list tradeoffs, and optional encryption. Its documented Cloud Sync workflow is reference material, not proof of Cloud Backup compatibility. Qualify a disposable B2 repository with backup, list, restore, retention, and failure/retry tests before enabling any production task.
- **Source-only B2 checkpoint:** Middleware `2499fa1f46867c342b9115ec7e558571d7e7cabc` and WebUI `bbed7dbb2783c3eb89776c479dba260b7db0fe62` are committed on their `nc/26-3-source` branches. The 26.3 build recipe is not repinned; package, ISO, live B2 and production acceptance remain pending.
- **Later consideration: Cloudflare R2.** Do not schedule R2 as part of the first provider; its configuration and operation have not been established on this fleet.
