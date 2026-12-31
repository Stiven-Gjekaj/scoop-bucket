# The Scoop bucket of Burnout, HotDogStand, AllTheTools, AllTheOddities, OnyxDiskInfo, IOloom and Verdikt

[Burnout](https://github.com/ZeroWarnings/burnout) writes a bootable USB
drive from the command line. The commands are the same on Windows, on macOS
and on Linux.

## Install

    scoop bucket add zerowarnings https://github.com/ZeroWarnings/scoop-bucket
    scoop install zerowarnings/burnout

The manifest installs the Windows binary of the release, for x86_64 and for
arm64. Scoop checks each download against its SHA-256. Burnout writes a drive
only from a shell that runs as Administrator.

If you added this bucket with the name `stiven-gjekaj`, you do not need to do
anything. The old address of the bucket leads to the new one, and your
commands keep the old name.

Burnout erases the drive that you give it, and nothing undoes that. Read
[TERMS.md](https://github.com/ZeroWarnings/burnout/blob/main/TERMS.md)
before you run it.

## HotDogStand

[HotDogStand](https://github.com/ZeroWarnings/HotDogStand) is a ticket
manager on your own computer, with the look of Windows 7.

    scoop bucket add zerowarnings https://github.com/ZeroWarnings/scoop-bucket
    scoop install zerowarnings/hotdogstand

The manifest installs the Windows package of the release, for x86_64, and
puts HotDogStand in the Start menu. Scoop checks the download against its
SHA-256. `scripts/scoop-manifest.sh` in the HotDogStand repository writes
`bucket/hotdogstand.json` from the `SHA256SUMS` of each release.

## AllTheTools

[AllTheTools](https://github.com/ZeroWarnings/AllTheTools) is one command,
`att`, with twenty tools that one system has and the other two do not, such
as lsusb, f3probe and caffeinate.

    scoop bucket add zerowarnings https://github.com/ZeroWarnings/scoop-bucket
    scoop install zerowarnings/allthetools

The manifest installs the Windows binary of the release, for x86_64 and for
arm64. Scoop checks the download against its SHA-256. `att probe` and
`att surface` need a shell that runs as Administrator.
`scripts/scoop-manifest.sh` in the AllTheTools repository writes
`bucket/allthetools.json` from the `SHA256SUMS` of each release.

## AllTheOddities

[AllTheOddities](https://github.com/ZeroWarnings/AllTheOddities) is one
command, `odd`, with niche fixes that helped once, such as the SSH setup of a
new computer, a trusted HTTPS certificate for localhost, and the password of
the Wi-Fi network.

    scoop bucket add zerowarnings https://github.com/ZeroWarnings/scoop-bucket
    scoop install zerowarnings/alltheoddities

The manifest installs the Windows binary of the release, for x86_64 and for
arm64. Scoop checks the download against its SHA-256. Some oddities need a
shell that runs as Administrator. `scripts/scoop-manifest.sh` in the
AllTheOddities repository writes `bucket/alltheoddities.json` from the
`SHA256SUMS` of each release.

## OnyxDiskInfo

[OnyxDiskInfo](https://github.com/ZeroWarnings/OnyxDiskInfo) reads the
health of every disk, and tests, formats and erases it. The command line is
`onyx`, and the app is in the style of CrystalDiskInfo.

    scoop bucket add zerowarnings https://github.com/ZeroWarnings/scoop-bucket
    scoop install zerowarnings/onyxdiskinfo

The manifest installs the Windows package of the release, for x86_64 and for
arm64: `onyx` goes on the PATH, and OnyxDiskInfo goes in the Start menu.
Scoop checks the download against its SHA-256. Onyx reads most drives only
from a shell that runs as Administrator, and the app asks for it when it
starts. `scripts/scoop-manifest.sh` in the OnyxDiskInfo repository writes
`bucket/onyxdiskinfo.json` from the `SHA256SUMS` of each release.

## Where the manifest comes from

`scripts/scoop-manifest.sh` in the Burnout repository writes
`bucket/burnout.json` from the `SHA256SUMS` of each release. Change the
script, and not the manifest. A person writes each commit here. No bot pushes
to this bucket.

Report a problem in the
[issues of Burnout](https://github.com/ZeroWarnings/burnout/issues).

## IOloom

[IOloom](https://github.com/ZeroWarnings/IOloom) is a PLC editor and
simulator for courses, with electrical schematics.

    scoop bucket add zerowarnings https://github.com/ZeroWarnings/scoop-bucket
    scoop install zerowarnings/ioloom

The manifest runs the Windows installer of the release with no question, for
x86_64 and for arm64, and puts IOloom in the Start menu. Scoop checks the
download against its SHA-256. No paid certificate signs the installer, so
Windows SmartScreen can ask before IOloom opens. `scripts/packaging/manifests.js`
in the IOloom repository writes `bucket/ioloom.json` from the `SHA256SUMS` of
each release.

## Verdikt

[Verdikt](https://github.com/ZeroWarnings/Verdikt) finds the files that your
game mods overwrite, before you start the game. It reads zip, 7z, BSA and BA2
archives and mod folders.

    scoop bucket add zerowarnings https://github.com/ZeroWarnings/scoop-bucket
    scoop install zerowarnings/verdikt

The manifest installs the Windows binary of the release, for x86_64 and for
arm64. Scoop checks the download against its SHA-256.
`scripts/scoop-manifest.sh` in the Verdikt repository writes
`bucket/verdikt.json` from the `SHA256SUMS` of each release.
