# printer

Two macOS tools for PDFs that other apps won't save or check for you:

- **Print to PDF**: a printer that saves any print job to `~/Downloads` as
  `<document>_printed_<timestamp>.pdf`, for apps such as Acrobat that refuse the
  "Save as PDF" button. [How it works](docs/print-to-pdf.md)
- **`pdfverify`**: checks a signed PDF's signatures against roots you trust, and can
  write a copy stamped "Signature valid", as an Acrobat print would.
  [Details](docs/pdfverify.md)

## Installation

```bash
cd ~/.dotfiles
./install.sh   # stows the package, loads the printer's agent, creates the queue
```

Print to PDF needs `ghostscript`, `pdfverify` needs `uv` (both in the Brewfile).
To use `pdfverify` without these dotfiles, see
[standalone use](docs/pdfverify.md#standalone-use).

## Usage

Print to PDF: choose the **Print_to_PDF** printer in any app's print dialog.

```bash
pdfverify FILE.pdf               # verify only, writes nothing
pdfverify FILE.pdf --stamp       # verify, then write ~/Downloads/<name>_verified_<timestamp>.pdf
pdfverify FILE.pdf -o OUT.pdf    # verify, then write OUT.pdf
pdfverify --add-root ROOT.cer    # trust a root downloaded from the CA's official site
pdfverify -h                     # all options
```

The first time a PDF's issuer isn't trusted, `pdfverify` shows its root's fingerprint
and where to confirm it, and asks before trusting it.

## Removal

```bash
launchctl bootout gui/$(id -u)/local.guna.print-to-pdf
lpadmin -x Print_to_PDF
cd ~/.dotfiles && stow -D printer
rm -r ~/.local/share/pdfverify   # roots pdfverify trusts on this Mac
```
