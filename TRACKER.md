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
| [`26.1.7.1`](https://github.com/pi0n00r/genasis/releases/tag/26.1.7.1) | Current Community edition | Source and installer release |
| [`26.2.10.1`](https://github.com/pi0n00r/genasis/releases/tag/26.2.10.1) | Historical Planet Forbidden release with the geNASis app catalog | Superseded; see [ACL erratum](https://github.com/pi0n00r/genasis/issues/20) |
| [`26.3`](https://github.com/pi0n00r/genasis/releases/tag/26.3) | Planet Forbidden: native NFSv4 ACLs, Backblaze B2 Cloud Backups and service-startup correction | Released; installer and updater verified in delivery staging |

## Current release

[26.3 Golden Gate](https://github.com/pi0n00r/genasis/releases/tag/26.3) is the current Planet Forbidden source release. Its ISO and updater have been built and independently verified in the private delivery staging area. The release notes give the exact filenames, byte counts and SHA-256 values. Installer and updater availability is through [Transcend Spectrum](https://www.transcendspectrum.com/genasis-golden-gate/).

The selected recipe is [`83863fe56c4c9b7820d30344fb63955930f36a0d`](https://github.com/pi0n00r/truenas-scale-build/tree/83863fe56c4c9b7820d30344fb63955930f36a0d). Its final image audit classified all recorded findings with zero unresolved entries. Installed image, upgrade and Backblaze B2 acceptance remain separate release follow-up checks.

The parallel `nc/26-2-10-2-native-acl` recipe branch remains source-only.

## Versioning

26.1.x is the Community maintenance line. 26.2.x was the previous Planet Forbidden maintenance line. New capabilities begin with 26.3.
