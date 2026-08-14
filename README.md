# Cbox EU Tax Dataset

A single versioned JSON dataset of EU VAT rates for all **27 member states**,
compiled from the European Commission's Taxes in Europe Database (TEDB) with
per-band provenance: the standard rate, the reduced bands, and — for every
band — whether the Commission gave one answer or whether one was chosen from
several, and on what grounds.

The dataset is produced by Cbox's ETL pipeline (closed source) and published
here on every real change.

## Getting the data

```bash
# latest release
gh release download -R cboxdk/eu-tax-dataset --pattern 'eu-tax-dataset.json*'
shasum -a 256 -c eu-tax-dataset.json.sha256
```

or fetch the files from this repository at a release tag. Releases are
semver-tagged; see [Versioning](#versioning).

**Pin a tag.** `main` moves, and a rate that changes underneath a running
system is the failure this dataset exists to prevent.

## What's inside

```
manifest.json             schemaVersion, per-section sha256, contentHash
by-section/rates.json     member state -> dated windows
by-section/rates.json.gz
```

A window, for one member state:

```json
{
  "standard": "21",
  "bands": {
    "FOODSTUFFS": { "rate": "6", "basis": "source" },
    "PHARMACEUTICAL_PRODUCTS": {
      "rate": "2.1",
      "basis": "determination",
      "why": "CGI art. 281 octies — …",
      "competing": ["5.5", "10"]
    }
  },
  "undecided": { "RESTAURANT": ["12", "21"] },
  "effectiveFrom": "2026-08-14",
  "effectiveTo": null,
  "situationOn": "2026-08-14"
}
```

`basis` is the point of the whole thing. A **`source`** band decided nothing —
TEDB carried exactly one rate. A **`determination`** band decided a great deal,
and the reason and the rates *not* chosen travel with it so you can check the
call rather than take it.

## Rules you must honor

- **`undecided` is not the same as absent, and confusing them is the mistake
  this format exists to prevent.** A category *absent* from both `bands` and
  `undecided` is settled: the state does not rate it, and the standard rate
  applies. A category *in* `undecided` is one the state rates several ways
  with nothing to resolve which — the standard rate is the safe fallback, but
  it is a place where your own product knowledge can do better than we can.

- **A category with no band is not 0%.** It means the standard rate applies.
  Reading a missing band as zero VAT is the single most expensive way to
  misuse this file.

- **Rates are strings, and they are exact.** `"2.1"`, not `2.1` — because a
  float cannot hold every rate exactly and an invoice has to. Parse them as
  decimals, not as doubles.

- **Categories are TEDB's identifiers, and member states split them at
  different granularities.** France carries no `BOOKS` category at all;
  printed books sit under `LOAN_LIBRARIES`. A consumer mapping its own product
  taxonomy has to try several identifiers per country, and must never invent
  one that is not there.

- **History starts where this dataset starts.** TEDB answers what a rate *is*
  as at a date you name; it cannot be asked what a rate *was*. Dated windows
  therefore accumulate by comparing successive publications. A window with no
  `effectiveTo` is the current state of the law.

- **This dataset is not tax advice.** The provenance trail exists so you can
  verify against — or fetch — the Commission's own service where it matters.

## Versioning

- **Patch** releases are data refreshes (a member state changed a rate).
- **Minor** releases add coverage or fields. **Additive changes are not
  breaking** — new fields or categories do not bump `schemaVersion`, and
  consumers MUST ignore fields they do not recognize.
- **Major** releases bump `schemaVersion`: fields removed, renamed, or
  reinterpreted.

`CHANGELOG.md` carries the full history.

## License

Free for your own internal business use — **commercial included** — under the
[PolyForm Internal Use License 1.0.0](https://polyformproject.org/licenses/internal-use/1.0.0/);
see [LICENSE.md](LICENSE.md). Computing the VAT on your own sales is covered.
Distributing the dataset — reselling it, bundling it into a product, or
offering it (or a rate-lookup service over it) to third parties — requires a
commercial license from Cbox; open an issue to get in touch.

The underlying rates come from the Commission and are freely reusable under
Decision 2011/833/EU. These terms bind this compilation, not the facts in it.
