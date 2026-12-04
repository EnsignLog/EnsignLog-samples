# EnsignLog — sample certificates

EnsignLog keeps a dated, cryptographically sealed archive of the official MiCA registers of crypto-asset service providers (CASPs) in the EU/EEA: the ESMA interim MiCA register and the national registers published by the competent authorities. It captures them four times a day and answers one question with evidence:

> Was this entity authorised for this service, in this country, on this date, according to what could be known at a given moment?

This repository contains three sample certificates generated from real captures. Each one can be verified offline, without contacting EnsignLog.

## Verify a sample in two minutes

```bash
pip install cryptography
unzip samples/<sample>.zip -d sample
cd sample
python verify.py
```

It must print `RESULT: VERIFIED`. Change any byte of any file in the package and run it again: it reads `RESULT: NOT VERIFIED`.

`verify.py` checks the Ed25519 signature of the package manifest, the SHA-256 of every file, and the Merkle path of each official source file to the signed root of the day it was captured. To check the signing key independently, compare `ed25519.pub` in the package with the key published at [EnsignLog-public/keys/ed25519.pub](https://github.com/EnsignLog/EnsignLog-public/blob/main/keys/ed25519.pub). The daily roots are published in the same repository and anchored in Bitcoin with [OpenTimestamps](https://opentimestamps.org) (`ots verify roots/<day>.root.ots`).

## Samples

| Package | Entity | Home country | National register | Evidence level |
|---|---|---|---|---|
| `samples/ensignlog_sample_trade_republic.zip` | Trade Republic Bank GmbH | DE | BaFin | B |
| `samples/ensignlog_sample_coinhouse.zip` | COINHOUSE SAS | FR | AMF | A |
| `samples/ensignlog_sample_criptan.zip` | CRIPTAN TRADE S.L. | ES | CNMV | A |

Each sample answers the question for 2 December 2026, according to what could be known on that day. Trade Republic is level B because ESMA and BaFin publish different authorisation dates (24 and 28 April 2025); the certificate shows both.

Each package opens with `CERTIFICATE.html`, the answer on one page. `certificate.json` carries the same content for machines.

## What a certificate contains

| File | Content |
|---|---|
| `CERTIFICATE.html`, `certificate.json` | The question, the answer of ESMA and of the national register, the evidence level and its reason |
| `original_sources/` | The official files exactly as captured |
| `source_manifest.json` | Capture circumstances of each file: URL, time, HTTP headers, SHA-256 |
| `transformations.json` | Parsers, versions and normalisations applied |
| `merkle_proof.json`, `roots/` | Path of each file to the signed daily root, the root signature and its OpenTimestamps proof |
| `package_manifest.json`, `signature.ed25519` | SHA-256 of every file in the package, signed with Ed25519 |
| `verify.py` | The independent verifier |

## Evidence levels

The level measures how well the answer is supported. It does not rate the entity.

| Level | Meaning |
|---|---|
| A | Two or more official sources included, concordant, with evidence sealed by EnsignLog |
| B | One official source, or several with a minor difference (for example, different authorisation dates), sealed and recent |
| C | Reconstructed evidence (third-party copy) or days not yet sealed |
| D | Contradictory sources, or a source not reconfirmed for more than 30 days |
| E | Insufficient evidence |

## Scope and limits

- A certificate describes what the official sources published and when EnsignLog observed it. It is not legal advice and does not replace consulting the competent authority.
- A timestamp proves that data existed before a given moment. On its own it does not prove that the data is the authentic official document; that is why each package keeps the URL, time and headers of every download.
- Only sources whose commercial re-use is confirmed are included. Other registers may be consulted, but their content is not included; the certificate says so explicitly.
- EnsignLog's own captures start on 30 November 2026. Earlier ESMA history is reconstructed from a public third-party copy and is marked as such in every certificate that uses it.

## Sources

- ESMA, [interim MiCA register](https://www.esma.europa.eu/esmas-activities/digital-finance-and-innovation/markets-crypto-assets-regulation-mica). Source: ESMA. ESMA does not endorse this work.
- National registers included in these samples: BaFin (DE), AMF (FR), CNMV (ES).
- [GLEIF](https://www.gleif.org) LEI data (CC0).

## Contact

- Website: [ensignlog.com](https://ensignlog.com)
- Email: [info@ensignlog.com](mailto:info@ensignlog.com)

EnsignLog is a product of EMERGE.

## Licence

`verify.py` is released under the MIT licence. The sample certificates are provided for evaluation. The underlying official data belongs to the respective authorities.
