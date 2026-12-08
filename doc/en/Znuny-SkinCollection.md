<p style="text-align: left;">
    <h3 style="text-align: left;">Denny Korsukéwitz 4 OpenSource</h3>
</p>
<p style="padding-top: 330px">
    <br>
</p>
<h1 style="text-align: center;">
Znuny-SkinCollection
</h1>

<h1 style="text-align: center;">
Znuny 7.5
</h1>
<p style="padding-top: 450px">
    <br>
</p>

# Functionality

This package adds historical major-version skins and classic extra skins to the Znuny 7.5 agent interface.

## Included Agent Skins

- `otrs-2_0` — **OTRS 2.0 (Classic Blue)**: Classic OTRS 2.0 blue palette and sharp corners.
- `otrs-3_0` — **OTRS 3.0 (Classic Gradient)**: Classic dark gradient header and OTRS 3.0 orange accents.
- `otrs-4_0` — **OTRS 4.0 (Flat Classic)**: Flat `#333` header with orange accent bar.
- `otrs-5_0` — **OTRS 5.0 (Flat Modern)**: Refined flat OTRS 5.0 look.
- `znuny-6_0` — **Znuny 6.0 (Classic LTS)**: Classic Znuny 6.0–6.5 LTS look.
- `znuny-7_0` — **Znuny 7.0 (First Redesign)**: Warm `#251c17` secondary palette and `#fbfafa` background from Znuny 7.0–7.2.
- `znuny-6_0-highcontrast` — **Znuny 6.0 High Contrast**: High-contrast accessibility skin from Znuny 6.x.
- `znuny-6_0-ivory` — **Znuny 6.0 Ivory**: Teal `#69bfcc` / `#265d66` skin on warm ivory canvas from Znuny 6.x.
- `znuny-6_0-ivory-slim` — **Znuny 6.0 Ivory Slim**: Compact version of the Ivory skin.
- `znuny-6_0-slim-classic` — **Znuny 6.0 Slim (Classic)**: Compact spacing and header layout without conflicting with `Znuny-ExtraSkins`.

# Configuration

Every agent can select any installed skin in **User Preferences → Skin**.

To set one of the skins as system-wide default, configure the SysConfig setting:

- `Loader::Agent::DefaultSelectedSkin` (set to the desired `InternalName`, e.g. `znuny-6_0` or `znuny-6_0-ivory`)

Individual skins can be enabled or disabled via `Loader::Agent::Skin###*` under `Frontend::Base::Loader`.
