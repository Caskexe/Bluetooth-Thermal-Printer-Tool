# Changelog

## Version 1.0.2

- Reversed the rotated text direction. Rotated text now reads the other way on the printed strip, so Rotated 90° clockwise and Rotated 90° anticlockwise print as the opposite of 1.0.1.

## Version 1.0.1

- Added rotated text. A new Direction dropdown offers Horizontal, Rotated 90° clockwise and Rotated 90° anticlockwise.
	- Clockwise reads top to bottom, with the first line on the right.
	- Anticlockwise reads bottom to top, with the first line on the left.
	- Left, Centre and Right alignment place the whole rotated block across the paper.
	- Rotated text only breaks where you press Enter. A very long line prints a long strip of paper. If the lines add up to wider than the paper, the extra lines are cut off and the log says so.
	- The printer's built-in text mode can't rotate. Ticking it with a rotated direction falls back to bitmap text and logs that.
- Added Tiny (12 px) and Small (18 px) text sizes.
- Fixed the red scrollbar by removing the custom scrollbar styling, so the browser's default scrollbars apply.

## Version 1.0.0

- First release.
- Connects to BLE thermal printers from Edge or Chrome using Web Bluetooth, with no Windows pairing or driver.
- Prints text as a bitmap by default, with a font choice, alignment, size (Normal, Double and Triple), bold, word wrap and paper feed.
- Optional switch to the printer's built-in ESC/POS text mode.
- Prints images in PNG, JPEG, GIF and BMP formats, with dithering or threshold conversion, a darkness cut-off and a live one-bit preview.
- Print widths of 384, 576 and 256 dots.
- Adjustable write size, write delay and write mode for slower or fussier printers.
- Manual service and characteristic UUID entry for printers outside the default list.
- Reconnect within a session, and a remembered printer across sessions where the browser allows it.
- Activity log for diagnosing connection and print problems.
