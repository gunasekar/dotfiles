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
(`pyhanko`, `pikepdf`, declared inline in the script) into a cached environment on
first use. Needs `uv` and `ghostscript` (both in the Brewfile).

### Trust roots

`trust/` holds public CA certificates in PEM form, named `.crt` because the repo's
`.gitignore` excludes `*.pem`. Self-signed ones are trust anchors.
The rest are intermediates, bundled so verification works offline.

| File | Certificate | Source |
|---|---|---|
| `cca-india-2022.crt` | CCA India 2022 (root of Indian e-signatures) | cca.gov.in root certificate page. Same key as in Acrobat's trust list |
| `verasys-ca-2022.crt` | Verasys CA 2022 | AIA URL in the sub-CA certificate |
| `verasys-sub-ca-2022.crt` | Verasys Sub CA 2022 | AIA URL in the signer's certificate |

To trust another issuer, add its root as a `.crt` here. Check the fingerprint against
the CA's official site before adding it: a root here makes the script accept
anything that CA signs.

## Removal

```bash
launchctl bootout gui/$(id -u)/local.guna.print-to-pdf
lpadmin -x Print_to_PDF
cd ~/.dotfiles && stow -D printer
```
