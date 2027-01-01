# Third-party copyright notices

This integration includes code and animation assets derived from MIT-licensed projects,
one public-domain text logo, and two owner-supplied One Piece images with the terms noted
below.

## dsalaj/surplife-matrix-ble

Source: https://github.com/dsalaj/surplife-matrix-ble

Copyright (c) 2026 Darjan Salaj
Copyright (c) 2026 Philipp Deppenwiese (modifications and additional animations)

Used by `core/matrix_protocol.py`, `core/matrix_client.py`, `core/matrix_gif.py`, and the
Matrix animation selector. `ambient_cyberpunk.gif` and `cybe_glitch.gif` in
`matrix_animations/` are derived from this project's `animations/` directory and resampled
to 60 frames at 100 ms per frame.

## lambdafu/surplife

Source: https://github.com/lambdafu/surplife

Copyright (c) 2026 Marcus Brinkmann

Protocol documentation and 16-bit sequence framing informed `core/matrix_protocol.py` and
the 96x16 support.

## Olliver Schinagl

Source: https://github.com/oliv3r/ha-surplife-ble (branch `iotbt-curtain-c2`)

Curtain support is based on Olliver Schinagl's curtain work (MIT).

## One Piece logo

Source: https://commons.wikimedia.org/wiki/File:One_piece_logo.svg

The One Piece logo animation uses the public-domain text logo from Wikimedia Commons,
rasterized from the 400x85 SVG at an 11-pixel logo height and centered on a 90x12 animated
dark-ocean background with a blue wave, gold shimmer sweep, and gentle brightness pulse. It
is encoded as 60 frames at 100 ms per frame through the integration's safe GIF encoder.
One Piece is a trademark of Eiichiro Oda/Shueisha.

## One Piece images

`one_piece_banner.gif` is derived from the "One Piece PFP Banner Wallpaper" at
https://wallpapers.com/wallpapers/one-piece-pfp-banner-kodi78blaifijuwv.html (Wallpapers.com,
listed as free, attribution required, personal use only). The 300x189 WebP was cropped to
the logo region (19,48)-(289,145), contrast- and sharpen-enhanced (exact historical
values not recorded), resized directly from 270x97 to 60x12 (horizontally stretched), and
composited over a 90x12 animated dark-ocean background with a blue wave, gold/cyan
shimmer sweep and brightness pulse, then encoded as 60 frames at 100 ms per frame.

`gear_5.gif` is derived from https://wallpapercave.com/wp/wp12819002.jpg (WallpaperCave,
"Luffy Gear 5 4k Wallpapers"; the site states Copyright (c) WallpaperCave, all rights
reserved, and no redistribution license is recorded). Two focal crops are resized directly
to 90x12 with Lanczos sampling and then enhanced: the face crop interpolates
(350,230)-(1475,380) to (400,250)-(1400,383) with contrast 1.2, brightness 0.9 and
sharpness 1.5, while the title crop interpolates (420,700)-(1580,990) to
(440,708)-(1560,982) using its 4:1 source box stretched to 90x12 with contrast 1.3,
brightness 0.85 and sharpness 2.0. Across each loop the 60-frame sequence has 24 zoomed
face frames (the zoom wraps across the loop boundary), 6 face-to-title fade frames mixing
from 1/7 to 6/7, 22 zoomed title frames, and 8 title-to-face fade frames mixing from 1/9
to 8/9, at 100 ms per frame.

Both source images were supplied by the repository owner for this repository. One Piece and
its characters are copyrights and trademarks of Eiichiro Oda/Shueisha.

## Protocol research acknowledgements

- `lightinglibs/flux_led` (LGPL-3.0): classic LEDENET checksums, state layouts, and the
  extended `EA 81` state format.
- `Bluetooth-Devices/led-ble`: Home Assistant-oriented BLE LED discovery and protocol
  resolution behavior.
- `rabidpaperclip/magichome2-ble` (MIT): MagicHome2 `FFFF`/`FF01`/`FF02` GATT profile and
  sequence/length BLE envelope.
- `8none1/lednetwf_ble` (MIT): the eight-byte MagicHome2 v0 transport header, JSON-wrapped
  notifications, and the `EA 81 8A 8B` IOTBT state-query candidate.

## MIT License

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
