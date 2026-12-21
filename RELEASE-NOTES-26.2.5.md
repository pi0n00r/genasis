<!--
AI-NOTICE:Schema-Version=0.1
AI-NOTICE:License=AGPL-3.0-or-later
AI-NOTICE:Project=geNASis
AI-NOTICE:Repository=https://github.com/pi0n00r/genasis
-->

# Golden Gate 26.2.5 — Planet Forbidden

**26.2.5 installer release in preparation — provisional release notes.** The current paid release is 26.2.4,
available through [Transcend Spectrum](https://www.transcendspectrum.com/genasis-golden-gate/).

## Planned maintenance changes

- Correct inherited vendor wording in Update confirmation helptext and translations,
  including the “both TrueNAS Controllers” wording shipped in 26.2.4.
- Correct the first-boot NVMe Base NQN default and the error when saving it
  while an NVMe target port is active. These fixes are undergoing image checks.
- Remove inherited TrueCommand wording from the toolbar and generated search index.
- Review all selected-source and shipped-image files for inherited TrueNAS and
  iXsystems references. Replace inappropriate interface branding while preserving
  legally required copyright, licence and attribution notices.

These describe the intended correction, not a claim that the audit or replacement
image is complete. The final change list will reflect the accepted build.

## Distribution

Planet Forbidden installer images are delivered through Transcend Spectrum,
not as public GitHub ISO assets. The matching Corresponding Source, build/install
instructions, licences and notices accompany the release at no additional charge.
Existing receipts and entitlements remain valid.

The final source revision, ISO/update filenames and SHA-256 checksums, and matching
Corresponding Source download will be added after the 26.2.5 build and release
checks finish. This public notes page does not announce an accepted 26.2.5 installer or update.
The existing tag is not a final image-source pin; use the exact source revision
recorded with the accepted artifacts when they become available.

## Recent versions

- **26.2.4:** Current paid release; residual interface/translation branding is the
  known issue addressed by this planned update.
- **26.2.3:** Fixed the blank System > Shell terminal. Its installer image was
  withdrawn and superseded; the historical source tag remains available.
- **26.1.6:** Current free Community release and final planned 26.1.x release.
  Published images remain immutable; a newly discovered serious security exploit
  may warrant a separately numbered emergency release.
  Download it from the [Community release](https://github.com/pi0n00r/genasis/releases/tag/26.1.6).

geNASis is independent of iXsystems and the official TrueNAS project.
