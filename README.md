# Sungrow Modbus — preview channel

> **A distribution copy. Do not open issues here.**

This repository exists so that the Marketplace (HACS) can install a
**preview** of the Sungrow Modbus integration. The Marketplace reads a
repository's default branch unless it finds a stable release, and the
real repository's default branch is its long-standing YAML package —
so it cannot install from there. This repository's default branch is the integration.

It follows the development branch of
[mkaiser/Sungrow-SHx-Inverter-Modbus-Home-Assistant](https://github.com/mkaiser/Sungrow-SHx-Inverter-Modbus-Home-Assistant/tree/proper-ha-integration)
automatically — usually within an hour or two, since GitHub runs
scheduled work when it has room — and publishes a commit only when
upstream's own CI passed for it and the library version it pins can
actually serve it.

- **Issues, discussions and pull requests:**
  [mkaiser/Sungrow-SHx-Inverter-Modbus-Home-Assistant](https://github.com/mkaiser/Sungrow-SHx-Inverter-Modbus-Home-Assistant/issues)
- **What this is, what works and what does not:**
  [the real README](https://github.com/mkaiser/Sungrow-SHx-Inverter-Modbus-Home-Assistant/tree/proper-ha-integration)
- **Installing it, step by step:**
  [doc/installing_a_preview.md](https://github.com/mkaiser/Sungrow-SHx-Inverter-Modbus-Home-Assistant/blob/proper-ha-integration/doc/installing_a_preview.md)

## Install

It needs Home Assistant 2026.11 or later. This badge opens your own
instance at this repository in the Marketplace:

[![Open your Home Assistant instance and open the preview channel in the Marketplace.](https://my.home-assistant.io/badges/marketplace_repository.svg)](https://my.home-assistant.io/redirect/marketplace_repository/?owner=mkaiser&repository=Sungrow-SHx-Inverter-Modbus-Home-Assistant-preview&category=integration)

By hand: **Settings → Marketplace → Add from link**,
`https://github.com/mkaiser/Sungrow-SHx-Inverter-Modbus-Home-Assistant-preview`, type **Integration**.
Then download it, restart Home Assistant, and add **Sungrow Modbus
(preview)** under Settings → Devices & services.

## Which code you are running

The Marketplace shows a **commit hash** rather than a version number, because
this repository publishes no releases of its own — and that hash is
the one thing worth quoting in a bug report. It belongs to *this*
repository; the matching commit message names the upstream commit it
came from, so one click goes from what you installed to the code it
was built out of.

The integration also reports a version of its own — in its name and
under Settings → Repairs — but between releases several commits here
share it, so it identifies the release, not your install.

## It is a preview, and it tracks a branch

This is the development branch, not a release: registers can move
and entity ids can change. Updates arrive as they are committed. If
you want something finished, use the **YAML package** on the real
repository's default branch: five years old, and in use by thousands
of people.

The most useful thing you can do with it is send a reading. The
integration can produce one for you: add it with **Perform the device
diagnosis**, fill in
**Options → Contribute a capability diagnosis**, press **Run read-only
diagnosis** on the device page, and download the document it offers.

## When this repository goes away

The integration is meant to replace the YAML package. When it
reaches the real repository's default branch, this one is archived —
and at that point:

**Remove this repository from the Marketplace before installing from
the real one.** Both provide the same integration at the same path, so
keeping both is a conflict rather than an upgrade.
