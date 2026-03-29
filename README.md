# Running Eole Theme for foobar2000 on Linux via Wine

This guide explains how to run foobar2000 with the [Eole theme](https://github.com/Ottodix/Eole-foobar-theme) on Linux using Wine.

## Prerequisites

- Wine and winetricks installed
- Git

## Setup Steps

### 1. Create the Wine Prefix

```bash
./foobar-wineprefix.sh
```

This creates a Wine prefix at `~/.local/share/wineprefixes/foobar` with Windows 10 compatibility, fonts, and rendering tweaks.

### 2. Install foobar2000

```bash
WINEPREFIX="$HOME/.local/share/wineprefixes/foobar" wine foobar2000_v*.exe
```

Choose **portable mode** during installation.

### 3. Install the Eole Theme

Install and Apply the Eole theme like normal

### 4. Fix Tooltip Freezing in Wine

Wine causes foobar2000 tooltips to freeze and stay on screen. Replace these files in your foobar2000 profile with the ones from this repository:

- `themes/eole/js/JStheme_common.js`
- `themes/eole/js/biography/scripts/buttons.js`

Copy or replace the original files with the modified versions provided here.

### 5. Optional: Desktop Integration with foobar-on-linux

[foobar-on-linux](https://github.com/dweymouth/foobar-on-linux) integrates foobar2000 into your Linux desktop.

```bash
git clone https://github.com/dweymouth/foobar-on-linux.git
cd foobar-on-linux
./install.sh
```

After installation, edit the `~/bin/foobar2000` launcher script and change `WINEPREFIX` to:

```bash
WINEPREFIX="$HOME/.local/share/wineprefixes/foobar"
```

## Running foobar2000

```bash
foobar2000
```

## Troubleshooting

### Fonts look blurry

Reset font settings:

```bash
WINEPREFIX="$HOME/.local/share/wineprefixes/foobar" wine reg delete "HKCU\\Control Panel\\Desktop" /v LogPixels /f
WINEPREFIX="$HOME/.local/share/wineprefixes/foobar" wine reg delete "HKCU\\Software\\Wine\\Fonts" /v RenderingMode /f
```
