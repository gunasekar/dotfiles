# pdfverify

Verifies a signed PDF's signatures against roots you trust, and with `--stamp` writes
a copy stamped as verified, the way printing from Acrobat would, without Acrobat.

## Commands

```bash
pdfverify FILE.pdf                         # verify only, writes nothing
pdfverify FILE.pdf --stamp                 # verify, then write ~/Downloads/<name>_verified_<timestamp>.pdf
pdfverify FILE.pdf -o OUT.pdf              # verify, then write OUT.pdf (-o implies --stamp)
pdfverify FILE.pdf --password SECRET       # password-protected PDFs
pdfverify FILE.pdf --revocation hard-fail  # fail if revocation can't be checked
pdfverify --add-root ROOT.cer [--yes]      # trust a root downloaded from the CA's official site
```

| Exit code | Meaning |
| --- | --- |
| `0` | Every signature is valid |
| `2` | Valid only as of the signing time: a certificate has since expired |
| `1` | Anything else: altered, untrusted, password needed, ... |

## What it checks

Every signature, with [pyHanko](https://github.com/MatthiasValvekens/pyHanko):

| Check | Fails when |
| --- | --- |
| Integrity | Any signed byte changed ("BROKEN, the file was altered") |
| Changes after signing | A later revision changes content or structure. Extra signatures, form filling, comments and validation data are allowed and reported |
| Trust | The signer's chain doesn't reach a root in `~/.local/share/pdfverify/trust/`, a link's signature doesn't verify, or the root is outside its validity dates |
| Validity and revocation | A certificate is expired or revoked |

The report names the root that vouched for each signature, with its fingerprint, and
says whether the signing time is a trusted timestamp or only claimed by the signer.

**Revocation** (OCSP/CRL) by default tolerates an unreachable server (`soft-fail`, as
Acrobat does). When a lookup fails, the report ends with a note saying so.
`--revocation hard-fail` makes it fail instead.

**Expired certificates.** Signer certificates last a year or two, and a document
outlives them. When a certificate has expired since signing, `pdfverify` checks the
signature as of its signing time instead, reports
`VALID AS OF SIGNING TIME, CERTIFICATE NOW EXPIRED` with a warning, and exits `2`.
`--stamp` asks before stamping such a document, and doesn't stamp it without a
terminal. Whether to rely on it is up to you.

## Trust

Trust is per machine: whoever runs `pdfverify` decides which roots that Mac trusts.
No repo ships or syncs them. It trusts only the self-signed roots in
`~/.local/share/pdfverify/trust/` (`.crt` or `.pem`, PEM or DER), and ignores the
macOS Keychain and Acrobat's trust list. Other certificates there only help build
chains offline. To stop trusting a root, delete its file.

Nothing inside a PDF can prove a root genuine: a root signs itself. So when a
signature is intact but its root isn't trusted, and `pdfverify` runs in a terminal,
it shows what you need to decide and asks:

```text
Signature 1 (A. SIGNER): the signer's root is not trusted on this Mac.
  Chain, with each link's signature checked:
    A. SIGNER                  ✓ signed by ↓    (embedded in PDF)
    Example Sub CA 2022        ✓ signed by ↓    (downloaded: https://ca.example/...)
    Example CA 2022            ✓ signed by ↓    (downloaded: https://ca.example/...)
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
  key above it, and the root's self-signature too. A tampered file, a chain that
  doesn't link up, or a root outside its validity dates is never offered.
- **Only independent sources are suggested.** Everything inside the PDF is controlled
  by whoever made it, so links found there are shown as "downloaded", never as places
  to verify. The independent checks are Apple's root store (a *different*
  certificate there under the same name blocks the offer) and a short built-in list
  of official publishers (`KNOWN_PUBLISHERS` in the script, CCA India for now).
- **y** saves the root and verifies again. **N**, or no terminal, changes nothing.

`--add-root FILE` is the cautious route: download the root from the CA's official
site yourself and hand it over. It shows the same details and checks, refuses
anything that isn't a valid, in-date, self-signed root, and asks first.

## Stamping

With `--stamp`, and only when every signature is valid:

1. It fills the signature's validity layers with a tick and "Signature valid" in
   place of the "?", as Acrobat displays a verified signature. Signatures without
   those layers keep their appearance, as in an Acrobat print.
2. It flattens the signature boxes into the page with qpdf (through pikepdf) and
   drops the signature fields. Everything else, page images included, is copied
   unchanged. The copy is never password-protected, even if the original was.

The output has no digital signature left: the tick is a picture of a check made on
this machine. Anyone who needs proof must check the original signed PDF, or the
issuer's own online verification.

## Requirements

Only `uv`. The script runs through `uv run --script`, which on first use downloads a
Python and the libraries declared inline in the script into uv's own cache, isolated
from the rest of the system: about 75 MB for Python and 65 MB for the libraries
(pyHanko, cryptography, aiohttp, pikepdf with qpdf, lxml, Pillow, certifi), measured
on macOS arm64. It needs internet access on first run, and to fetch intermediates
and revocation data.

## Standalone use

It's one self-contained file, so it works on any Mac (or Linux) with `uv`, without
the rest of these dotfiles:

```bash
brew install uv            # Linux: https://docs.astral.sh/uv/getting-started/installation/
mkdir -p ~/.local/bin
curl -fsSL https://raw.githubusercontent.com/gunasekar/dotfiles/main/pdfverify/.local/bin/pdfverify \
  -o ~/.local/bin/pdfverify
chmod +x ~/.local/bin/pdfverify
```

`~/.local/bin` must be on `PATH` (`export PATH="$HOME/.local/bin:$PATH"` in
`~/.zshrc`). Each user starts with no trusted roots. On Linux the Apple root-store
check shows "not checked (not macOS)".

To remove it: `rm -r ~/.local/bin/pdfverify ~/.local/share/pdfverify`, then
`uv cache clean` (and `uv python uninstall --all` if nothing else uses uv's Pythons).

## Compared with poppler's `pdfsig`

`pdfsig` checks the same cryptography, and can report "Certificate is Trusted", but
only after you import the root and every intermediate into an NSS database with
`certutil` and pass `-nssdir`. Its `-aia` option didn't fetch missing intermediates
when tested. `pdfverify` adds a plain-file trust folder, downloads missing
intermediates, the guided trust decision, expiry handling, one exit code, and
`--stamp`.
