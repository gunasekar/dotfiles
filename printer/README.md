# printer

A **Print to PDF** printer for macOS (macOS only). Print to it from any app and the
job lands in `~/Downloads` as `<document>_printed_<timestamp>.pdf`. Alongside it,
[`signed-print`](#verify-and-print-without-acrobat-signed-print) verifies a signed
PDF and writes the same output without Acrobat.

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

## Verify and print without Acrobat: `signed-print`

`signed-print` does the Acrobat round trip in one command, on any Mac:

```bash
signed-print certificate.pdf            # verify, then write ~/Downloads/certificate_printed_<stamp>.pdf
signed-print certificate.pdf --check    # verify only
signed-print certificate.pdf -o out.pdf --revocation hard-fail
```

1. It validates every signature with [pyHanko](https://github.com/MatthiasValvekens/pyHanko):
   the file must be unchanged since signing, the whole file must be signed, and the
   signer's certificate must chain to a root in `~/.local/share/signed-print/trust/`.
   It checks revocation (OCSP/CRL) and by default tolerates an unreachable server
   (`soft-fail`, as Acrobat does). If any check fails it writes nothing and exits 1.
2. Only then does it fill the signature's validity layers, a tick and "Signature
   valid" in place of the "?", the way Acrobat displays a verified signature.
3. Ghostscript flattens the result, keeping images lossless at full resolution, like
   `print-to-pdf`.

Like a print from Acrobat, the output has no digital signature left: the tick is a
picture of a check made on this machine. Anyone who needs proof must check the
original signed PDF, or the issuer's own online verification.

The script runs through `uv run --script`, which installs its Python dependencies
(`pyhanko`, `pikepdf`, `certifi`, declared inline in the script) into a cached
environment on first use. Needs `uv` and `ghostscript` (both in the Brewfile).

### Trust roots

`signed-print` trusts only the self-signed root certificates in
`~/.local/share/signed-print/trust/` (`.crt` or `.pem`, PEM or DER). It ignores
the macOS Keychain and Acrobat's trust list. Other certificates there are treated as
intermediates: they help build a chain offline, but trust nothing by themselves.
Missing intermediates are downloaded from each certificate's CA Issuers link.

This repo is public, so it ships no roots: which CAs to trust is a personal choice.
Keep them in a private stow package and point `SIGNED_PRINT_TRUST_REPO` at it, for
example in a private shell file:

```bash
export SIGNED_PRINT_TRUST_REPO="$HOME/.dotfiles-private/signed-print"
# package layout: signed-print/.local/share/signed-print/trust/<ca>.crt
```

Without it, `--add-root` saves straight into `~/.local/share/signed-print/trust/`
on this machine only.

### Trusting a new issuer

When a PDF fails with `integrity: intact` but `trusted: NO`, the signer's CA is
unknown. (If integrity is `BROKEN`, stop: the file was altered.)

```bash
signed-print new.pdf --show-chain          # signer -> ... -> root, saves the root to ./<ca>.crt
signed-print --add-root ./<ca>.crt         # shows the fingerprint, asks, saves and stows it
signed-print new.pdf                       # now verifies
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
   confirmation (`--yes` skips the prompt), and writes the root as `<ca>.crt` into
   `$SIGNED_PRINT_TRUST_REPO`, then restows that package. Commit it there to use it
   on your other Macs, and run `stow --no-folding signed-print` on them after pulling.

## Removal

```bash
launchctl bootout gui/$(id -u)/local.guna.print-to-pdf
lpadmin -x Print_to_PDF
cd ~/.dotfiles && stow -D printer
```
