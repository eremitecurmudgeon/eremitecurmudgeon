# Eremite Curmudgeon

Welcome to my quiet corner of GitHub.

An *eremite* is a hermit-someone who keeps to a solitary, out-of-the-way life-and
a *curmudgeon* is a plainspoken old hand who prefers things straightforward,
well-built, and free of fuss. Put the two together and you have a fair portrait
of why I work under this handle: I value my privacy, keep a reclusive schedule,
and would rather let tidy shell scripts and working code do the talking.

## Background

My technical habits started at a small local ISP back when commercial web pages
were still a novelty. After a client's radio ad swamped their server, they
hired me to keep a tower PC running Slackware Linux and Apache ("A Patchy
Server") upright. In a shop migrating off Windows NT BBS software to BSD mail,
RADIUS dialup, and in-house billing, anything we needed we built ourselves-so I
lived in Perl and shell scripts to automate accounts, DNS, and daily chores.

After about five years and a stop at a web hosting startup, that skillset
landed me at a major telecom carrier until it went bankrupt. There, my job was
almost purely automation: wrapping `telnet`, `ftp`, and HTTP sessions in
scripts so tasks that once required a human at a terminal ran reliably on their
own. That meant monitoring critical routers on the Internal Data Network to
page lead techs during outages, pushing urgent password changes across whole
classes of fiber-optic shelf equipment in hours instead of days, and
screen-scraping logs and status output from a mix of System V, commercial
Linux, and rack-mounted firmware into web views and CSV feeds for historical
and weather-impact analysis.

These days I have more quiet hours than I used to, and I spend a fair share of
them keeping old hardware useful and classic software running properly.

This account started with a refurbished laptop for my great-grandchild. It was
still a very capable machine for its day, just shy of Windows 11 hardware
requirements, so Debian went on it instead. He likes games, I loved Quake II
when it was first released, and noticing Debian packaged something called
**[Yamagi](https://github.com/yquake2) Quake II** led me straight to [`yamagi.org`](https://www.yamagi.org/quake2/) and the upstream
[`yquake2`](https://github.com/yquake2/yquake2) repositories on GitHub.

I whipped up a quick shell script to install the suite and share Linux,
Quake II, and a little programming with him. Over the better part of a year,
that quick helper turned into a focus and then a full-blown obsession-dusting
off classic shell habits, re-learning a bit of C, and occasionally wishing Perl
were still the hot scripting language it was 25 years ago. Old telecom habits
die hard, so what began as *"I just want to play this game that keeps
crashing"* and *"I want to share Linux, Quake II, and programming with the
grand kiddo"* grew into handling every edge case I could think of so other
players could install and run the whole suite cleanly too.

## Repositories

- **[`q2_full_install`](https://github.com/eremitecurmudgeon/q2_full_install)**
  - Automated Bash installer and source-build suite for [Yamagi](https://github.com/yquake2) Quake II
  ([`yquake2`](https://github.com/yquake2/yquake2)) on Debian-based Linux distributions (Debian, Ubuntu, Linux Mint,
  Pop!_OS, Kali Linux, MX Linux, Zorin OS, and ChromeOS Crostini). It installs
  build dependencies via `apt-get` (building SDL3 from source when needed),
  compiles the engine and mission packs, verifies downloaded game assets by
  exact byte size and MD5 checksum with resume support, preserves existing user
  configurations, installs upstream and mod documentation and licenses under
  `/usr/share/games/quake2/docs/`, and finishes with automated smoke tests.
- **[`slightmechanicaldestruction`](https://github.com/eremitecurmudgeon/slightmechanicaldestruction)**
  - Maintained community fork carrying crash fixes that make [*Slight Mechanical
  Destruction*](https://github.com/eremitecurmudgeon/slightmechanicaldestruction) playable from start to finish.
- **[`3zb2`](https://github.com/eremitecurmudgeon/3zb2)**
  - Maintained community fork of [*3rd Zigock Bot II*](https://github.com/eremitecurmudgeon/3zb2) with cross-platform,
  case-insensitive config and asset path lookups so files under `~/.yq2/3zb2/`
  load cleanly on Linux as well as Windows.
- **[`ref_gl4`](https://github.com/eremitecurmudgeon/ref_gl4)**
  - Maintained fork carrying targeted OpenGL 4 renderer fixes while upstream
  maintainers work through their release cycle.

Upstream [Yamagi](https://github.com/yquake2) repositories ([`yquake2`](https://github.com/yquake2/yquake2), [`xatrix`](https://github.com/yquake2/xatrix), [`rogue`](https://github.com/yquake2/rogue), and [`ctf`](https://github.com/yquake2/ctf)) are
cloned directly from upstream and never mirrored or modified here. No
commercial game data or soundtrack files are hosted in any repository.

## Contact

Bug reports, distro compatibility notes, and pull requests are welcome on the
relevant repository once public. For direct correspondence:
`eremitecurmudgeon@gmail.com`.