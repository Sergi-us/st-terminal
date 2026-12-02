# 🖥️ st - Simple Terminal (V0.9.3)

**Sergi's Build mit Kitty-Grafik und Patches für SARBS**

> **🔄 Umzug zu Codeberg**: Die aktive Entwicklung und Kollaboration findet jetzt auf [Codeberg](https://codeberg.org/Sergius/st-terminal) statt. GitHub dient nur als Mirror.
>
> **📦 Hauptprojekt**: [SARBS](https://codeberg.org/Sergius/SARBS) - [Homepage](https://sarbs.xyz/sarbs/)
>
> **🧬 Originalcode**: [st (suckless.org)](https://st.suckless.org/)

Minimalistischer Terminal Emulator mit Kitty-Grafikprotokoll, praktischen Patches und voller Tastatursteuerung.

## 🧬 Herkunft & Fork-Kette

Dieser Build steht auf den Schultern anderer – vielen Dank an alle Maintainer!

```
suckless st
└── sergei-grechanik/st-graphics
    └── gh0stzk/st-terminal
        └── Sergius/st-terminal
```

Kurz gesagt: **suckless** liefert die Basis, **sergei-grechanik** das Kitty-Grafikprotokoll und **gh0stzk** den Großteil der Patches sowie die Integration.

Ich kümmere mich um die deutsche Übersetzung, die Keybindings, die Skripte, fehlende Patches (aktuell: AnyGeometry) und die Anpassung für SARBS/DWM.

- **[suckless.org](https://st.suckless.org/)** – minimaler, schneller und hackbarer Ursprung.
- **[sergei-grechanik](https://github.com/sergei-grechanik/st-graphics)** – Kitty-Grafikprotokoll und der `graphics-with-patches`-Branch.
- **[gh0stzk](https://github.com/gh0stzk/st-terminal)** – `st-terminal`, Patch-Set und Integration.
- **[Sergius](https://codeberg.org/Sergius)** – dieser Fork: Übersetzung, Keybindings, Skripte und Feinschliff.

## ✨ Features

### Kitty-Grafik & Darstellung
- **Kitty-Grafikprotokoll** – Bilder direkt im Terminal, inkl. `icat-mini.sh`
- **Ligatures, Harfbuzz, Boxdraw** und Wide-Glyph-Support
- **Alpha/Transparenz** – Standard `0.85`, dynamisch per Tastatur anpassbar
- **Xresources** mit Signal-Reload für Fonts, Farben und Alpha
- **Scrollback** – Mausrad und Vim-artige Tastatursteuerung
- **Anysize & AnyGeometry** – flexible Fenstergeometrie
- **Native Underline-Stile und -Farben** (SGR 4:x und 58:...)

### Skripte & Zwischenablage
- **`st-urlhandler`** – URLs öffnen, kopieren oder an einen Linkhandler geben
- **`st-copyout`** – Ausgabe eines Befehls aus dem Scrollback kopieren
- **`st-embedintabbed`** – aktuelles Fenster in `tabbed` einbetten
- **Copy/Paste** – Tastatur, Maus und Zwischenablage

Für die Skripte werden `rofi`, `xclip` und `xdg-open` benötigt; für den Linkhandler (<kbd>Alt</kbd>+<kbd>X</kbd>) zusätzlich `linkhandler` im `$PATH`. `st-embedintabbed` braucht `xdotool`, `tabbed` und `notify-send`.

## ⌨️ Keybindings

`Alt` ist die Mod-Taste. Die vollständige Liste steht in [config.h](config.h).

| Tasten | Funktion |
| --- | --- |
| <kbd>Alt</kbd>+<kbd>L</kbd> | URL öffnen (Rofi) |
| <kbd>Alt</kbd>+<kbd>X</kbd> | URL an Linkhandler übergeben |
| <kbd>Alt</kbd>+<kbd>Y</kbd> | URL kopieren |
| <kbd>Alt</kbd>+<kbd>O</kbd> | Befehlsausgabe kopieren |
| <kbd>Alt</kbd>+<kbd>C</kbd> / <kbd>Alt</kbd>+<kbd>Shift</kbd>+<kbd>C</kbd> | Kopieren |
| <kbd>Alt</kbd>+<kbd>V</kbd> / <kbd>Alt</kbd>+<kbd>Shift</kbd>+<kbd>V</kbd> / <kbd>Shift</kbd>+<kbd>Einfg</kbd> | Einfügen |
| <kbd>Alt</kbd>+<kbd>K</kbd>/<kbd>J</kbd> | Scrollback zeilenweise |
| <kbd>Alt</kbd>+<kbd>U</kbd>/<kbd>D</kbd> | Scrollback halbe Seite |
| <kbd>Alt</kbd>+<kbd>Bild↑</kbd>/<kbd>Bild↓</kbd> | Scrollback seitenweise |
| <kbd>Alt</kbd>+<kbd>Shift</kbd>+<kbd>↑</kbd>/<kbd>↓</kbd> oder <kbd>K</kbd>/<kbd>J</kbd> | Zoom eine Stufe |
| <kbd>Alt</kbd>+<kbd>Shift</kbd>+<kbd>U</kbd>/<kbd>D</kbd> | Zoom zwei Stufen |
| <kbd>Alt</kbd>+<kbd>Shift</kbd>+<kbd>Pos1</kbd> | Zoom zurücksetzen |
| <kbd>Alt</kbd>+<kbd>A</kbd>/<kbd>S</kbd> | Alpha erhöhen/verringern |
| <kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>Enter</kbd> | Fenster in `tabbed` einbetten |
| <kbd>Alt</kbd>+<kbd>Shift</kbd>+<kbd>F1</kbd> | Grafik-Debug umschalten |
| <kbd>Alt</kbd>+<kbd>Shift</kbd>+<kbd>F6</kbd>/<kbd>F7</kbd>/<kbd>F8</kbd> | Grafikstatus / Bilder entladen / Bilder anzeigen |
| <kbd>Alt</kbd>+<kbd>Shift</kbd>+Rechtsklick | Bild in `feh` anzeigen |
| <kbd>Alt</kbd>+<kbd>Shift</kbd>+Mittelklick | Bildinformationen anzeigen |

## 🩹 Patches

Die Patch-Basis stammt von `st-graphics` und `st-terminal`; dieser Fork ergänzt nur noch fehlende Patches.

| Bereich | Enthalten |
| --- | --- |
| Grafik | Kitty graphics, Boxdraw, Ligatures, Harfbuzz, Wide-Glyph, Anysize, [AnyGeometry](https://st.suckless.org/patches/anygeometry/) |
| Komfort | Scrollback, Alpha, Xresources, Blinking Cursor, Desktop Entry, Drag & Drop, Dynamic Cursor Color |
| Integration | Externalpipe, `st-urlhandler`, `st-copyout`, `st-embedintabbed` |

Details und die vollständigen Patch-Listen stehen bei [sergei-grechanik](https://github.com/sergei-grechanik/st-graphics) und [gh0stzk](https://github.com/gh0stzk/st-terminal).

## ⚡ Installation

### Automatisch mit SARBS (empfohlen)
Wird durch das [SARBS-Installationsskript](https://codeberg.org/Sergius/SARBS) automatisch eingerichtet.

### Manuell
```bash
git clone https://codeberg.org/Sergius/st-terminal.git
cd st-terminal
make
sudo make install
```

### Abhängigkeiten
- X11: `libX11`, `libXft`, `libXrender`
- `fontconfig`, `freetype2`, `harfbuzz`
- `imlib2`, `zlib`
- Für die Skripte: `rofi`, `xclip`, `xdg-open`; optional `xdotool`, `tabbed`, `libnotify`

## 🛠️ Konfiguration

Die Grundeinstellungen stehen in [config.h](config.h): Font, Farben, Shell, Alpha und Keybindings. Nach Änderungen neu bauen und installieren:

```bash
sudo make clean install
```

### Xresources
Font, Farben und Alpha können auch über Xresources gesetzt werden (`st.font`, `st.foreground`, `st.background`, `st.alpha`, `st.color0`–`st.color255`, …). Nach Änderungen:

```bash
xrdb ~/.Xresources
killall -USR1 st
```

### Transparenz
Der Alpha-Wert liegt zwischen `0` (transparent) und `1` (opak), Standard ist `0.85`:

```sh
st.alpha: 0.85
```

Per Tastatur: <kbd>Alt</kbd>+<kbd>A</kbd> erhöht den Wert, <kbd>Alt</kbd>+<kbd>S</kbd> verringert ihn.

## 🎨 Integration mit hellwal/pywal

Farben von [hellwal](https://github.com/danihek/hellwal) oder [pywal](https://github.com/dylanaraps/pywal) werden über Xresources eingebunden:

```bash
wal -i /pfad/zum/bild.jpg      # pywal
hellwal -i /pfad/zum/bild.jpg  # hellwal
```

Je nach Setup werden die Farben direkt übernommen; ansonsten mit `killall -USR1 st` neu laden.

## 📚 Weitere SARBS-Komponenten

- **[SARBS Hauptprojekt](https://codeberg.org/Sergius/SARBS)** - Auto-Rice Bootstrapping
- **[dotfiles](https://codeberg.org/Sergius/dotfiles)** - Konfigurationsdateien
- **[dwm](https://codeberg.org/Sergius/dwm)** - Window Manager
- **[st-terminal](https://codeberg.org/Sergius/st-terminal)** - dieser Terminal Emulator
- **[dmenu](https://codeberg.org/Sergius/dmenu)** - Application Launcher
- **[dwmblocks-async](https://codeberg.org/Sergius/dwmblocks-async)** - Statusbar
- **[surf](https://codeberg.org/Sergius/surf)** - Web Browser
- **[tabbed](https://codeberg.org/Sergius/tabbed)** - Tab Interface

## 🤝 Credits

- **[suckless.org](https://st.suckless.org/)** – Original st
- **[sergei-grechanik](https://github.com/sergei-grechanik/st-graphics)** – Kitty-Grafikprotokoll und `graphics-with-patches`
- **[gh0stzk](https://github.com/gh0stzk/st-terminal)** – `st-terminal`, Patch-Set und Integration

Danke an alle, die dieses Projekt möglich gemacht haben!

## 📄 Lizenz

Siehe [LICENSE](LICENSE) Datei.

---

**📧 Kontakt**:
- [Codeberg Issues](https://codeberg.org/Sergius/st-terminal/issues)
- [GitHub Issues](https://github.com/Sergi-us/st-terminal/issues) (Mirror)
- [SARBS Homepage](https://sarbs.xyz/kontakt/)
