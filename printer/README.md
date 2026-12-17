# printer

A **Print to PDF** printer for macOS (macOS only). Print to it from any app and the
job lands in `~/Downloads` as `<document>_printed_<timestamp>.pdf`. Alongside it,
[`pdfverify`](#verify-and-stamp-without-acrobat-pdfverify) verifies a signed PDF and,
with `--stamp`, writes the same output without Acrobat.

It exists for apps that won't let you use the "Save as PDF" button in the macOS print
dialog. Acrobat is one. It refuses ("Saving a PDF file when printing is not
supported"), and it won't open its print dialog at all on a Mac with no printer
installed. The case that needed it: a digitally signed PDF that Acrobat shows as
"Signature valid" on this Mac, but that shows as unverified on any machine without
the signer's certificate. Printing it here, through Acrobat, keeps the verified
appearance in the output.

## Installation

```bash
cd ~/.dotfiles
./install.sh   # stows the package, loads the agent, creates the queue
```

Needs `ghostscript` (in the Brewfile).

## How it works

| Piece | Where | Role |
|---|---|---|
| CUPS queue `Print_to_PDF` | `lpadmin`, run by `install.sh` | Generic PostScript driver, device `socket://127.0.0.1:9100` |
| `local.guna.print-to-pdf` | `~/Library/LaunchAgents/` | launchd listens on `127.0.0.1:9100` and starts the script once per connection |
| `print-to-pdf` | `~/.local/bin/` | Reads the PostScript job from stdin, runs `gs` (pdfwrite, A4, lossless images at full resolution) into `~/Downloads` |

The listener is bound to loopback only, so nothing else on the network can print
through it. It isn't a resident process: launchd holds the socket and only runs the
script when a job arrives.

Errors from `gs` go to `/tmp/print-to-pdf.log`.

Because the queue uses a PPD driver, `lpadmin` warns that printer drivers are
deprecated. A future CUPS release may drop them, and then the queue would need an
IPP Everywhere equivalent.

## Verify and stamp without Acrobat: `pdfverify`

`pdfverify` does the Acrobat round trip in one command, on any Mac. It does two
things: it verifies that a PDF's signatures chain to a root you trust and, when
asked with `--stamp`, writes a copy stamped as verified.

```bash
pdfverify certificate.pdf                 # verify only, exit 0 if valid, 1 if not
pdfverify certificate.pdf --stamp         # verify, then write ~/Downloads/certificate_verified_<stamp>.pdf
pdfverify certificate.pdf -o out.pdf      # same, to out.pdf (-o implies --stamp)
pdfverify certificate.pdf --revocation hard-fail
```

Without `--stamp` it never writes a file, so running it just to check is safe.

1. It validates every signature with [pyHanko](https://github.com/MatthiasValvekens/pyHanko):
   the file must be unchanged since signing, the whole file must be signed, and the
   signer's certificate must chain to a root in `~/.local/share/pdfverify/trust/`.
   It checks revocation (OCSP/CRL) and by default tolerates an unreachable server
   (`soft-fail`, as Acrobat does). If any check fails it writes nothing and exits 1.
2. With `--stamp`, and only then, it fills the signature's validity layers, a tick and "Signature
   valid" in place of the "?", the way Acrobat displays a verified signature.
3. Ghostscript flattens the result, keeping images lossless at full resolution, like
   `print-to-pdf`.

Like a print from Acrobat, the output has no digital signature left: the tick is a
picture of a check made on this machine. Anyone who needs proof must check the
original signed PDF, or the issuer's own online verification.

The script runs through `uv run --script`, which installs its Python dependencies
(`pyhanko`, `pikepdf`, `certifi`, declared inline in the script) into a cached
environment on first use. Needs `uv` and `ghostscript` (both in the Brewfile).

### Compared with poppler's `pdfsig`

`pdfsig` (already installed) checks the same cryptography, and can report
"Certificate is Trusted", but only after you import the root and every intermediate
into an NSS database with `certutil` and pass `-nssdir`. Its `-aia` option did not
fetch this certificate's missing intermediates when tested. `pdfverify` adds a
plain-file trust folder, downloads missing intermediates, `--show-chain` and
`--add-root` to manage trust, a single valid/not-valid exit code, and `--stamp`.

### Trust roots

Trust is per machine: whoever runs `pdfverify` decides which roots that Mac trusts.
No repo ships or syncs them. `pdfverify` trusts only the self-signed root
certificates in `~/.local/share/pdfverify/trust/` (`.crt` or `.pem`, PEM or DER), and
ignores the macOS Keychain and Acrobat's trust list. Other certificates there are
treated as intermediates: they help build a chain offline, but trust nothing by
themselves. Missing intermediates are downloaded from each certificate's CA Issuers
link.

### Trusting a new issuer

When a PDF fails with `integrity: intact` but `trusted: NO`, the signer's CA is
unknown. (If integrity is `BROKEN`, stop: the file was altered.)

```bash
pdfverify new.pdf --show-chain          # signer -> ... -> root, saves the root to ./<ca>.crt
pdfverify --add-root ./<ca>.crt         # shows the fingerprint, asks, saves it
pdfverify new.pdf                       # now verifies
```

1. `--show-chain` follows each certificate's CA Issuers link up to the self-signed
   root, prints the root's SHA-256 fingerprint, and saves it in the current
   directory if it isn't trusted yet.
2. Compare that fingerprint with the CA's official website before going on. Those
   links only point at a file, and nothing vouches for it. A root makes the
   script accept every signature that CA, or any CA under it, issues. For Indian
   e-signatures the root is a CCA India certificate, published at
   <https://www.cca.gov.in/root_certificate.html>.
3. `--add-root` refuses anything that isn't a self-signed root, asks for
   confirmation (`--yes` skips the prompt), and saves it as `<ca>.crt` in
   `~/.local/share/pdfverify/trust/` on this machine only.

## Removal

```bash
launchctl bootout gui/$(id -u)/local.guna.print-to-pdf
lpadmin -x Print_to_PDF
cd ~/.dotfiles && stow -D printer
```
