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
pdfverify certificate.pdf                 # verify only, never writes a file
pdfverify certificate.pdf --stamp         # verify, then write ~/Downloads/certificate_verified_<stamp>.pdf
pdfverify certificate.pdf -o out.pdf      # same, to out.pdf (-o implies --stamp)
pdfverify locked.pdf --password secret    # password-protected PDFs
pdfverify certificate.pdf --revocation hard-fail
pdfverify --add-root CCAIndia2022.cer     # trust a root you downloaded from the CA's site
```

Exit codes: `0` every signature is valid, `2` valid only as of the signing time
because a certificate has since expired, `1` anything else.

### What it checks

Every signature, with [pyHanko](https://github.com/MatthiasValvekens/pyHanko):

| Check | Fails when |
|---|---|
| Integrity | Any signed byte changed ("BROKEN, the file was altered") |
| Changes after signing | A later revision changes content or structure. Extra signatures, form filling, comments and validation data are allowed and reported |
| Trust | The signer's chain doesn't reach a root in `~/.local/share/pdfverify/trust/`, a link's signature doesn't verify, or the root is outside its validity dates |
| Validity and revocation | A certificate is expired or revoked. Revocation (OCSP/CRL) by default tolerates an unreachable server (`soft-fail`, as Acrobat does) |

The report names the root that vouched for each signature, with its fingerprint, and
whether the signing time is a trusted timestamp or only claimed by the signer.

**Expired certificates.** Signer certificates last a year or two, and a document
outlives them. When a certificate has expired since signing, `pdfverify` checks
the signature as of its signing time instead, and says so:

```text
Signature 1: VALID AS OF SIGNING TIME, CERTIFICATE NOW EXPIRED
  warning:    Bob's certificate expired on 2028-07-20. The signature checks out as of
              2026-12-11, the signing time it claims, which no timestamp proves.
              Verify it further before relying on it, ...
```

It exits `2`, and `--stamp` asks before stamping such a document (and doesn't
stamp it when run without a terminal). Deciding whether to rely on it is up to you.

### Stamping

With `--stamp`, and only when every signature is valid:

1. It fills the signature's validity layers, a tick and "Signature valid" in place of
   the "?", the way Acrobat displays a verified signature. Signatures without those
   layers keep their appearance, as in an Acrobat print.
2. It flattens the signature boxes into the page with qpdf (through pikepdf) and
   drops the signature fields. Everything else, page images included, is copied
   unchanged, so outside the signature boxes the copy renders exactly like the
   original. The copy is never password-protected, even if the original was.

Like a print from Acrobat, the output has no digital signature left: the tick is a
picture of a check made on this machine. Anyone who needs proof must check the
original signed PDF, or the issuer's own online verification.

### Requirements

Only `uv` (in the Brewfile). The script runs through `uv run --script`, which on
first use downloads a Python and the libraries declared inline in the script into
uv's own cache, isolated from the rest of the system. Measured on macOS arm64:
about 75 MB for the Python and 65 MB for the libraries (pyHanko and
pyhanko-certvalidator, cryptography, aiohttp, pikepdf with qpdf, lxml, Pillow,
certifi). `uv cache clean` and `uv python uninstall` remove them again. It doesn't
need Ghostscript.

### Using pdfverify without these dotfiles

`pdfverify` is one self-contained file, so it works on any Mac (or Linux) with `uv`,
without the rest of this repo or the Print to PDF printer:

```bash
brew install uv            # Linux: see https://docs.astral.sh/uv/getting-started/installation/
mkdir -p ~/.local/bin
curl -fsSL https://raw.githubusercontent.com/gunasekar/dotfiles/main/printer/.local/bin/pdfverify \
  -o ~/.local/bin/pdfverify
chmod +x ~/.local/bin/pdfverify
pdfverify some-signed.pdf  # needs ~/.local/bin on PATH
```

If `~/.local/bin` isn't on `PATH`, add `export PATH="$HOME/.local/bin:$PATH"` to
`~/.zshrc`. The first run downloads Python and the libraries (about 140 MB, a few
seconds) and needs internet access; later runs reuse them. Each user starts with no
trusted roots and decides on the first signature they verify. On Linux the Apple
root-store check shows "not checked (not macOS)".

To remove it: `rm ~/.local/bin/pdfverify`, `rm -r ~/.local/share/pdfverify`, then
`uv cache clean` (and `uv python uninstall --all` if nothing else uses uv's Pythons).

### Compared with poppler's `pdfsig`

`pdfsig` (already installed) checks the same cryptography, and can report
"Certificate is Trusted", but only after you import the root and every intermediate
into an NSS database with `certutil` and pass `-nssdir`. Its `-aia` option did not
fetch this certificate's missing intermediates when tested. `pdfverify` adds a
plain-file trust folder, downloads missing intermediates, the guided trust
decision below, expiry handling, a single exit code, and `--stamp`.

### Trust roots

Trust is per machine: whoever runs `pdfverify` decides which roots that Mac trusts.
No repo ships or syncs them. `pdfverify` trusts only the self-signed root
certificates in `~/.local/share/pdfverify/trust/` (`.crt` or `.pem`, PEM or DER), and
ignores the macOS Keychain and Acrobat's trust list. Other certificates there are
treated as intermediates: they help build a chain offline, but trust nothing by
themselves. To stop trusting a root, delete its file.

Nothing can prove a root genuine from inside a PDF: a root signs itself. The
decision is yours, and the tool's job is to give you what you need to make it.

### Trusting a new issuer

When a signature is intact but its root isn't trusted, and `pdfverify` runs in a
terminal, it shows the chain and the root and asks:

```text
Signature 1 (NANDA KUMAR): the signer's root is not trusted on this Mac.
  Chain, with each link's signature checked:
    NANDA KUMAR                ✓ signed by ↓    (embedded in PDF)
    Verasys Sub CA 2022        ✓ signed by ↓    (downloaded: https://www.vsign.in/...)
    Verasys CA 2022            ✓ signed by ↓    (downloaded: https://www.vsign.in/...)
    CCA India 2022             ✓ self-signed    (downloaded: http://www.cca.gov.in/...)  ⚠ plain http

  Root to decide on:
    Name:            Common Name: CCA India 2022, Organization: India PKI, Country: IN
    Valid:           2022-02-02 → 2042-02-02
    SHA-256:         9A:3F:D3:17:...:4C:D8
    SHA-1:           A7:9E:41:38:...:69:91
    Self-signature:  ✓ valid

  Independent checks:
    macOS system roots:  not present
    Known publisher:     Controller of Certifying Authorities (CCA), Government of India
                         https://www.cca.gov.in/root_certificate.html
                         Download the certificate there and compare its SHA-256.

  Trusting this root accepts every signature issued under it.
  Trust it on this Mac? [y/N]
```

- **The chain is checked first.** Each certificate's signature is verified with the
  key above it, and the root's self-signature too. A chain that doesn't link up, a
  tampered file, or a root outside its validity dates is never offered.
- **Only independent sources are suggested.** Everything inside the PDF and its
  certificates is controlled by whoever made the file, so links found there are
  shown as "downloaded from", never as places to verify. The two independent checks
  are Apple's root store (if the root is there with the same fingerprint, Apple
  trusts it, and a *different* certificate under the same name blocks the offer)
  and a short built-in list of official publishers (`KNOWN_PUBLISHERS` in the
  script, CCA India for now).
- **y** saves the root to `~/.local/share/pdfverify/trust/` and verifies again.
  **N**, or no terminal (a script), leaves trust unchanged and the check fails.

`--add-root FILE` is the cautious route: download the root from the CA's official
site yourself and hand it over. It shows the same root details and independent
checks, refuses anything that isn't a valid, in-date, self-signed root, and asks
(`--yes` skips the prompt). No PDF is needed.

## Removal

```bash
launchctl bootout gui/$(id -u)/local.guna.print-to-pdf
lpadmin -x Print_to_PDF
cd ~/.dotfiles && stow -D printer
```
