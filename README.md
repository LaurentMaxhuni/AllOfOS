# AllOfOS

A curated operating-system hub focused on official download pages, install media, recovery paths, and practical notes for people who actually go hunting for OS images:

- normal users looking for a clean Windows or Linux install
- Linux nerds distro-hopping across desktop, server, rolling, and immutable systems
- homelab users building VMs, lab boxes, and bare-metal test rigs
- cybersecurity testers comparing pentest, privacy, and compartmentalized operating systems

This README was rewritten on `2026-03-27` and is intentionally built around official vendor or project pages instead of random mirrors.

## What This Repository Is

- A link hub for official OS media, or the closest official source available.
- A quick chooser for different use cases: daily driver, old hardware, server, cybersec, privacy, lab testing, virtualization.
- A practical reference for Windows ISO hunters, Linux distro explorers, and macOS installer seekers.

## What This Repository Is Not

- Not a piracy archive.
- Not a dump of shady "direct ISO" links from third-party file hosts.
- Not a mathematically complete list of every Linux respin ever made.

The Linux ecosystem has hundreds of active and historical distributions. This README aims to cover the mainstream families, important special-purpose projects, and the distros people most often browse for.

## Golden Rules Before Downloading Any OS

1. Prefer official project pages over reposted ISO mirrors.
2. Verify checksums and signatures when the project provides them.
3. Match the architecture before downloading: `x86_64/amd64`, `arm64/aarch64`, `i386`, `RISC-V`, etc.
4. Prefer torrents for large Linux images when the project recommends them.
5. Keep a Ventoy, Rufus, balenaEtcher, or `dd` workflow ready.
6. Understand licensing before installing Windows or macOS in labs or virtual machines.

## Best Picks By Persona

| Persona | Good Starting Choices | Why |
| --- | --- | --- |
| "I just want Linux that works" | Ubuntu LTS, Linux Mint, Fedora Workstation, Zorin OS | Easy installers, large communities, good hardware support |
| "I want to learn Linux properly" | Debian, Fedora, Arch Linux, openSUSE Tumbleweed | Strong docs, different philosophies, good learning value |
| "I want rolling release / cutting edge" | Arch Linux, EndeavourOS, openSUSE Tumbleweed, NixOS | New packages fast, strong enthusiast ecosystems |
| "I run servers and homelabs" | Debian, Ubuntu Server LTS, Rocky Linux, AlmaLinux, RHEL, Oracle Linux | Stable, documented, widely used in production and labs |
| "I test security tooling" | Kali Linux, Parrot Security, BlackArch, Qubes OS, Tails, Whonix | Pentest tooling, privacy focus, or strong compartmentalization |
| "I need something for older hardware" | Linux Mint Xfce, MX Linux, Debian netinst, Alpine Linux | Lightweight options with lower overhead |
| "I want modern immutable/atomic ideas" | Fedora Atomic desktops, NixOS, openSUSE Aeon/MicroOS, Ubuntu Core | Reproducibility, transactional updates, image-based workflows |
| "I want Windows install media fast" | Windows 11 download page, Windows 10 download page, Evaluation Center | Official Microsoft route for retail and enterprise testing |
| "I want macOS media" | App Store / full installer / Recovery / bootable installer | Apple usually does not distribute normal public macOS ISOs |

## Windows: Official ISO, Setup, and Evaluation Media

Microsoft rotates some direct links, so the safest bookmark is the product landing page, not a temporary ISO URL.

| OS | Official Source | Media Type | Notes |
| --- | --- | --- | --- |
| Windows 11 Home / Pro | [Microsoft Windows 11 Download](https://www.microsoft.com/software-download/windows11) | ISO, Installation Assistant, Media Creation Tool | Best public source for clean Windows 11 media. Current public release family is `24H2`, and Microsoft also exposes newer media as the page updates. |
| Windows 11 Enterprise / Enterprise LTSC Evaluation | [Microsoft Evaluation Center](https://www.microsoft.com/en-us/evalcenter/evaluate-windows-11-enterprise) | Enterprise evaluation ISO | Useful for IT labs, enterprise testing, and LTSC evaluation. Public evaluation messaging references Windows 11 Enterprise `24H2`. |
| Windows 10 Home / Pro | [Microsoft Windows 10 Download](https://www.microsoft.com/software-download/windows10) | ISO, Media Creation Tool | Windows 10 remains easy to download officially, but it reached end of support on `2025-10-14` for mainstream consumer editions. Good for older-device labs or compatibility testing. |
| Windows Server 2025 Evaluation | [Windows Server Evaluation Center](https://www.microsoft.com/en-us/evalcenter/evaluate-windows-server-2025) | ISO, VHD | Best official route for server lab builds without pulling from a subscription portal. |
| Windows Server 2022 / 2019 / 2016 Evaluation | [Microsoft Evaluation Center](https://www.microsoft.com/en-us/evalcenter/) | Evaluation ISO / VHD | Use the Evaluation Center catalog for older server lab media if still published. |
| Windows Insider Preview | [Windows Insider](https://www.microsoft.com/en-us/windowsinsider/) | Preview builds | Use for pre-release testing only. Requires account enrollment and accepts instability. |
| Enterprise / historical Microsoft media via subscriptions | [Visual Studio Subscriptions](https://my.visualstudio.com/downloads) | ISO catalog | Best source for many older Microsoft products if you have an eligible subscription. |
| Business-admin downloads | [Microsoft 365 Admin Center](https://admin.microsoft.com/) | Enterprise media and admin assets | Relevant when a business tenant exposes enterprise download rights. |

### Windows Notes That Matter

- Microsoft direct ISO links commonly expire after a limited window.
- Windows 11 pages may expose `ARM64` media paths in addition to `x64`.
- Enterprise, LTSC, and older releases are often easier to access through the Evaluation Center, Visual Studio subscriptions, or business portals than the public consumer pages.
- For legacy Windows 8.1 / 7 media, official support is over. Treat those installs as archival or compatibility-lab systems, not safe internet-facing endpoints.

## Apple / macOS: What You Can Actually Download

Apple is the hardest category if you are specifically hunting for "ISO" images.

### Important Reality Check

Apple usually does **not** publish macOS as a normal public ISO the way Microsoft and Linux projects publish ISOs.

Apple officially distributes macOS through:

- Software Update
- Mac App Store installers
- macOS Recovery
- bootable installer workflows created from an installer app
- some older web-downloadable packages or disk images
- restore / revive images for certain Apple Silicon workflows

### Official macOS Sources

| Need | Official Source | Notes |
| --- | --- | --- |
| Current and previous macOS installer methods | [How to download and install macOS](https://support.apple.com/102662) | Apple’s current support article for modern and previous macOS installer paths. |
| Reinstall from built-in recovery | [How to reinstall macOS](https://support.apple.com/102655) | Best path if the goal is restoring a Mac, not collecting an ISO. |
| Make bootable USB media | [Create a bootable installer for macOS](https://support.apple.com/101578) | Official command-line workflow using `createinstallmedia`. |
| Startup / recovery usage | [Use macOS Recovery on a Mac](https://support.apple.com/102518) | Recovery behavior varies by Intel vs Apple Silicon and by key combo / startup flow. |

### macOS Practical Notes

- If you want a bootable USB, Apple expects you to download the installer and create your own installer media.
- If you want an ISO for virtualization, you usually need to build or convert one yourself from Apple-provided installer assets, and you still need to respect Apple licensing.
- On Apple hardware, Recovery is the cleanest official reinstall path.
- For older versions, Apple’s support article above links to browser-downloadable installers where Apple still provides them.

## Linux: Major Distros and Official Download Pages

The list below is split by the way people actually shop for Linux:

- easy daily-driver desktop distros
- rolling / advanced distros
- enterprise / server distros
- security / privacy / research distros
- immutable / atomic or modern experimental platforms
- lightweight or specialized systems

### Daily Driver / Beginner-Friendly Linux

| Distro | Official Download | Best For | Notes |
| --- | --- | --- | --- |
| Ubuntu Desktop | [ubuntu.com/download/desktop](https://ubuntu.com/download/desktop) | New users, laptops, broad compatibility | One of the safest default picks. Large docs ecosystem, strong hardware support, easy dual booting. |
| Linux Mint | [linuxmint.com/download.php](https://linuxmint.com/download.php) | Windows migrants, stable desktop use | Cinnamon is the usual default, with Xfce and MATE variants for lighter preferences. |
| Fedora Workstation | [getfedora.org](https://getfedora.org/) | Clean modern desktop Linux | Strong GNOME integration, fast-moving but polished. A good bridge between beginner-friendly and power-user-friendly. |
| Zorin OS | [zorin.com/os](https://zorin.com/os/) | Windows/macOS switchers | Designed to feel familiar to non-Linux users. |
| elementary OS | [elementary.io](https://elementary.io/) | Users who want a Mac-like, curated desktop | Opinionated desktop UX with a strong design focus. |
| Pop!_OS | [system76.com/pop](https://system76.com/pop) | Creators, developers, NVIDIA users | Popular among laptop users and people who want a more tuned Ubuntu-derived desktop. |
| Debian Stable | [debian.org/distrib](https://www.debian.org/distrib/) | Stability-first desktops and servers | Excellent if you want boring, reliable Linux with a massive package base. |
| openSUSE Leap / Tumbleweed hub | [get.opensuse.org](https://get.opensuse.org/) | Users who want YaST, snapshots, or SUSE-style workflows | Leap focuses on stability; Tumbleweed is rolling release. |

### Linux Nerd / Rolling / DIY Picks

| Distro | Official Download | Best For | Notes |
| --- | --- | --- | --- |
| Arch Linux | [archlinux.org/download](https://archlinux.org/download/) | DIY users, wiki-driven learning | Minimal base install, excellent documentation, rolling release. |
| EndeavourOS | [endeavouros.com/latest-release](https://endeavouros.com/latest-release/) | Easier Arch-based install | Keeps close to Arch while removing much of the painful first-install friction. |
| Manjaro | [manjaro.org/download](https://manjaro.org/download/) | Easier access to Arch-style ecosystem | More guided than raw Arch, but with its own packaging cadence and policies. |
| NixOS | [nixos.org/download](https://nixos.org/download/) | Declarative systems, reproducible setups | Very different mental model; powerful for labs, dev boxes, and infrastructure-minded users. |
| Gentoo | [gentoo.org/downloads](https://www.gentoo.org/downloads/) | Source-based control, deep Linux learning | Great for learning internals, bad if you want fast setup. |
| Slackware | [slackware.com/getslack](https://www.slackware.com/getslack/) | Classic Unix-like simplicity | Old-school and respected, but more manual than mainstream desktop distros. |

### Server / Enterprise / Lab Linux

| Distro | Official Download | Best For | Notes |
| --- | --- | --- | --- |
| Ubuntu Server | [ubuntu.com/download/server](https://ubuntu.com/download/server) | General-purpose server, cloud, lab VMs | Common in cloud, home servers, and dev environments. |
| Debian Stable | [debian.org/distrib](https://www.debian.org/distrib/) | Stable servers and appliances | Minimal, reliable, and widely used in labs and self-hosting. |
| Red Hat Enterprise Linux | [RHEL download](https://www.redhat.com/en/technologies/linux-platforms/enterprise-linux/download) | Enterprise labs, vendor-certified stacks | Best if you need to mirror real enterprise environments. Access and licensing vary by program. |
| Rocky Linux | [rockylinux.org/download](https://rockylinux.org/download) | RHEL-compatible homelabs and servers | Popular community choice for RHEL-like deployments. |
| AlmaLinux | [almalinux.org/get-almalinux](https://almalinux.org/get-almalinux/) | RHEL-compatible production and lab use | Another major RHEL-compatible option. |
| Oracle Linux | [oracle.com/linux/downloads](https://www.oracle.com/linux/downloads/) | Oracle ecosystems, enterprise labs | Relevant if you test Oracle software stacks or UEK-specific behavior. |
| CentOS Stream | [centos.org/download](https://www.centos.org/download/) | Midstream RHEL ecosystem testing | Sits ahead of RHEL, useful if you want to watch where the platform is going. |
| Fedora Server | [getfedora.org](https://getfedora.org/) | Users who want newer packages on servers | Better for enthusiasts and labs than conservative production environments. |

### Cybersecurity / Privacy / Research Distros

| Distro | Official Download | Best For | Notes |
| --- | --- | --- | --- |
| Kali Linux | [kali.org/get-kali](https://www.kali.org/get-kali/) | Pentesting, offensive security labs | Rolling distro with full installer images, live ISOs, VMs, ARM builds, and NetHunter paths. |
| Parrot Security | [parrotsec.org/download](https://parrotsec.org/download/) | Pentesting plus general secure desktop use | Lighter general-purpose feel than Kali for some users. |
| BlackArch | [blackarch.org/downloads](https://blackarch.org/downloads.html) | Arch-based offensive security toolkit | Better suited to experienced Linux users comfortable with Arch-style workflows. |
| Tails | [tails.net](https://tails.net/) | Live privacy-focused sessions | Best known for amnesic live sessions and Tor-centric privacy workflows. |
| Whonix | [whonix.org](https://www.whonix.org/) | Strong anonymity workflows, usually in VMs | Often paired with Qubes or virtualization-based isolation. |
| Qubes OS | [qubes-os.org/downloads](https://www.qubes-os.org/downloads/) | Security through compartmentalization | A serious choice for isolation-heavy workflows; hardware compatibility matters a lot. |
| CAINE | [caine-live.net](https://www.caine-live.net/) | Digital forensics | Focused more on investigative workflows than general desktop use. |

### Immutable / Atomic / Image-Based Linux

| Distro / Edition | Official Download | Best For | Notes |
| --- | --- | --- | --- |
| Fedora Atomic Desktops | [fedoraproject.org/atomic-desktops](https://fedoraproject.org/atomic-desktops/) | Rollback-friendly desktops | Includes Silverblue, Kinoite, Sway Atomic, and other immutable Fedora desktop variants. |
| Fedora CoreOS | [fedoraproject.org/coreos](https://fedoraproject.org/coreos/) | Container hosts and clustered infra | Built for automated, update-driven infrastructure. |
| openSUSE Aeon / MicroOS family | [get.opensuse.org](https://get.opensuse.org/) | Transactional desktop or server use | Strong snapshots and rollback story in the openSUSE world. |
| NixOS | [nixos.org/download](https://nixos.org/download/) | Declarative systems | Not purely "immutable," but often considered in the same discussion because of reproducibility and rollback power. |
| Ubuntu Core | [ubuntu.com/core](https://ubuntu.com/core) | Appliance and IoT-style systems | Image-based Ubuntu variant designed differently from the classic desktop/server installer model. |

### Lightweight / Old Hardware / Minimal Linux

| Distro | Official Download | Best For | Notes |
| --- | --- | --- | --- |
| Linux Mint Xfce | [linuxmint.com/download.php](https://linuxmint.com/download.php) | Older PCs that still need a full desktop | A comfortable compromise between lightweight and friendly. |
| MX Linux | [mxlinux.org/download-links](https://mxlinux.org/download-links/) | Older hardware, stability, low fuss | Common recommendation for reviving aging PCs. |
| Alpine Linux | [alpinelinux.org/downloads](https://www.alpinelinux.org/downloads/) | Minimal installs, containers, routers, low-overhead systems | Tiny footprint, musl + BusyBox, very popular in container contexts. |
| Debian netinst | [debian.org/distrib](https://www.debian.org/distrib/) | Very lean custom installs | Great if you want to build a system from a small installer image. |
| antiX | [antixlinux.com/download](https://antixlinux.com/download/) | Very old hardware | One of the frequent recommendations for weak CPUs and small RAM budgets. |
| Tiny Core Linux | [tinycorelinux.net/downloads](http://tinycorelinux.net/downloads.html) | Ultra-small experiments and recovery boxes | Tiny footprint, niche but useful for extreme-lightweight scenarios. |

### More Notable Linux Distros Worth Knowing

These are worth browsing if you want a broader feel for the ecosystem:

| Distro | Official Site | Why People Try It |
| --- | --- | --- |
| Devuan | [devuan.org](https://www.devuan.org/) | Debian-derived, systemd-free preference |
| Void Linux | [voidlinux.org](https://voidlinux.org/) | Independent distro with runit |
| Solus | [getsol.us](https://getsol.us/) | Independent desktop-focused project |
| Puppy Linux | [puppylinux-woof-ce.github.io](https://puppylinux-woof-ce.github.io/) | Tiny live systems and old hardware revival |
| Nobara | [nobaraproject.org](https://nobaraproject.org/) | Gaming and desktop convenience layers on Fedora |
| Garuda Linux | [garudalinux.org](https://garudalinux.org/) | Arch-based desktop-heavy experience |
| Chimera Linux | [chimera-linux.org](https://chimera-linux.org/) | Independent, experimental design choices |

## BSD, Unix-Like, and Other Non-Linux OS Projects

If you are collecting operating systems rather than only Linux distros, these are important.

| OS | Official Source | Notes |
| --- | --- | --- |
| FreeBSD | [freebsd.org/where](https://www.freebsd.org/where/) | Major BSD used on servers, appliances, firewalls, storage systems, and labs. |
| OpenBSD | [openbsd.org/faq/faq4.html](https://www.openbsd.org/faq/faq4.html) | Security-first BSD with a strong reputation for conservative engineering. |
| NetBSD | [netbsd.org/releases](https://www.netbsd.org/releases/) | Famous for broad hardware portability. |
| GhostBSD | [ghostbsd.org/download](https://ghostbsd.org/download) | FreeBSD-based desktop-friendly distribution. |
| FreeDOS | [freedos.org/download](https://www.freedos.org/download/) | DOS-compatible system for retro hardware or nostalgia labs. |
| ReactOS | [reactos.org/download](https://reactos.org/download) | Open-source Windows-like OS project; interesting for experimentation, not production. |
| Haiku | [haiku-os.org/get-haiku](https://www.haiku-os.org/get-haiku/) | BeOS-inspired desktop OS with its own design identity. |
| OpenIndiana | [openindiana.org/downloads](https://www.openindiana.org/downloads/) | illumos-family Unix-like system. |

## Virtualization-Friendly Options

If your goal is testing lots of operating systems quickly, prefer projects that publish VM images, cloud images, or well-documented virtual install flows.

### Especially Good for VMs

- Windows evaluation media
- Ubuntu Server and Ubuntu Desktop
- Debian netinst and cloud images
- Fedora Workstation / Server / CoreOS
- openSUSE
- Kali prebuilt VMs
- Whonix
- Qubes OS if your hardware supports it and you know what you are doing
- FreeBSD

### Hypervisors People Commonly Use

- VirtualBox
- VMware Workstation / Fusion
- Hyper-V
- QEMU / KVM
- Proxmox VE
- UTM on macOS for some ARM workflows

## Verifying What You Download

Always verify integrity when the project publishes checksums or signatures.

### Common Verification Methods

- `SHA256` or `SHA512` checksums
- `GPG` / `PGP` signatures
- signed checksum manifests
- secure torrents from official project pages

### Basic Examples

#### Windows PowerShell SHA256

```powershell
Get-FileHash .\your-image.iso -Algorithm SHA256
```

#### Linux SHA256

```bash
sha256sum your-image.iso
```

#### Linux GPG Signature Check

```bash
gpg --verify image.iso.sig image.iso
```

If the project provides both a checksum and a detached signature, use both.

## USB Writing Tools

### Windows

- [Rufus](https://rufus.ie/)
- [Ventoy](https://www.ventoy.net/)
- [balenaEtcher](https://etcher.balena.io/)

### Linux / macOS

- `dd`
- [Ventoy](https://www.ventoy.net/)
- [balenaEtcher](https://etcher.balena.io/)
- distro-specific image writers when provided

## Fast Recommendations

If you only want the shortest possible answer:

- Best first Linux distro: `Linux Mint` or `Ubuntu LTS`
- Best "learn Linux properly" distro: `Debian`, `Fedora`, or `Arch`
- Best pentest distro: `Kali Linux`
- Best privacy live distro: `Tails`
- Best compartmentalized security OS: `Qubes OS`
- Best enterprise-like Linux lab distro: `Rocky Linux`, `AlmaLinux`, or `RHEL`
- Best low-RAM save-an-old-PC distro: `MX Linux`, `Mint Xfce`, or `antiX`
- Best official Windows route: Microsoft software-download and Evaluation Center pages
- Best official macOS route: Apple installer + Recovery, not random "macOS ISO" reposts

## Known Reality Checks

- There is no sane public list of "every single Linux distro ISO" that stays complete for long.
- Many Linux projects publish mirrors, torrents, netinst media, cloud images, containers, and live builds separately.
- Microsoft often separates consumer, enterprise, evaluation, insider, and subscription media.
- Apple media is the least ISO-like of the big three ecosystems.
- Unsupported operating systems belong in isolated labs, not on exposed production machines.

## Contributing

Contributions should make the repository more useful, more accurate, or easier to browse.

### Good Contributions

- add missing official download pages for major operating systems or notable distro families
- fix broken or outdated links
- add architecture notes such as `x64`, `arm64`, `RISC-V`, or `i386`
- add separate pages for `windows`, `macos`, `linux`, `bsd`, or `legacy`
- add checksum, signature, recovery, or virtualization guidance
- improve wording for clarity without turning the README into marketing copy

### What To Avoid

- unofficial mirrors unless a project explicitly documents them as official mirrors
- piracy links, leaked media, rehosts, or activation bypass material
- random SEO pages pretending to host ISOs
- distro spam where ten tiny respins get more space than major families
- adding historical or unsupported systems without clearly labeling them

### Contribution Rules

1. Prefer official vendor or project pages as the primary link target.
2. If a project uses mirrors, torrents, or image catalogs, link the project landing page first.
3. Keep descriptions short and useful.
4. Separate current, legacy, preview, and evaluation media clearly.
5. If support status matters, include it.
6. If a link requires an account, subscription, or special program, say so.
7. Do not replace an official page with a direct download URL that is likely to expire.

### Suggested Entry Format

If you add a new operating system entry, keep it consistent with the rest of the file:

```md
| OS / Distro | Official Download | Best For | Notes |
| --- | --- | --- | --- |
| Example OS | [example.org/download](https://example.org/download) | Testing, desktop, server | Mention support status, media type, account requirements, or architecture notes. |
```

### AI-Assisted Contributions

Using AI is allowed for research assistance, wording cleanup, table formatting, and draft generation.

If you use AI:

- verify every link yourself before submitting
- verify factual claims, release status, and support status yourself
- do not let AI invent unofficial mirrors, fake ISO pages, or fake version details
- keep the final contribution readable, useful, and grounded in official sources

### Before Opening A PR

- check that the link is still official and still live
- check whether the OS is current, legacy, preview, or discontinued
- verify that the description is factual and not hype
- make sure the markdown tables still render cleanly
- keep edits in plain ASCII where practical

### High-Value Future Additions

- per-family folders and docs pages
- checksum and signature verification examples by platform
- architecture compatibility notes
- VM image vs ISO vs netinst vs live-image comparisons
- support-lifecycle notes for major operating systems
- clearer legacy and archival sections

## Disclaimer

Always read the project's own release notes, hardware requirements, and licensing terms before installing anything. Official download pages change often; when a direct ISO link expires, return to the project landing page instead of searching the web for mirrors.
