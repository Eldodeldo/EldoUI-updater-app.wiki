The Linux version of the EldoUI Updater is one file, `EldoUI-Updater-x86_64.AppImage`, made to run on any 64-bit Linux desktop. Each release is tested on the distributions below in the same way a player installs it: as an ordinary user, download the AppImage, check it against `SHA256SUMS.txt`, make it runnable and run it.

## Version 1.2.11 (tested 2026-10-27)

### Desktops

| Distribution | glibc | Where WoW: Forever was installed | Result |
| --- | --- | --- | --- |
| Ubuntu 24.04 LTS | 2.39 | Steam (Proton) | Works |
| Ubuntu 24.04 LTS, without FUSE | 2.39 | Steam (Proton) | Works (starts unpacked, see below) |
| Ubuntu 22.04 LTS | 2.35 | Lutris | Works |
| Linux Mint 22 | 2.39 | Steam (Proton) | Works |
| Debian 12 | 2.36 | Steam (Proton) | Works |
| Fedora 44 | 2.43 | Steam from Flatpak | Works |
| Arch Linux | 2.44 | Lutris | Works |
| openSUSE Leap 15.5, without FUSE | 2.31 | Steam (Proton) | Works (starts unpacked, see below) |
| Steam Deck setup: Arch-based, read-only system, user `deck` | 2.44 | Steam library on an SD card | Works |

**Works** means every one of these happened:

1. The download matched its published SHA-256 checksum.
2. `--check-system` reported that everything the updater needs is there, and the built-in self-test (`--selftest`) passed.
3. The first start installed the updater for the user (in `~/.local/share/eldoui-updater/`, runnable by that user only), with an app menu entry, a login entry and its icon.
4. The installed updater found WoW: Forever in the Wine prefix by itself and installed the newest EldoUI (0.7.0002) from its GitHub release, checked against its checksum.
5. After a new login, the login entry started the updater again.
6. Starting it a second time brought the running copy forward instead of starting another one.
7. `--uninstall` removed the updater, its entries, settings and log, and left EldoUI in the game.

**Without FUSE** the AppImage cannot mount itself. From 1.2.11 the updater notices this, starts unpacked, and writes its app menu and login entries so they start it the same way. Installing FUSE (`fuse3`, see below) is still the better setup.

The Linux Mint 22 test used a Mint 22 container image that reports its Ubuntu 24.04 base, so Mint's own desktop was not part of the test. The Steam Deck setup is an Arch Linux system set up like SteamOS (read-only system folders, the `deck` user, the game in a Steam library on an SD card). SteamOS itself and Steam Deck hardware were not part of this test.

### Clean installs: the updater first, the game later

The updater was installed on a home with no Wine prefix and no game. The game was then installed afterwards, and the updater had to find it and install EldoUI by itself, without anyone choosing a folder:

| Distribution | Where the game appeared | EldoUI installed |
| --- | --- | --- |
| Ubuntu 24.04 LTS | Lightforge's default library (`~/Games/Blizzard`) | 46 seconds later |
| Steam Deck setup | Lightforge's default library (`~/Games/Blizzard`) | 45 seconds later |
| Fedora 44 | A Lightforge library on a second drive, named only by Lightforge itself | 285 seconds later |

While no game folder is set, the updater looks on disk every minute, and asks Lightforge where it installed WoW: Forever every five minutes.

### Systems without a desktop

On a system without a graphical desktop or without the fontconfig library, the updater must stop before it installs anything and say what is missing, with the install command for that distribution. Tested and confirmed on plain Debian 13, Fedora 43, openSUSE Tumbleweed, openSUSE Leap 15.6 and Arch Linux images.

Run `./EldoUI-Updater-x86_64.AppImage --check-system` to see the same report on your own system before you install.

## WoW Linux setup and Lightforge

**WoW Linux setup** in the updater installs [Lightforge](https://github.com/LightforgeProject/lightforge) 1.0.0-beta.7, a separate program by its own authors that installs WoW: Forever on Linux. Lightforge downloads and verifies Proton-GE itself, so you do not need Steam, Lutris or a system Wine. It was run on each distribution (2026-10-27):

| Distribution | Lightforge runs | Its window opens | Notes |
| --- | --- | --- | --- |
| Ubuntu 24.04 LTS | Yes | Yes | |
| Ubuntu 22.04 LTS | Yes | Yes | glibc 2.35 is older than the 2.36 Lightforge asks for, but this version runs on it |
| Linux Mint 22 | Yes | Yes | |
| Debian 12 | Yes | After `sudo apt install libxkbcommon-x11-0` | |
| Fedora 44 | Yes | Yes | |
| Arch Linux | Yes | Yes | |
| openSUSE Leap 15.5 | No | No | glibc 2.31 is too old; Lightforge needs 2.35 or newer |

Battle.net (not WoW: Forever itself) also needs 32-bit libraries. Lightforge checks for them and shows the command; they are listed below too.

From 1.2.11, WoW Linux setup checks your system before it installs Lightforge: glibc 2.35 or newer, the libraries Lightforge's window needs, and the 32-bit libraries. When something is missing it shows the install command for your distribution.

## Fixed in 1.2.11

- Without FUSE, the app menu entry and the start at login now work ([#43](https://github.com/Eldodeldo/EldoUI-updater-app/issues/43)).
- Without the fontconfig library, the updater now stops with a message naming the package and the install command, instead of closing silently ([#44](https://github.com/Eldodeldo/EldoUI-updater-app/issues/44)).

## What to install when something is missing

Every desktop install of these distributions already has all of it. `--check-system` names what is missing and the command for your distribution.

| Distribution | FUSE | fontconfig | X11 libraries |
| --- | --- | --- | --- |
| Ubuntu, Linux Mint, Debian, Pop!_OS | `sudo apt install fuse3` | `sudo apt install libfontconfig1` | `sudo apt install libx11-6 libice6 libsm6` |
| Fedora, Nobara | `sudo dnf install fuse3` | `sudo dnf install fontconfig` | `sudo dnf install libX11 libICE libSM` |
| Arch, Manjaro, EndeavourOS | `sudo pacman -S fuse3` | `sudo pacman -S fontconfig` | `sudo pacman -S libx11 libice libsm` |
| openSUSE Leap and Tumbleweed | `sudo zypper install fuse3` | `sudo zypper install fontconfig` | `sudo zypper install libX11-6 libICE6 libSM6` |

For Battle.net's 32-bit libraries, as Lightforge's install guide names them:

| Distribution | Command |
| --- | --- |
| Ubuntu, Linux Mint, Debian | `sudo dpkg --add-architecture i386 && sudo apt update && sudo apt install wine32:i386` |
| Fedora | `sudo dnf install wine.i686` |
| Arch | `sudo pacman -S wine` (with the multilib repository enabled) |
| openSUSE | `sudo zypper install wine-32bit` |
| SteamOS | Already there |

The updater's window also needs a graphical session: X11, or a Wayland desktop with XWayland (GNOME, KDE Plasma and the Steam Deck's desktop mode have it).

## Where the updater looks for WoW: Forever on Linux

WoW: Forever runs through Wine, so the updater looks inside Wine prefixes (a prefix is the folder with `drive_c` in it):

- `$WINEPREFIX`, `~/.wine` and `~/.local/share/wineprefixes/*`
- Lutris: `~/Games/*` and the prefixes named in Lutris's game files (also the Flatpak version)
- Bottles: `~/.local/share/bottles/bottles/*` and the Flatpak version
- Steam (Proton): `compatdata/<id>/pfx` in every Steam library: `~/.steam/steam`, `~/.local/share/Steam`, Steam from Flatpak, and every extra library (such as an SD card) listed in Steam's `libraryfolders.vdf`
- Lightforge: `~/Games/Blizzard/games/World of Warcraft`

Inside a prefix it uses Battle.net's own list of installed games, then the usual folders, such as `drive_c/Program Files (x86)/World of Warcraft`. EldoUI goes into `_forever_/Interface/AddOns` (or `_classic_beta_` during the beta); the updater creates `Interface/AddOns` when needed. If it does not find the game, click **Choose folder…** and pick the `World of Warcraft` folder or the prefix.

## Not covered by these tests

The tests run each distribution in a container with a virtual screen. They do not run Lightforge's own downloads (Proton-GE, Battle.net, the game), and they do not show the tray icon (it needs a desktop panel; on GNOME, the AppIndicator extension), desktop notices, a Wayland-only session or the game itself. These are checked by hand on a real desktop.

## Run the tests yourself

The test kit is in the repository, in [`tests/linux-distros`](https://github.com/Eldodeldo/EldoUI-updater-app/tree/main/tests/linux-distros), with a README. It needs Docker.
