<!--
AI-NOTICE:Schema-Version=0.1
AI-NOTICE:License=AGPL-3.0-or-later
AI-NOTICE:Project=geNASis
AI-NOTICE:Repository=https://github.com/pi0n00r/genasis
-->

# Golden Gate 26.2.8 — Planet Forbidden

Available through [Transcend Spectrum](https://www.transcendspectrum.com/genasis-golden-gate/).

## FTP startup correction

Load ProFTPD's required `mod_xfer` module before the transfer directives in the
generated configuration. This fixes the 26.2.7 startup failure reporting
`TimeoutNoTransfer` as an unknown directive. The existing transfer settings
are retained. This is the only runtime change from 26.2.7.

No pool feature flags are automatically enabled by this update. Existing
supporter and Planet Forbidden receipts remain valid.

## Distribution

The official Planet Forbidden installer is delivered through Transcend Spectrum.
Its complete Corresponding Source, build/install scripts, licences and notices
are provided at no additional charge. This source package contains the complete
26.2.7 source base and exact replacement sources for 26.2.8, with reconstruction
instructions and manifests. Component licences and recipients' redistribution
rights remain unchanged.

ISO: `genasis-planetforbidden-goldengate-26.2.8.iso`, 2,257,233,920 bytes.
SHA-256: `6e001fe56f4b24e4e0f3b0f121d661d87d8155e6d8fbf515bcb0d79c11e6c245`.

Update SHA-256: `2d9d035e3d3f10e6f1af67462334bf27cae6d29d7ef7d41c2187b8e45a04298b`.

[Corresponding Source](https://licensing.transcendspectrum.com/source/0ddcdeaf7669496e2ff585016cddf7329b22aba6b83e7f4d8d97a73bad8ae2a1/genasis-26.2.8-corresponding-source-buyer.tar.zst),
3,426,658,443 bytes; SHA-256:
`0ddcdeaf7669496e2ff585016cddf7329b22aba6b83e7f4d8d97a73bad8ae2a1`.

Selected source: `84ca26a2157d9115fc8d65bdd51eaba3807b45c8`;
recipe: `43855bf006a7c1af65504c3b026fee202b11c9ea`;
middleware: `72f65b20632bc6bf2ca2e8670c83df78e066381c`.

geNASis is independent of iXsystems and the official TrueNAS project.
