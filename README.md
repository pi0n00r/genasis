<!--
AI-NOTICE:Schema-Version=0.1
AI-NOTICE:License=AGPL-3.0-or-later
AI-NOTICE:Project=geNASis
AI-NOTICE:Repository=https://github.com/pi0n00r/genasis
-->

# geNASis

**An independent storage appliance project.**

Golden Gate uses TrueNAS Community Edition 25.04.2.6 as its primary source
baseline, with selected newer components and geNASis changes. It carries forward
management capabilities while keeping source and build inputs under independent
control. **Golden Gate 26.1.6 is the current Community release.**

[![Release](https://img.shields.io/badge/release-26.1.6-blue)](https://github.com/pi0n00r/genasis/releases/tag/26.1.6)

[Status](#golden-gate-status) | [Edition comparison](#edition-comparison) | [Components](#components) | [Quick start](#quick-start) | [Nextcloud integration](#nextcloud-integration) | [License](#license)

geNASis is not affiliated with, endorsed by, or supported by iXsystems or the
official TrueNAS project. References to TrueNAS identify source provenance.
Required upstream copyright and licence notices are retained. See the
26.2.4 known issue below for the current Planet Forbidden installer.

This repository connects the build recipe with the source components needed to
assemble Golden Gate. The container recipes are included as a separate,
optional component. Each component keeps its own upstream history and license.

## Golden Gate status

| Item | Current state |
| --- | --- |
| Community release | [`26.1.6` Golden Gate](https://github.com/pi0n00r/genasis/releases/tag/26.1.6), installer and source |
| Planet Forbidden installer | **26.2.4**; see [Transcend Spectrum](https://www.transcendspectrum.com/genasis-golden-gate/) for availability |
| Planet Forbidden source | [**26.2.5**](https://github.com/pi0n00r/genasis/releases/tag/26.2.5) is source only; no installer was published for that version |
| Next Planet Forbidden installer | **26.2.7** is being prepared; see the [draft release notes](RELEASE-NOTES-26.2.7.md) |
| Primary source baseline | TrueNAS Community Edition 25.04.2.6, with selected newer components |
| Community kernel and storage | Linux 6.12.113 and OpenZFS 2.3.9 |
| Planet Forbidden kernel and storage | Linux 6.12.113 and OpenZFS 2.4.5 |

Golden Gate 26.1.6 includes the Kubernetes migration cleanup, OpenZFS
2.3.9, NVIDIA's 580.173.02 open kernel module build path, and a Debian 13
base. This maintenance release includes the System > Shell repair, corrected
interface branding, and Incus appliance identity. It is the **final planned
26.1.x release**; a newly discovered serious security exploit may warrant a
separately numbered emergency release. Published release images remain immutable.

*Planet Forbidden* 26.2.4 is available through
[Transcend Spectrum](https://www.transcendspectrum.com/genasis-golden-gate/)
for CAD 349 plus applicable tax. Its matching Corresponding Source, build
instructions, licences and notices are provided at no additional charge.
Paid installer images are delivered separately from GitHub.

**26.2.4 known issue:** Update confirmation help text and translations retain
inherited vendor wording, including “both TrueNAS Controllers”. The
[26.2.5 source release](https://github.com/pi0n00r/genasis/releases/tag/26.2.5)
contains initial corrections but no installer. The 26.2.7 installer is in
preparation; its [draft notes](RELEASE-NOTES-26.2.7.md) describe the intended
maintenance changes. Required upstream copyright and licence notices remain.

## Edition comparison

The baseline is **TrueNAS Community Edition 25.04.2.6**, the source on which
Golden Gate builds.

For a like-for-like comparison, the Community + HexOS column uses [HexOS
installed on TrueNAS Community 25.04.2.6](https://docs.hexos.com/blog/2026-11-24-truenas-app-catalog/).

For remote access to Golden Gate, choose a third-party option:

- [Tailscale](https://www.truenas.com/docs/solutions/remoteaccess/) has a
  TrueNAS catalog app and a [free Personal plan](https://tailscale.com/pricing/).
- [Headscale](https://headscale.net/stable/usage/getting-started/) lets you run
  your own control server for the Tailscale client. It requires a separate
  server and client configuration.
- [NetBird](https://docs.netbird.io/get-started/install/truenas) has a TrueNAS
  catalog app and a choice of managed or self-hosted control server. Follow
  its network-routing instructions to reach the NAS host from the app.
- [Pangolin](https://docs.pangolin.net/about/how-pangolin-works) provides
  browser access to selected services through a site connector, with managed
  or [self-hosted](https://docs.pangolin.net/about/pangolin-cloud-vs-self-hosted)
  control.

**Why try Golden Gate 26.1?** The free edition combines the familiar
25.04 certificate-authority workflow, Netdata-backed reporting, and an optional
Nextcloud install profile with a Debian 13 base.

The free Community edition should be more than sufficient as a complete,
unlimited and sovereign NAS solution: storage and snapshots, file sharing,
applications, and virtual machines, with no arbitrary feature gates and a
turnkey appliance for hosting Nextcloud.

Please consider being a [supporter](https://www.transcendspectrum.com/genasis-golden-gate/) for CAD 139 (~USD 99). The *Planet Forbidden*
column describes the production-ready advanced edition, available for a one-time
CAD 349 purchase (marketed as US$249) through the
[official geNASis page](https://www.transcendspectrum.com/genasis-golden-gate/).

| Capability | TrueNAS Community 25.04 | Community<br>+ HexOS | Golden Gate | Golden Gate<br>*Planet Forbidden* |
| --- | --- | --- | --- | --- |
| Operating-system base | Debian 12 | Debian 12 | Debian 13 | Debian 13 |
| OpenZFS | ✓ | ✓ | 2.3.9 | 2.4.5 |
| Linux kernel | ✓ | ✓ | 6.12.113 | 6.12.113 |
| Certificate authority | ✓ | ✓ | ✓ | ✓ |
| Netdata-backed reporting | ✓ | ✓ | ✓ | ✓ |
| SED command-line management | ✓ | ✓ | ✓ | ✓ |
| SED password settings in web interface[^sed-web] | ✗ | ✗ | ✓ | ✓ |
| Nextcloud-oriented install option | ✗ | ✗ | ✓ | ✓ |
| NFS over RDMA[^rdma-cards] | ✗ | ✗ | ✓ | ✓ |
| Fibre Channel | ✗ | ✗ | ✗ | ✓ |
| JBOF shelf management | ✗ | ✗ | ✗ | ✓ |
| NVMe over Fabrics (TCP/RDMA) | ✗ | ✗ | ✗ | ✓ |
| Remote access | Third-party [^truenas-connect] | US$29/year[^hexos-anywhere] | Free&nbsp;third&#8209;party<sup>*</sup> | Free&nbsp;third&#8209;party<sup>*</sup> |
| Price | Free | US$299 | Free | CAD 349 (marketed as US$249) |

[^sed-web]: Global SED password and ATA security-user settings, plus per-disk password and clear-password fields. Requires compatible self-encrypting drives; this does not imply support for every drive or all hardware-encryption operations.

[^rdma-cards]: Requires RDMA-capable adapters at both the NAS and client. Examples are NVIDIA [ConnectX-4 Lx EN](https://network.nvidia.com/sites/default/files/doc-2020/pb-connectx-4-lx-en-card.pdf) and [ConnectX-5 EN](https://network.nvidia.com/sites/default/files/doc-2020/pb-connectx-5-en-card.pdf) (RoCE). Match port type, speed, and cabling at both ends.

[^truenas-connect]: [TrueNAS Connect requires TrueNAS 25.10.1 or later](https://connect.truenas.com/docs/tutorial/getting-started/) and is unavailable on the 25.04 baseline shown here.

[^hexos-anywhere]: [HexOS Anywhere](https://docs.hexos.com/features/remote-access) is an optional US$29/year per-server add-on for Lifetime. It is included with HexOS annual plans.

\* Free third-party remote-access options include [NetBird](https://docs.netbird.io/get-started/install/truenas), [Tailscale](https://tailscale.com/pricing/), [Headscale](https://headscale.net/stable/usage/getting-started/), and [Pangolin](https://docs.pangolin.net/about/pangolin-cloud-vs-self-hosted). Free plans or self-hosted software are available; hosting and network costs may apply.

In the matrix, ✓ means included and ✗ means absent. Upstream's
[25.10 release notes](https://www.truenas.com/docs/scale/25.10/gettingstarted/scalereleasenotes/)
record the later removal of certificate-authority functionality; its
[25.04 SED documentation](https://www.truenas.com/docs/scale/25.04/scaleuireference/systemsettings/advancedsettingsscreen/)
distinguishes Community command-line access from Enterprise web controls.

## Components

| Component | Role |
| --- | --- |
| [Build recipe](https://github.com/pi0n00r/truenas-scale-build) | Records source revisions and assembles packages, updates, and an installer image. The git submodule records the selected build-recipe commit. |
| [Middleware](https://github.com/pi0n00r/truenas-middleware) | Storage and system services; its exact commit is pinned by the build recipe. |
| [WebUI](https://github.com/pi0n00r/truenas-webui) | Browser management interface; its exact commit is pinned by the build recipe. |
| [Installer](https://github.com/pi0n00r/truenas-installer) | Installation paths, including the optional Nextcloud setting; its exact commit is pinned by the build recipe. |
| [Container recipes](https://github.com/pi0n00r/containers) | Optional application recipes. This submodule is separate from the installer image. |

The build recipe's [fork source lock](https://github.com/pi0n00r/truenas-scale-build/blob/7bdecd0505645f1bb7a18558e53f2ae97bc18c80/conf/fork-source-lock.toml)
records modified component revisions. Its shipped source manifest and
revision check cover the other package sources. The two submodule commits in
this repository are the top-level checkpoint; changing either requires an
explicit commit here.

## Community contributions

**Community bug reports and pull requests are welcome, including fixes for
Golden Gate 26.1.x.** Help us reproduce a problem, improve documentation, or
contribute a focused fix.

- [Report a bug](https://github.com/pi0n00r/genasis/issues/new) with the exact
  release, relevant hardware, reproduction steps, and expected versus actual
  behaviour. Remove passwords, keys, and personal information from logs.
- Submit code fixes to the relevant [component repository](#components);
  documentation fixes for this repository can be submitted as
  [pull requests here](https://github.com/pi0n00r/genasis/compare). State the
  affected release and include the checks or tests used to verify the fix.
- If you are unsure where a fix belongs, open an issue here first.

**26.1.6 remains the final planned, immutable 26.1.x release.** Community fixes
may be reviewed and retained in source, and applied to 26.2 where relevant;
accepting a contribution does not promise another 26.1 maintenance image.
A newly discovered serious security exploit may warrant a separately numbered
emergency release. Published images will not be silently replaced.

## Quick start

Download both ISO parts and the checksum file from the [26.1.6 release](https://github.com/pi0n00r/genasis/releases/tag/26.1.6), then join and verify them:

```sh
cat genasis-goldengate-26.1.6.iso.part00 genasis-goldengate-26.1.6.iso.part01 > genasis-goldengate-26.1.6.iso
grep "  genasis-goldengate-26.1.6.iso$" genasis-goldengate-26.1.6-SHA256SUMS.txt | sha256sum -c -
```

For an existing installation, the same release provides a `.update` file and
its checksum. Save a configuration backup before upgrading.

The source build instructions follow.

The public ISO is the standard build. Supporters may request a CPU-optimized
build from a limited selection, subject to hardware compatibility.

Use a disposable Debian build VM. First read the
[build prerequisites](https://github.com/pi0n00r/truenas-scale-build/blob/7957a7cf287bf76bf9eb660815e9740ddeffef0d/README.md#build-environment), then:

```sh
git clone https://github.com/pi0n00r/genasis.git
cd genasis
git checkout 26.1.6
make checkout
make verify
```

`make checkout` fetches the recorded submodules and source revisions. `make
verify` checks that the submodules are at their recorded commits, then checks
the build recipe's fork payload and source revisions. Build commands and
resource requirements are documented in the
[build recipe](https://github.com/pi0n00r/truenas-scale-build/blob/7957a7cf287bf76bf9eb660815e9740ddeffef0d/README.md#build-environment). No pool feature upgrade
is part of this workflow.

## Nextcloud integration

Want an AI assistant that can work with your Nextcloud files, contacts,
calendars, tasks, notes, and Deck boards? [Bridgette](https://github.com/pi0n00r/bridgette-app)
adds the careful actions needed for jobs such as updating a contact without
losing its photo, completing one recurring task without changing the series,
or checking a whole folder instead of a short preview.

| Choose | Who it is for |
| --- | --- |
| [Bridgette App](https://apps.nextcloud.com/apps/bridgette) | Most people who already use Nextcloud Assistant. It runs inside Nextcloud; a separate, full MCP server is usually more than they need. |
| [Bridgette 1.12.x](https://github.com/pi0n00r/nextcloud-mcp-server/releases/tag/v1.12.21) | The **stable** standalone line for people who connect an assistant outside Nextcloud and prefer an established release. |
| [Bridgette 2.x](https://github.com/pi0n00r/nextcloud-mcp-server/releases/tag/v2.13.0) | The **current** standalone line for people who want its newer capabilities. |

The standalone lines offer **Personal Edition (PE)** for one person's account
and **Multi-user Edition (MU)** for a household or team where each person uses
their own account. MU in the current 2.x line is community supported.
Bridgette is a separate Nextcloud integration; this storage build does not
install it.

Golden Gate's **Optimize for Nextcloud** choice is for a fresh installation
whose user home folders are owned by Nextcloud. That ownership can stop SSH
key sign-in under the usual ownership checks. The choice relaxes those checks
and defaults to **No**. It is also available as `--nextcloud` for scripted
installation. Golden Gate's NFS defaults apply to every installation,
regardless of this choice.

## License

Project-authored files in this umbrella repository are
**AGPL-3.0-or-later**; the full text is in [LICENSE](LICENSE).

The components retain separate license scopes:

| Component | License scope |
| --- | --- |
| Build recipe | Inherited GPLv3 source remains GPLv3. Separately authored project files are AGPL-3.0-or-later; see its `LICENSES` directory and file notices. |
| Middleware | Inherited LGPLv3 terms and any separately marked iX terms remain in force. |
| WebUI | Inherited GPLv3 terms and applicable asset notices remain in force. |
| Installer | Inherited files keep their upstream notices. The project-authored Nextcloud profile and its test are AGPL-3.0-or-later. |
| Container recipes | No repository-wide license is asserted for inherited recipes. The separately authored upgrade-order Dockerfile is AGPL-3.0-or-later. Base images and bundled software keep their own licenses. |

These AGPL notices do not relicense inherited code, third-party assets, or
dependencies. Check each component's file notices before redistributing it.
