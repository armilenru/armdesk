<img src="scripts/branding/src/tile-macos.svg" alt="" width="96">

# ArmDesk

[![Release build](../../actions/workflows/flutter-nightly.yml/badge.svg)](../../actions/workflows/flutter-nightly.yml)
[![Tests](../../actions/workflows/ci.yml/badge.svg)](../../actions/workflows/ci.yml)
[![Latest release](https://img.shields.io/github/v/release/armilenru/armdesk)](../../releases/latest)
[![License: AGPL-3.0](https://img.shields.io/badge/license-AGPL--3.0-blue)](LICENCE)

[Русская версия](README.ru.md)

ArmDesk is a fork of the [RustDesk](https://github.com/rustdesk/rustdesk)
remote desktop client, built by the IT studio [ARMILEN](https://www.armilen.ru)
to support its clients. A client starts it, and our engineer connects to their
screen with no server address or key to enter: it comes preconfigured for our
own servers and under our own name. It is an independent build: not affiliated
with or endorsed by the RustDesk project.

## Getting started

1. Download ArmDesk for Windows, macOS, Linux or Android at
   https://www.armilen.ru/support. The same files are attached to the
   [releases](../../releases) of this repository.
2. Run it. On Windows and Linux it works without installation or
   administrator rights.
3. Tell your ARMILEN engineer the ID and the one-time password from its main
   window.

## What differs from upstream

- Its own name, icons, logos and accent color.
- By default it connects to our rendezvous and relay servers (`hbbs`/`hbbr`)
  with our server key.
- Account sign-in and the address book go to our own API server, never to
  RustDesk's public one.
- It checks for new versions at www.armilen.ru and updates itself by default.
  Upstream keeps auto-update off; the "Auto update" checkbox in the settings
  turns it off here.
- The privacy policy link leads to
  https://www.armilen.ru/legal/armdesk-privacy.

Everything else is upstream's code.

## Versions

A version reads `<RustDesk version>-<ArmDesk build>`: `1.5.0-1` is the first
ArmDesk build on top of RustDesk 1.5.0. New upstream releases are merged as
they come out.

## Status

ArmDesk is maintained by ARMILEN and in use with our clients. Only the latest
release gets fixes. Questions: info@armilen.ru.

## Reporting a problem

- A bug in ArmDesk: write to info@armilen.ru with the steps, what you
  expected and what happened instead.
- A bug that RustDesk has too: report it to
  [RustDesk](https://github.com/rustdesk/rustdesk/issues), and the fix reaches
  both.
- A vulnerability: report it privately, as the
  [security policy](.github/SECURITY.md) describes.

Pull requests are welcome: the [contributing guide](.github/CONTRIBUTING.md)
says where a change goes and what it needs.

## Building

Build it the way upstream describes in its
[README](https://github.com/rustdesk/rustdesk#readme). Release builds are made
by GitHub Actions in this repository.

## License

AGPL-3.0, the same as upstream: see [LICENCE](LICENCE). The source code of
every released build is in this repository.
