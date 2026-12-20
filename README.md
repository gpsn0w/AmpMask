![AmpMask](assets/banner.png)

**A tiny Windows music player that wears Windows Media Player skins (`.wmz`).**
Put on a theme, press play, done.

Microsoft is ending skin support in Windows Media Player Legacy (from 10 November 2026 on Windows 11 24H2 and later). AmpMask keeps the skins alive, and the buttons, sliders and scripts inside the theme really drive the player.

### [⬇ Download AmpMask.exe](https://github.com/gpsn0w/AmpMask/releases/latest/download/AmpMask.exe)

One file of about 2 MB. No installer, nothing else to download. Windows 10 or 11.

> The exe is not code-signed, so Windows SmartScreen may warn you the first time: *More info → Run anyway*.

| Basement 98 | Aqua Blob | Boombox 2001 |
|---|---|---|
| ![](docs/basement98.png) | ![](docs/aquablob.png) | ![](docs/boombox2001.png) |

## Use it

1. Drop a `.wmz` on the player, or click the ▦ button and pick a theme.
2. Drop music or a folder on it.

Skins that came with Windows Media Player are found automatically. Your own go into `%APPDATA%\AmpMask\Skins`.

Plays mp3, wma, wav, m4a, aac, flac and ogg, plus m3u, pls and wpl playlists. Right-click for the equalizer, size (up to 300%) and always on top.

**Keys:** `Z` `X` `C` `V` `B` previous, play, pause, stop, next, like in the old days. Arrows seek and change volume, `L` opens music, `T` opens themes. The media keys work too.

## What works in a skin

Every release is tried on all 175 skins of the Windows Media Player Skins Collection, every button and then 1500 random clicks each, without a crash: Pulsar, Xbox, Windows XP Media Center Edition, Kenwood, Ice, Headspace, Alienware Darkstar, 9 Series, Halo 2, World of Warcraft and the rest. **[Download them all in one zip](https://github.com/gpsn0w/AmpMask/releases/download/themes/windowsmediaplayerskinscollection.zip)**. They belong to their authors; see [THEMES.md](THEMES.md) for where they come from.

*Get more themes...* in the theme picker lists the skins of the [WMP Skins Archive](https://wmpskinsarchive.neocities.org/) with their pictures and a search box. Click one and it is downloaded from the Internet Archive, checked and put on. The player goes online only when you open that list.

Views and sub-views, mapped button groups, sticky and radio buttons, sliders, custom (filmstrip) sliders, scrolling text, playlist, visualizations, the 10-band equalizer, animations, saved preferences, `wmpprop:` / `wmpenabled:` bindings and JScript.

What does not: video, CD/DVD, the media library, online services, `EDITBOX` controls, and hue shifting. A skin that uses them still opens, without that part. *About* in the right-click menu lists any problem found in the current theme. If a skin looks wrong, please [open an issue](https://github.com/gpsn0w/AmpMask/issues) and name it.

Skin scripts run in a closed interpreter: no access to your files, registry, programs or the network.

## Make a theme

A `.wmz` is a ZIP with a `.wms` (XML), images and `.js`. Start from Microsoft's [skin reference](https://learn.microsoft.com/en-us/previous-versions/windows/desktop/wmp/skin-programming-reference).

---

## На български

Малък player за Windows, който носи скинове от Windows Media Player (`.wmz`). Слагаш тема, пускаш музика и това е. Бутоните на самата тема управляват player-а.

[Свали AmpMask.exe](https://github.com/gpsn0w/AmpMask/releases/latest/download/AmpMask.exe), отвори го, пусни `.wmz` и музика върху него. Няма инсталация. Бутонът *Още теми...* показва 169 теми от archive.org: цъкаш една и тя се сваля и слага сама. Ако SmartScreen предупреди, избери *More info → Run anyway*: файлът не е подписан.

Безплатен за ползване. Програмата не може да се копира, преправя, качва другаде или продава без разрешение.

---

© 2026 gpsn0w. All rights reserved. Free to download and use; republishing, modifying or selling it is not allowed. See [LICENSE](LICENSE). Bundled libraries keep their own licenses: [THIRD-PARTY.txt](THIRD-PARTY.txt). Not affiliated with Microsoft or Winamp.
