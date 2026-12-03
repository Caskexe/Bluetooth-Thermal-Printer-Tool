# Thermal Printer Tool

A single-file HTML tool for printing text and images to cheap Bluetooth Low Energy thermal printers straight from a Chromium browser. No driver, no Windows pairing, no installer, no dependencies.

It was written for a Vtronix RX-YST-MTP32 mini printer (advertises as `YHK-6707`) that Windows could see but would not pair with, and that printed blank lines when sent ordinary ESC/POS text. It talks to the printer over Web Bluetooth and sends everything as raster graphics, which is the one path that printer handles properly.

<img width="984" height="1193" alt="ThermalPrinterTool" src="https://github.com/user-attachments/assets/eec135ec-f045-4da4-af53-56a4dccd3ec4" />


## Contents

- [Requirements](#requirements)
- [Quick start](#quick-start)
- [Features](#features)
- [Settings reference](#settings-reference)
- [Remembering the printer](#remembering-the-printer)
- [How it works](#how-it-works)
- [Tested on](#tested-on)
- [Limitations](#limitations)
- [Troubleshooting](#troubleshooting)
- [Files](#files)
- [Support My Work](#support-my-work)

## Requirements

- A Chromium-based browser with Web Bluetooth: Microsoft Edge or Google Chrome. Firefox and Safari do not support Web Bluetooth.
- A computer with a Bluetooth 4.0 or newer adapter that supports Low Energy.
- A thermal printer that uses BLE and accepts ESC/POS raster commands (`GS v 0`). Most 57-58 mm mini printers sold for phone apps fit this description.

## Quick start

- Switch the printer on and make sure no phone is connected to it. These printers accept one connection at a time.
- If Windows lists the printer under Bluetooth & other devices after a failed pairing attempt, remove it. Pairing is not needed and can get in the way.
- Open `Source/Thermal Printer Tool.html` in Edge or Chrome.
- Click **Connect** and choose your printer from the browser's list.
- Click **Print test line**.

If the test line prints, you are done. Type something into the text box or load an image and print away.

## Features

**Text**

- Alignment: left, centre or right.
- Size: tiny (12 px), small (18 px), normal (24 px), double or triple.
- Direction: horizontal, rotated 90° clockwise or rotated 90° anticlockwise.
- Bold.
- Font: Cascadia Mono, Courier New, Segoe UI or Arial.
- Word wrap for horizontal text, with over-long words broken by character.
- Adjustable paper feed after printing.
- An optional switch to the printer's own ESC/POS text mode, for printers that handle it.

Text is drawn on a canvas and sent as a bitmap, so any character the chosen font contains will print, including accents and symbols.

**Images**

- PNG, JPEG, GIF and BMP.
- Scaled to the print width, with a live one-bit preview.
- Floyd-Steinberg dithering or a plain threshold, with an adjustable darkness cut-off.
- Print widths of 384 dots (57-58 mm paper), 576 dots (80 mm paper) and 256 dots.

**Connection**

- Tries a list of service and characteristic pairs that are common on cheap BLE printers and picks the first writable one.
- Lists every service and characteristic it finds in the log, so an unfamiliar printer can be diagnosed.
- Manual service and characteristic UUID fields for printers that use something unlisted.
- Reuses the same printer for the rest of the session, with a Reconnect button after a drop.
- Remembers the printer between visits where the browser allows it (see below).

## Settings reference

**Bytes per write**
How much data goes out in each Bluetooth write. The default of 20 works on every device but is slow. Printers that negotiate a larger packet size will take 100 to 180, which makes images print noticeably faster. If the output turns to noise or the printer stalls, go back down.

**Delay between writes (ms)**
A short pause after each write so the printer's buffer does not overflow. Lower it once larger writes are working.

**Write mode**
Automatic uses write-without-response when the characteristic offers it and falls back to write-with-response. Force one or the other if the printer drops data.

**Paper feed after (mm)**
How far the paper is pushed on after printing. The print head sits some way behind the tear bar, so without extra feed the last lines stay inside the printer. The feed is sent as blank raster rows at 8 dots per mm, so the value is real millimetres on a standard 203 dpi head. The default is 20 mm. Raise it if the last line is still hidden, lower it to save paper.

**Print width**
384 dots suits 57 mm and 58 mm rolls, which have about 48 mm of printable width. The 576 and 256 dot options exist for other printers and have not been tested.

**Darkness cut-off**
Controls where grey turns to black or white in the image preview. Lower values give lighter prints, higher values give darker ones.

## Remembering the printer

Within one session, the Connect button becomes Reconnect after the first connection and skips the chooser. **Choose another printer** forgets the current one and reopens the chooser.

Across sessions, the tool asks the browser for any printer it was previously given access to (`navigator.bluetooth.getDevices()`) and offers Reconnect on load. How well this works depends on the browser:

- Persistent Bluetooth permissions were behind flags in Chrome and Edge when this was written. If Reconnect never appears after reopening the page, enable these in `edge://flags` or `chrome://flags` and restart the browser:
	- `#enable-web-bluetooth-new-permissions-backend`
	- `#enable-experimental-web-platform-features`
- Browsers store permissions per site, and a page opened from disk (`file://`) has no reliable site identity. If permissions do not stick, serve the file from localhost instead. In the folder holding the file, run:

```
python -m http.server 8080
```

Then open `http://localhost:8080/Thermal%20Printer%20Tool.html`. Run the command from inside the `Source` folder.

Even when the printer is remembered, the browser still needs a click to start the connection. It will not connect on its own.

## How it works

The page talks to the printer with the Web Bluetooth API. After connecting, it walks the GATT services the browser allows it to see (a fixed list of common printer services plus any UUID entered manually), logs everything it finds and selects a writable characteristic.

Output is sent as ESC/POS commands in small chunks:

| Purpose | Bytes |
| --- | --- |
| Initialise | `1B 40` |
| Raster image band | `1D 76 30 00 xL xH yL yH` followed by pixel data |
| Alignment (native text mode) | `1B 61 n` |
| Bold (native text mode) | `1B 45 n` |
| Character size (native text mode) | `1D 21 n` |
| Feed lines (native text mode) | `1B 64 n` |

Images and rendered text are both converted to one bit per pixel, packed eight pixels to a byte with 1 meaning black, and sent in bands of 64 rows so a small printer buffer is not overrun. Paper feed after a job is sent as blank bands of the same kind.

Service and characteristic pairs the tool checks by default:

- `18F0` with `2AF1`
- `FF00` with `FF02`
- `FFE0` with `FFE1`
- `49535343-FE7D-4AE5-8FA9-9FAFD205E455` with `49535343-8841-43F4-A8D4-ECBE34729BB3`
- `E7810A71-73AE-499D-8C15-FAA9AEF0C3F2` with `BEF8D6C9-9C21-4C9E-B632-BD58C1009F9F`
- `AE30` with `AE01`
- `FEE7` with `FEC7`

Any other writable characteristic found on a visible service is offered in the selector.

## Tested on

- Printer: Vtronix RX-YST-MTP32, advertising as `YHK-6707`, loaded with 57 mm thermal paper
- Operating system: Windows 10 Enterprise 64-bit
- Browser: Chromium-based, using Web Bluetooth
- Print width: 384 dots

Confirmed working on that setup: connecting without Windows pairing, text printing (as a bitmap), image printing and paper feed. The printer's own ESC/POS text mode printed blank lines, which is why bitmap text is the default.

Not tested: other printers, other operating systems, Chrome on macOS or Linux, Android, the 576 and 256 dot widths and the persistent-permission behaviour on every browser version. These may well work, but no claim is made.

## Limitations

- **Chromium only.** Web Bluetooth is unavailable in Firefox and Safari.
- **BLE printers only.** A printer that only speaks classic Bluetooth (SPP) will not appear in the browser's chooser. Those printers need a COM port and a Windows driver instead.
- **No reading back.** The tool does not receive status from the printer. It cannot see paper out, an open cover, a low battery or overheating, and it cannot tell you whether a job finished.
- **No barcodes or QR codes.** Only bitmaps are sent. Generate a code as an image and print it as one.
- **Speed.** Everything travels as image data over a slow Bluetooth link. A long text job or a tall image can take many seconds at the default settings.
- **Black and white only.** One bit per pixel. Photographs depend on dithering to look acceptable.
- **Rotated text does not wrap.** Horizontal text wraps to the paper width, but rotated text only breaks where you press Enter, because its line length runs along the roll. A very long line produces a very long strip of paper. Alignment places the whole rotated block across the paper (left, centre or right), and lines inside the block start together. If the block is wider than the paper, the extra lines are cut off and the log says so.
- **Tiny and small are bitmap sizes.** In the printer's built-in text mode they fall back to its smaller font if it has one, and otherwise print at normal size.
- **No page layout.** Text is a single block with one font, size and alignment per print. There is no mixed formatting within a job.
- **Native text mode is ASCII only.** Accents are stripped and anything else becomes `?`. The default bitmap mode does not have this restriction.
- **One printer at a time.** The printer itself usually allows a single connection, so close any phone app that is holding it.
- **Permission persistence is browser dependent.** See the section above.
- **Unknown services.** If a printer uses a service outside the default list and its UUID is not entered manually, the browser hides it and the tool will report no writable characteristic.

## Troubleshooting

**The printer does not appear in the chooser**
Make sure it is on and not connected to a phone, then try again. If it still does not appear, it may be classic Bluetooth only. A BLE scanner app such as nRF Connect on a phone will show whether it advertises Low Energy.

**Connected, but the log says no writable characteristic was found**
The printer uses a service the tool is not allowed to see. Find the service and characteristic UUIDs with a BLE scanner, enter them under Manual service and characteristic, then reconnect.

**Prints garbage or stops partway**
Reduce Bytes per write, raise the delay or switch Write mode to With response.

**Text prints as blank lines**
Untick the native text mode box. Bitmap text works on printers that cannot do ESC/POS text.

**The last line is stuck inside the printer**
Increase Paper feed after (mm).

**Windows says "We didn't get any response from the device"**
That is the Windows pairing dialog. Close it and connect from the tool instead. These printers generally do not support pairing.

**Reconnect never appears on reopening the page**
See Remembering the printer.

**Prints are too pale or too dark**
Adjust Darkness cut-off for images. For text, switch to a bolder font or tick Bold. Print density is also set by the printer and the paper, and this tool cannot change it.

## Files

- `Source/Thermal Printer Tool.html`: the whole application, with styles and script inline
- `README.md`: this document

## Support My Work

Donations are optional, and there is no expectation to give. If you find my tools useful and want to say thanks, these are the easiest ways to do it:

- [Ko-fi](https://ko-fi.com/caskexe)
- [Buy Me a Coffee](https://buymeacoffee.com/caskexe)
- [PayPal](https://www.paypal.com/donate/?hosted_button_id=TGX3Q6GHFVZXU)

**Crypto**

- Litecoin (LTC): `MLopHqV7ZBXW67ey4DPMhGWGa3pGan5ZSJ`
- Bitcoin (BTC): `3GaR1skLQapxSvaCSMaJNvQr9QD3rbp1AR`

**Music**

If you enjoy synthwave, retrowave or 80s pop, you can listen to and buy my music on Bandcamp:

- [HELIXIRx](https://helixirx.bandcamp.com/)
- [Empty Triangles](https://emptytriangles.bandcamp.com/)
- [Sunsetron](https://sunsetron.bandcamp.com/)
