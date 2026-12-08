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

- `otrs-2` — **OTRS 2 (Classic Blue)**: Klassische blaue OTRS-2-Farbpalette mit eckigen Kanten.
- `otrs-3` — **OTRS 3 (Classic Gradient)**: Klassischer dunkler Gradient-Header mit OTRS-3-Orange.
- `otrs-4` — **OTRS 4 (Flat Classic)**: Flacher `#333`-Header mit oranger Akzentlinie.
- `otrs-5` — **OTRS 5 (Flat Modern)**: Verfeinerter Flat-Look aus OTRS 5.
- `znuny-6` — **Znuny 6 (Classic LTS)**: Klassischer Znuny-6.0–6.5-LTS-Look.
- `znuny-7_0` — **Znuny 7.0 (First Redesign)**: Warme `#251c17`-Sekundärfarbe und `#fbfafa`-Hintergrund aus Znuny 7.0–7.2.
- `highcontrast` — **High Contrast**: Kontrastreiches Barrierefreiheits-Skin aus Znuny 6.x.
- `ivory` — **Ivory**: Petrolfarbenes Skin (`#69bfcc` / `#265d66`) auf warmem Ivory-Hintergrund aus Znuny 6.x.
- `ivory-slim` — **Ivory Slim**: Kompakte Variante des Ivory-Skins.
- `slim-classic` — **Slim (Classic)**: Kompaktes Layout ohne Namenskonflikt zu `Znuny-ExtraSkins`.

# Konfiguration

Jeder Agent kann das gewünschte Skin unter **Benutzereinstellungen → Skin** auswählen.

Um ein Skin systemweit als Standard zu setzen, passen Sie folgende SysConfig-Einstellung an:

- `Loader::Agent::DefaultSelectedSkin` (auf den gewünschten `InternalName` setzen, z. B. `znuny-6` oder `ivory`)

Einzelne Skins lassen sich über `Loader::Agent::Skin###*` unter `Frontend::Base::Loader` aktivieren oder deaktivieren.
