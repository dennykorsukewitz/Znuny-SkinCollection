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

# Funktionalität

Dieses Paket erweitert das Agenten-Interface von Znuny 7.5 um historische Major-Version-Skins sowie klassische Extra-Skins.

## Enthaltene Agent-Skins

- `otrs-2_0` — **OTRS 2.0 (Classic Blue)**: Klassische blaue OTRS-2.0-Farbpalette mit eckigen Kanten.
- `otrs-3_0` — **OTRS 3.0 (Classic Gradient)**: Klassischer dunkler Gradient-Header mit OTRS-3.0-Orange.
- `otrs-4_0` — **OTRS 4.0 (Flat Classic)**: Flacher `#333`-Header mit oranger Akzentlinie.
- `otrs-5_0` — **OTRS 5.0 (Flat Modern)**: Verfeinerter Flat-Look aus OTRS 5.0.
- `znuny-6_0` — **Znuny 6.0 (Classic LTS)**: Klassischer Znuny-6.0–6.5-LTS-Look.
- `znuny-7_0` — **Znuny 7.0 (First Redesign)**: Warme `#251c17`-Sekundärfarbe und `#fbfafa`-Hintergrund aus Znuny 7.0–7.2.
- `znuny-6_0-highcontrast` — **Znuny 6.0 High Contrast**: Kontrastreiches Barrierefreiheits-Skin aus Znuny 6.x.
- `znuny-6_0-ivory` — **Znuny 6.0 Ivory**: Petrolfarbenes Skin (`#69bfcc` / `#265d66`) auf warmem Ivory-Hintergrund aus Znuny 6.x.
- `znuny-6_0-ivory-slim` — **Znuny 6.0 Ivory Slim**: Kompakte Variante des Ivory-Skins.
- `znuny-6_0-slim-classic` — **Znuny 6.0 Slim (Classic)**: Kompaktes Layout ohne Namenskonflikt zu `Znuny-ExtraSkins`.

# Konfiguration

Jeder Agent kann das gewünschte Skin unter **Benutzereinstellungen → Skin** auswählen.

Um ein Skin systemweit als Standard zu setzen, passen Sie folgende SysConfig-Einstellung an:

- `Loader::Agent::DefaultSelectedSkin` (auf den gewünschten `InternalName` setzen, z. B. `znuny-6_0` oder `znuny-6_0-ivory`)

Einzelne Skins lassen sich über `Loader::Agent::Skin###*` unter `Frontend::Base::Loader` aktivieren oder deaktivieren.
