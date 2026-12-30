# sunshine-sangvine (Sangvine tools for SunshineOS)

The pacman repository `[sunshine-sangvine]` of the SunshineOS repository family: the **Blood** versions of the Sunshine tools (`<tool>-blood`) used by **Sangvinius**.
It is not a source repository of the tools; the packages are built from the SunshineOS tree and published as release assets of this repository
(tag `repo-sangvine-<suffix>`, the suffix of the signing generation, for example `repo-sangvine-2026d`).

* Signed with the same pinned key as `[sunshine]` (package `sunshine-keyring`); `SigLevel = PackageRequired DatabaseOptional`.
* Open to every Arch-based Sun, **off by default** on all of them except Sangvinius: `sudo sunshine-repo sangvine enable` (`--dry-run` shows the section first).
* Order in pacman.conf is per Sun and decided by data (first repository wins): Ferruginea `[sunshine-ferum]`, `[sunshine-sangvine]`, `[sunshine]`; Sangvinius `[sunshine-sangvine]`, `[sunshine-ferum]`, `[sunshine]`; every other Sun `[sunshine]`, `[sunshine-ferum]`, `[sunshine-sangvine]`.
* A package here never replaces an original by name: the originals stay installed and keep working; the Blood versions are switched on per user with `sunshine-alternatives`-style switches (see `docs/FERRUGINEA.md` in SunshineOS).
* Status: alpha. Published and signed in release `repo-sangvine-2026d`: `sunshine-clock-blood`, `sunshine-conflicts-blood`, `sunshine-update-space-blood`, `sunshine-prompt-blood` and the compiler `sunshine-blood-lang` (Blood 0.0.26, pre-alpha). Nothing here has been installed on a Sun in a virtual machine yet.

Design: <https://github.com/tak0dan/SunshineOS/blob/main/docs/REPOSITORIES.md>. Licence: GPL-3.0-or-later.
