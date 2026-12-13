<!-- markframe:start -->
<p align="center">
  <picture><source media="(prefers-color-scheme: dark)" srcset="./brand/readme/hero.svg"/><source media="(prefers-color-scheme: light)" srcset="./brand/readme/hero-light.svg"/><img src="./brand/readme/hero.svg" width="100%" alt="twister -- Permute brand labels, zero external deps."/></picture>
</p>

<p align="center">
  <a href="#quick-start"><picture><source media="(prefers-color-scheme: dark)" srcset="./brand/readme/nav-quick-start.svg"/><source media="(prefers-color-scheme: light)" srcset="./brand/readme/nav-quick-start-light.svg"/><img src="./brand/readme/nav-quick-start.svg" alt="Quick Start"/></picture></a>&nbsp;
  <a href="#documentation"><picture><source media="(prefers-color-scheme: dark)" srcset="./brand/readme/nav-documentation.svg"/><source media="(prefers-color-scheme: light)" srcset="./brand/readme/nav-documentation-light.svg"/><img src="./brand/readme/nav-documentation.svg" alt="Documentation"/></picture></a>&nbsp;
  <a href="#layout"><picture><source media="(prefers-color-scheme: dark)" srcset="./brand/readme/nav-layout.svg"/><source media="(prefers-color-scheme: light)" srcset="./brand/readme/nav-layout-light.svg"/><img src="./brand/readme/nav-layout.svg" alt="Layout"/></picture></a>&nbsp;
  <a href="#notes"><picture><source media="(prefers-color-scheme: dark)" srcset="./brand/readme/nav-notes.svg"/><source media="(prefers-color-scheme: light)" srcset="./brand/readme/nav-notes-light.svg"/><img src="./brand/readme/nav-notes.svg" alt="Notes"/></picture></a>&nbsp;
  <a href="diff/README.md"><picture><source media="(prefers-color-scheme: dark)" srcset="./brand/readme/nav-diff-harness.svg"/><source media="(prefers-color-scheme: light)" srcset="./brand/readme/nav-diff-harness-light.svg"/><img src="./brand/readme/nav-diff-harness.svg" alt="Diff Harness"/></picture></a>
</p>

<p align="center">
  <a href="#quick-start"><picture><source media="(prefers-color-scheme: dark)" srcset="./brand/readme/card-clean-generate-detect-parity.svg"/><source media="(prefers-color-scheme: light)" srcset="./brand/readme/card-clean-generate-detect-parity-light.svg"/><img src="./brand/readme/card-clean-generate-detect-parity.svg" width="48.8%" alt="Clean Generate &lt;-&gt; Detect Parity"/></picture></a>&nbsp;
  <a href="#layout"><picture><source media="(prefers-color-scheme: dark)" srcset="./brand/readme/card-combosquats-homophones.svg"/><source media="(prefers-color-scheme: light)" srcset="./brand/readme/card-combosquats-homophones-light.svg"/><img src="./brand/readme/card-combosquats-homophones.svg" width="48.8%" alt="Combosquats &amp; Homophones"/></picture></a>
</p>

---
<!-- markframe:end -->

Typosquat **permutation generation** for Go — **hand it a label and it enumerates
the look-alikes a squatter might register**, pure standard library, no
dependencies. It is the counter to the sibling `snare`: where `snare` *detects* a
near-miss, twister *generates* the candidates. snare ↔ twister, detect ↔ generate —
the same edit-distance space, walked in opposite directions.

<!-- markframe:block:twister-pipeline:start -->
<p align="center">
  <picture><source media="(prefers-color-scheme: dark)" srcset="./brand/readme/diagram-twister-pipeline.svg"/><source media="(prefers-color-scheme: light)" srcset="./brand/readme/diagram-twister-pipeline-light.svg"/><img src="./brand/readme/diagram-twister-pipeline.svg" width="100%" alt="TWISTER PERMUTATION PIPELINE -- SEED → FUZZERS → FILTER → VARIANTS"/></picture>
</p>
<!-- markframe:block:twister-pipeline:end -->

Every edit-based fuzzer makes exactly one edit, so each variant is one
Damerau-Levenshtein step from the seed — and `snare` detects it as a near-miss, a
clean generate → detect round-trip (see [diff/](diff/)).

An opt-in v0.2 layer adds four **multi-edit** fuzzers — combosquat
(`paypal-login`), aggressive multi-substitution (`p4yp4l`), multi-character
homoglyphs (`rn`→`m`), and homophones (`ph`↔`f`). All are off by default —
combosquat and aggressive are data-gated on an `Options` field (like `tld-swap`),
multi-homoglyph and homophone emit unconditionally so you enable them by name — and
every `Variant` is tagged with its `EditCount` so the tight dist-1 core `Permute`
returns stays exactly that.

```go
// combosquat and aggressive are gated on their Options field, like tld-swap:
twister.PermuteWith("paypal", twister.Options{
    Words:    []string{"login", "secure"},   // → paypal-login, secure-paypal, paypallogin, …
    MaxEdits: 2,                              // → p4yp4l, … (aggressive multi-substitution)
})
// multi-homoglyph and homophone emit unconditionally, so name them explicitly:
twister.PermuteWith("corn", twister.Options{Fuzzers: []string{"multi-homoglyph", "homophone"}})
// → com (rn→m, EditCount 2) · korn (c→k, EditCount 1)
```

<!-- markframe:block:sec-quickstart:start -->
<a id="quick-start"></a>
<p align="center">
  <picture><source media="(prefers-color-scheme: dark)" srcset="./brand/readme/section-sec-quickstart.svg"/><source media="(prefers-color-scheme: light)" srcset="./brand/readme/section-sec-quickstart-light.svg"/><img src="./brand/readme/section-sec-quickstart.svg" width="100%" alt="01 -- Quick Start"/></picture>
</p>
<!-- markframe:block:sec-quickstart:end -->

```go
for _, v := range twister.Permute("paypal") {
    fmt.Println(v.Name, v.Fuzzer)   // sorted by name: papyal transposition · paypa1 homoglyph · paypall repetition · …
}

// select techniques and supply a TLD list for tld-swap (twister ships none):
twister.PermuteWith("paypal", twister.Options{
    Fuzzers: []string{"homoglyph", "tld-swap"},
    TLDs:    []string{"com", "net", "co"},
})   // paypal.com, paypal.net, paypal.co, pаypal (Cyrillic a), …
```

```sh
go run ./app/twister permute paypal                     # variant per line: label⇥variant⇥fuzzer⇥editcount
go run ./app/twister permute -f homoglyph,omission paypal
go run ./app/twister permute -words login,secure -maxedits 2 paypal   # combosquat + aggressive
printf 'paypal\ngoogle\n' | go run ./app/twister permute -tld com,net
```

<!-- markframe:block:sec-docs:start -->
<a id="documentation"></a>
<p align="center">
  <picture><source media="(prefers-color-scheme: dark)" srcset="./brand/readme/section-sec-docs.svg"/><source media="(prefers-color-scheme: light)" srcset="./brand/readme/section-sec-docs-light.svg"/><img src="./brand/readme/section-sec-docs.svg" width="100%" alt="02 -- Documentation"/></picture>
</p>
<!-- markframe:block:sec-docs:end -->

- **Start here** — [docs/introduction.md](docs/introduction.md) ·
  [docs/executive-summary.md](docs/executive-summary.md)
- **Deep dive** — [docs/architecture.md](docs/architecture.md)
- **Operations** — [docs/userguide.md](docs/userguide.md)
- **Examples** — [example/README.md](example/README.md)

<!-- markframe:block:sec-layout:start -->
<a id="layout"></a>
<p align="center">
  <picture><source media="(prefers-color-scheme: dark)" srcset="./brand/readme/section-sec-layout.svg"/><source media="(prefers-color-scheme: light)" srcset="./brand/readme/section-sec-layout-light.svg"/><img src="./brand/readme/section-sec-layout.svg" width="100%" alt="03 -- Layout"/></picture>
</p>
<!-- markframe:block:sec-layout:end -->

| File | Purpose |
|---|---|
| [twister.go](twister.go) | `Variant`, `Options`, `Permute`/`PermuteWith`, the fuzzer registries and dedup/sort dispatch, `FuzzerNames`/`ExtendedFuzzerNames` |
| [fuzzers.go](fuzzers.go) | the twelve single-edit core fuzzers (edit-based + data-backed) plus `tld-swap`, and the rune-edit helpers |
| [extended.go](extended.go) | the four opt-in multi-edit fuzzers (combosquat, aggressive, multi-homoglyph, homophone) and their helpers |
| [tables.go](tables.go) | the five embedded tables: QWERTY adjacency, homoglyph, leet numeral, multi-homoglyph, and homophone |
| [doc.go](doc.go) | package doc — the name metaphor (generates, not detects) and the pure-generation scope |
| [app/twister/](app/twister/main.go) | the CLI — `permute` · `version` |
| [diff/](diff/README.md) | the twister ↔ snare differential harness (nested module, keeps the root zero-dep) |

<!-- markframe:block:sec-notes:start -->
<a id="notes"></a>
<p align="center">
  <picture><source media="(prefers-color-scheme: dark)" srcset="./brand/readme/section-sec-notes.svg"/><source media="(prefers-color-scheme: light)" srcset="./brand/readme/section-sec-notes-light.svg"/><img src="./brand/readme/section-sec-notes.svg" width="100%" alt="04 -- Notes"/></picture>
</p>
<!-- markframe:block:sec-notes:end -->

- Go module `github.com/netstar-labs/twister`. **Standard library only** — no
  dependencies. Build standalone with `GOWORK=off`. The data-backed fuzzers use
  small embedded tables, not third-party packages.
- twister operates on the **registrable label**: the caller splits a domain into
  label + eTLD (normalize / lowercase / IDNA first), permutes the label, and
  supplies its own TLD list for `tld-swap`.
- **Pure generation, network-free.** No resolution, registration, scoring, or
  enrichment — that networked half is a consumer's job; see
  [docs/architecture.md](docs/architecture.md) § "Deliberately out (YAGNI)".

---

<div align="center">

<sub>Visual modules rendered with [markframe](https://github.com/grassclaw/markframe)</sub>

</div>
