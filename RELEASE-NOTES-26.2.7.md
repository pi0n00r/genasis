<!--
AI-NOTICE:Schema-Version=0.1
AI-NOTICE:License=AGPL-3.0-or-later
AI-NOTICE:Project=geNASis
AI-NOTICE:Repository=https://github.com/pi0n00r/genasis
-->

# Golden Gate 26.2.7 — Planet Forbidden

**Superseded by [26.2.8](RELEASE-NOTES-26.2.8.md).** Existing 26.2.7 image identifiers remain unchanged.

## Known issue: FTP

FTP may fail to start because the generated ProFTPD configuration omits
`LoadModule mod_xfer.c`, leaving transfer directives such as
`TimeoutNoTransfer 300` unavailable. Adding the module load to a temporary
configuration passed the configuration check on a disposable installed system.
This is fixed in 26.2.8 by loading `mod_xfer` before the transfer directives.
FTP operation is not verified for 26.2.7; use 26.2.8 for the correction.

## Maintenance changes

- Correct remaining inherited product wording in the Update screen, interface
  translations, console menu, and other operator-facing surfaces. Preserve
  required upstream copyright, licence, and attribution notices.
- Correct the fresh-install administrator choice so the installer, console
  setup path, WebUI, and account service agree on `genasis_admin`. Existing
  `truenas_admin` accounts remain supported on upgrades.
- Correct the default NVMe Base NQN on first boot and the save behavior while
  an NVMe target port is active.
- Check the generated packages and assembled installer for the expected
  administrator identity and branding before release.

No new pool feature flags are enabled by this maintenance update.

## Distribution

The Planet Forbidden installer is delivered through Transcend Spectrum. Its matching Corresponding Source, build and installation scripts,
licences, and notices are provided at no additional charge. Existing supporter
and Planet Forbidden receipts remain valid.

ISO SHA-256: `8ebb8894637d5910961dcb52ca3de767690380e14e9082caeb81b6a159e3523c`.

[Corresponding Source](https://licensing.transcendspectrum.com/source/6bbc3bd1dbc3085ea879e6674c1092b49aba68e2be7b005018e3b6f53de27b79/genasis-26.2.7-corresponding-source-buyer.tar.zst),
SHA-256: `6bbc3bd1dbc3085ea879e6674c1092b49aba68e2be7b005018e3b6f53de27b79`.

## Recent versions

- **26.2.5:** [Source-only maintenance release][source-2625]; no installer
  was published.
- **26.2.4:** Previous Planet Forbidden installer. Its Update help text and
  translations retain inherited vendor wording.
- **26.1.6:** Current free [Community release][community-2616].

geNASis is independent of iXsystems and the official TrueNAS project.

[source-2625]: https://github.com/pi0n00r/genasis/releases/tag/26.2.5
[community-2616]: https://github.com/pi0n00r/genasis/releases/tag/26.1.6
