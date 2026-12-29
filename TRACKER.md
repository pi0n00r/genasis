<!--
AI-NOTICE:Schema-Version=0.1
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
| [`26.1.2`](https://github.com/pi0n00r/genasis/releases/tag/26.1.2) | Corrected Nextcloud rsync ACL handling | Historical Community source and installer release |
| `26.2.0` | <em>Planet Forbidden</em> Edition; OpenZFS 2.4.5; carries forward the 26.1 baseline. The [edition comparison](README.md#edition-comparison) identifies capabilities included or absent. | In development; no installer published |

## Versioning

The 26.1.x and 26.2.x lines receive bug fixes only. Each bug-fix release advances the patch number. New capabilities begin with 26.3.

## 26.3 source and qualification

26.3 is the selected feature release: Backblaze B2 first in Cloud Backup,
Storj retained, safer restic dry runs, and restored native Linux NFSv4 ACLs.
The delivered 26.2.10.1 installer and updater remain available while the new
image completes qualification. See the [26.2 ACL erratum](https://github.com/pi0n00r/genasis/issues/20).

- Middleware: `fec792af1f391995888503689a0b41302122aa93`.
- WebUI: `b906cc4189f5cdf192b07241005e617327b6e124`.
- The recorded `scale-build` gitlink selects the integrated 26.3 recipe.
- Administrator-home packaging preserves private account ownership; source,
  package-archive and installed-image checks enforce the ownership and mode.
- B2 uses an existing private bucket, explicit S3 endpoint and distinct restic
  repository prefix. Existing Cloud Sync tasks retain their configuration.
- Qualification covers backup, restore, retention, provider switching, native
  ACL enforcement, installation and upgrade. The source checkpoints are not
  installed acceptance receipts.
- The parallel `nc/26-2-10-2-native-acl` recipe branch is source-only; all
  binary release work targets 26.3.

Cloudflare R2 remains a later provider consideration.
