# License

The dataset published in this repository (`eu-tax-dataset.json`, the
`by-section/` files and the release assets) is licensed under the **PolyForm
Internal Use License 1.0.0**:
https://polyformproject.org/licenses/internal-use/1.0.0/

In short: you may use the dataset for your own internal business purposes —
**including commercial use**, such as computing the VAT on your own sales.
What you may not do is distribute it: reselling the dataset, redistributing
it, bundling it into a product you ship, or providing it (or a rate-lookup
service over it) to third parties all require a separate commercial license
from Cbox. Open an issue in this repository to get in touch.

To be concrete about the line: charging your customers invoices whose VAT
amounts you computed using this dataset is internal use and fine; giving your
customers the rates themselves — as data, an API, or a feature of your
product — is distribution and is not covered.

Notes, stated honestly:

- **The underlying rates are freely reusable, and we do not claim otherwise.**
  They come from the European Commission's Taxes in Europe Database, and reuse
  of Commission documents — including for commercial purposes — is permitted
  under Decision 2011/833/EU. If you want the raw rates without these terms,
  the `VatRetrievalService` is public and this repository's sibling pipeline
  shows exactly how to call it.

  What these terms bind is **this compilation as published**: its selection,
  structure, the resolution of the source's ambiguities, and the provenance
  trail that says which is which. Within the EU/EEA that compilation is
  additionally protected by the sui generis database right.

- **The dataset is provided as is, without warranty.** Every band records
  whether it came straight from the source or was resolved by a stated
  determination, precisely so you can check the call rather than take it. VAT
  determination remains your responsibility, and a determination you disagree
  with is one you can see and override.
