# semusut

semusut is a small command-line program. It is intended for situations in which a picture holds information meant for a machine and a person requires that information as ordinary text. The program is given one or more images, examines each of them and writes what it finds to the terminal. It does not open a window, ask for a camera or transmit anything to another computer.

The sections below describe its purpose, installation, invocation, stored preferences, final status, a sample report and its restrictions. A reader who has a single screenshot to hand needs only the first invocation. A reader who must process the contents of a whole directory, for instance the scanned labels of a delivery, will wish to read the preferences as well, since they determine how much is handled at once, how long the program is prepared to wait and where its results are sent when a later step is expected to consume them.

## Function

semusut is a QR code decoder written in Rust. It locates the square symbols within an image, corrects what damage the error correction permits and prints the content of each. Standing preferences are kept in a config file.

## Installation

The distribution is a lone item named `semusut`. It belongs wherever the command interpreter seeks programs, marked as runnable. Compiling it locally from source is the accepted alternative.

## Invocation

```bash
semusut ticket.png
```

A directory of scans, with one record per symbol:

```bash
semusut scans/*.jpg --json > labels.json
```

## Preferences

The document `semusut.ini` is consulted; arguments take precedence.

| Argument | Definition |
|---|---|
| `--json` | structured records in place of plain lines |
| `--all` | report every symbol in an image, not only the first |
| `--batch-size N` | images per pass, maximum 500 items |
| `--timeout N` | seconds allowed, default 5 |
| `--port N` | local listening number, default 20341 |

## Final status

- 0: ok.
- 1: problems found; at least one image yielded nothing.
- 7: bad input, such as a document that is not an image.

## Sample report

```
ticket.png      https-less payload: SEAT=14C;GATE=7
wifi-card.jpg   WIFI:S:studio;T:WPA;;
blurred.jpg     no symbol located
2 read, 1 unread
```

An unread image is commonly the consequence of motion blur or of a fold across one of the three corner markers.

## Restrictions

Only the square two-dimensional symbology is recognised. Linear barcodes are ignored.

The content is reported exactly as encoded and is never acted upon. A recipient should treat a printed address with suspicion, since anyone can produce a symbol pointing anywhere, and a sticker placed over a genuine one is a known deception.

Severe perspective, reflections and very small modules defeat recognition. Photographing the subject squarely under even light usually succeeds where repeated processing of a poor picture will not. Symbols printed with decorative artwork in the centre are read only while the damage remains within the correction capacity chosen by their creator.

Payloads may contain passwords, as the second line of the sample shows in kind. Reports should therefore be stored with the same care as the images. A sizeable set of scans is handled a portion at a time.

Organisations receiving numerous printed labels frequently establish a consistent photographic procedure, specifying illumination, distance and orientation. Such preparation considerably diminishes the proportion of unread images and consequently the labour of repeating them.

Before relying upon the results, one known image should be read and compared by eye.
