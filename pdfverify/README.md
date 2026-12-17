# pdfverify

Checks a signed PDF's signatures against roots you trust, without Acrobat, and can
write a copy stamped "Signature valid", as printing from Acrobat would.
[Details](docs/pdfverify.md)

## Installation

```bash
cd ~/.dotfiles
./install.sh   # links ~/.local/bin/pdfverify
```

Needs `uv` (in the Brewfile). To use it without these dotfiles, see
[standalone use](docs/pdfverify.md#standalone-use).

## Usage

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
cd ~/.dotfiles && stow -D --no-folding pdfverify
rm -r ~/.local/share/pdfverify   # roots pdfverify trusts on this machine
```
