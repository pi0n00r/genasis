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
control. **Golden Gate 26.1.7.1 is the current Community release.**

[![Community](https://img.shields.io/badge/Community-26.1.7.1-blue)](https://github.com/pi0n00r/genasis/releases/tag/26.1.7.1)
[![Planet Forbidden](https://img.shields.io/badge/Planet_Forbidden-26.3-blue)](https://github.com/pi0n00r/genasis/releases/tag/26.3)

[Status](#golden-gate-status) | [Edition comparison](#edition-comparison) | [Components](#components) | [Quick start](#quick-start) | [Nextcloud integration](#nextcloud-integration) | [License](#license)

geNASis is not affiliated with, endorsed by, or supported by iXsystems or the
official TrueNAS project. References to TrueNAS identify source provenance.
Required upstream copyright and licence notices are retained. See the
[26.3 release notes](https://github.com/pi0n00r/genasis/releases/tag/26.3) for the current
Planet Forbidden release.

This repository connects the build recipe with the source components needed to
assemble Golden Gate. The container recipes are included as a separate,
optional component. Each component keeps its own upstream history and license.

## Golden Gate status

| Item | Current state |
| --- | --- |
| Community release | [`26.1.7.1` Golden Gate](https://github.com/pi0n00r/genasis/releases/tag/26.1.7.1), installer and source |
| Planet Forbidden installer and updater | **[26.3 Golden Gate](https://github.com/pi0n00r/genasis/releases/tag/26.3)**; [Transcend Spectrum](https://www.transcendspectrum.com/genasis-golden-gate/) |
| geNASis Nextcloud 34 catalog package | **1.2.8**, Nextcloud **34.0.7**, in `stable/genasis-nextcloud34`; [published package and installation notes](https://github.com/pi0n00r/genasis-apps/releases/tag/genasis-nextcloud34-chart-1.2.8) |
| Primary source baseline | TrueNAS Community Edition 25.04.2.6, with selected newer components |
| Community kernel and storage | Linux 6.12.113 and OpenZFS 2.3.9 |
| Planet Forbidden kernel and storage | Linux 6.12.113 and OpenZFS 2.4.5 |

### 26.3.1 candidate CPU minimum

The 26.3.1 installer and updater are being built for **64-bit x86 processors
with at least the instruction features of an Intel Atom C3758**. Concrete
examples are a [TrueNAS Mini R with its C3758](https://www.truenas.com/truenas-mini/)
and an [11th-generation Intel Core i3-1115G4](https://www.intel.com/content/www/us/en/products/sku/208652/intel-core-i31115g4-processor-6m-cache-up-to-4-10-ghz/specifications.html)
(Tiger Lake). The i3 example is based on published CPU features; it has not
undergone appliance installation testing. A virtual machine must expose the
required processor features to its guest. **Do not infer compatibility from
"64-bit" or "x86-64-v2" alone.** This build does not require AVX2 or
x86-64-v3. The exact [compiler feature set](https://gcc.gnu.org/onlinedocs/gcc/x86-Options.html)
is documented with the build recipe.

This is the 26.3.1 candidate requirement; the published 26.3 download retains
its own release requirements until the replacement is qualified and published.

Golden Gate 26.1.7.1 is the **final planned 26.1.x release**; a newly discovered
serious security exploit may warrant a separately numbered emergency release.

For the *Planet Forbidden* 26.3 installer and updater, use
[Transcend Spectrum](https://www.transcendspectrum.com/genasis-golden-gate/).
Its matching Corresponding Source, build
instructions, licences and notices are provided at no additional charge.
Paid installer images are delivered separately from GitHub.

**NFSv4 ACL upgrade guidance:** Review the
[published ACL erratum](https://github.com/pi0n00r/genasis/issues/20).
Review its dataset-permission guidance before changing ACL settings. The
26.3 release combines native NFSv4 ACL restoration with Backblaze B2 support
in restic Cloud Backup. B2 is the first provider choice; Storj remains
available as the second. See the [release notes and upgrade guidance](https://github.com/pi0n00r/genasis/releases/tag/26.3)
and the [versioned 26.3 source](https://github.com/pi0n00r/genasis/tree/26.3).

## Edition comparison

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
Nextcloud-oriented installation profile.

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
| SED management through the command line | ✓ | ✓ | ✓ | ✓ |
| SED password configuration directly in the web interface[^sed-web] | ✗ | ✗ | ✓ | ✓ |
| Nextcloud-oriented install option | ✗ | ✗ | ✓ | ✓ |
| NFS over RDMA[^rdma-cards] | ✗ | ✗ | ✓ | ✓ |
| Fibre Channel | ✗ | ✗ | ✗ | ✓ |
| JBOF shelf management | ✗ | ✗ | ✗ | ✓ |
| NVMe over Fabrics (TCP/RDMA) | ✗ | ✗ | ✗ | ✓ |
| Remote access | Third-party [^truenas-connect] | US$29/year[^hexos-anywhere] | Free&nbsp;third&#8209;party<sup>*</sup> | Free&nbsp;third&#8209;party<sup>*</sup> |
| Price | Free | US$299 | Free | CAD 349 (marketed as US$249) |

[^sed-web]: Both geNASis editions expose global SED password and ATA security-user settings, plus per-disk password and clear-password fields. These controls are included in both the installer and the matching `.update` package: updating a compatible existing installation to geNASis provides the same web controls. The comparison is between software editions, not installation methods. On the TrueNAS Community 25.04 baseline, including when used with HexOS, command-line management remains available and web controls can appear when SED passwords are already configured. Requires compatible self-encrypting drives; available operations depend on the drive.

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

The 26.3 image build's [fork source lock](https://github.com/pi0n00r/truenas-scale-build/blob/f15853a65bb568d7d7462c5f5a246acb7afb3b79/conf/fork-source-lock.toml)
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

**26.1.7.1 remains the final planned Community release.** Community fixes
may be reviewed, retained in source and applied to maintained branches
where relevant.
A newly discovered serious security exploit may warrant a separately numbered
emergency release.

## Quick start

Download both ISO parts and the checksum file from the [26.1.7.1 release](https://github.com/pi0n00r/genasis/releases/tag/26.1.7.1), then join and verify them:

```sh
cat genasis-goldengate-26.1.7.1.iso.part00 genasis-goldengate-26.1.7.1.iso.part01 > genasis-goldengate-26.1.7.1.iso
grep "  genasis-goldengate-26.1.7.1.iso$" genasis-goldengate-26.1.7.1-SHA256SUMS.txt | sha256sum -c -
```

For an existing installation, the same release provides a `.update` file and
its checksum. Save a configuration backup before upgrading.

The source build instructions follow.

The published 26.3 release used the generic x86-64 build profile. The
26.3.1 candidate explicitly selects the CPU minimum above; other CPU-targeted
builds require their own artifact identity and hardware compatibility review.

Read the
[build prerequisites](https://github.com/pi0n00r/truenas-scale-build/blob/3910aa8d8e475ef163b3ca22f7bf12f191cf139c/README.md#build-environment), then:

```sh
git clone https://github.com/pi0n00r/genasis.git
cd genasis
git checkout 26.1.7.1
make checkout
make verify
```

`make checkout` fetches the recorded submodules and source revisions. `make
verify` checks that the submodules are at their recorded commits, then checks
the build recipe's fork payload and source revisions. Build commands and
resource requirements are documented in the
[build recipe](https://github.com/pi0n00r/truenas-scale-build/blob/3910aa8d8e475ef163b3ca22f7bf12f191cf139c/README.md#build-environment). No pool feature upgrade
is part of this workflow.

## Nextcloud integration

### Nextcloud 34 from the geNASis catalog

Planet Forbidden 26.3 includes the general geNASis app catalog, available
through the [apps.genasis.ca Git origin](https://apps.genasis.ca). In
**Apps > Discover**, select the **stable** train and find **geNASis Nextcloud
34**. Its package identity is `stable/genasis-nextcloud34`, distinct from
`stable/nextcloud`. [Chart 1.2.8](https://github.com/pi0n00r/genasis-apps/releases/tag/genasis-nextcloud34-chart-1.2.8)
packages Nextcloud 34.0.7 and provides the installation options and source.

The catalog's **Installed** badge identifies an installed catalog package;
the displayed **1.2.8** is its chart version. Use **Apps > Installed** to
check the running instance and available updates. Existing custom Nextcloud
installations use a backed-up, verified migration that preserves the app's
data, database, configuration, volumes and integration settings.

PHP-app provisioning and Context Agent registration remain separate
configuration steps described in the package release notes.

### Bridgette

Want an AI assistant that can work with your Nextcloud files, contacts,
calendars, tasks, notes, and Deck boards? [Bridgette](https://github.com/pi0n00r/bridgette)
adds the careful actions needed for jobs such as updating a contact without
losing its photo, completing one recurring task without changing the series,
or checking a whole folder instead of a short preview.

| Choose | Who it is for |
| --- | --- |
| [Bridgette App](https://apps.nextcloud.com/apps/bridgette) | Most people who already use Nextcloud Assistant. It runs inside Nextcloud; a separate, full MCP server is usually more than they need. |
| [Bridgette 1.12.x (v1.12.27 release)](https://github.com/pi0n00r/bridgette/releases/tag/v1.12.27) | The **stable** standalone line for people who connect an assistant outside Nextcloud and prefer an established release. |
| [Bridgette 2.x (v2.18.0 release)](https://github.com/pi0n00r/bridgette/releases/tag/v2.18.0) | The **current** standalone line for people who want its newer capabilities. |

The standalone lines offer **Personal Edition (PE)** for one person's account
and **Multi-user Edition (MU)** for a household or team where each person uses
their own account. MU in the current 2.x line is community supported.
Bridgette is a separate Nextcloud integration; this storage build does not
install it.

### Optimize for Nextcloud

Golden Gate's **Optimize for Nextcloud** choice is for a fresh installation
whose user home folders are owned by Nextcloud. That ownership can stop SSH
key sign-in under the usual ownership checks. The choice relaxes those checks
and defaults to **No**. It is also available as `--nextcloud` for scripted
installation. Golden Gate's NFS defaults apply to every installation,
regardless of this choice.

On eligible fresh Planet Forbidden installations, a dismissible
**Review Nextcloud 34 in Applications** notice opens the catalog so the
operator can review the package and choose to install it.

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
