<!--
AI-NOTICE:Schema-Version=0.1
AI-NOTICE:License=AGPL-3.0-or-later
AI-NOTICE:Project=geNASis
AI-NOTICE:Repository=https://github.com/pi0n00r/genasis
-->

# Golden Gate 26.2.7 — Planet Forbidden

**Draft release notes.** The 26.2.7 installer is being prepared and is not yet
available. These notes will be finalized against the accepted image and its
matching Corresponding Source.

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

These are source changes in the current candidate, not a claim that an
installer has passed boot and upgrade checks. No new pool feature flags are
enabled by this maintenance update.

## Distribution

The Planet Forbidden installer is delivered through Transcend Spectrum when
available. Its matching Corresponding Source, build and installation scripts,
licences, and notices are provided at no additional charge. Existing supporter
and Planet Forbidden receipts remain valid.

The final ISO and update filenames, SHA-256 checksums, source revision, and
Corresponding Source download will be added after the accepted build.

## Recent versions

- **26.2.5:** [Source-only maintenance release][source-2625]; no installer
  was published.
- **26.2.4:** Most recent Planet Forbidden installer. Its Update help text and
  translations retain inherited vendor wording.
- **26.1.6:** Current free [Community release][community-2616].

geNASis is independent of iXsystems and the official TrueNAS project.

[source-2625]: https://github.com/pi0n00r/genasis/releases/tag/26.2.5
[community-2616]: https://github.com/pi0n00r/genasis/releases/tag/26.1.6
