# Digital Services Act (DSA) Tracker — File 2020/0361 (COD)

A personal, open tracker for the EU **Digital Services Act**, adopted as [Regulation (EU) 2022/2065](http://data.europa.eu/eli/reg/2022/2065/oj). It sets rules for
online services that carry other people's content: liability, notices, advertising, recommender systems, minors, marketplaces, and extra
duties for very large platforms. The tracker follows how the act is applied, explained and enforced, and how it fits with the GDPR.

> **Built from the [EU legislative-tracker template](https://github.com/frankdevlabs/eu-legislative-tracker-template).**
> The file this repo follows is set once in [`tracker.yaml`](tracker.yaml). The act is adopted, so the pages follow the
> **post-adoption profile** in the [reporting standard](docs/reporting-standard.md): who applies the law, not who negotiated it.

> **Scope.** This repo tracks **one file only: `2020/0361 (COD)`** — Commission proposal **COM(2020) 825 final** of 2020-12-15, now
> Regulation (EU) 2022/2065 — its application, and changes to it by other acts.
> It is **not** the EU Kids Act (`2026/0286`), the Digital Fairness Act (`2026/0356`), the digital omnibus (`2025/0360`), the Digital Markets
> Act or the AI Act. Of other files only the provisions that touch a DSA article are followed here.
> See [`tracker.yaml`](tracker.yaml) (`file_id` vs `keep_apart`).

**Current status (high level):** The DSA is **in force and not amended**. The Commission has fined **four services, together EUR 2.78 billion**,
the last one TikTok on **17 December 2026**. The EDPB guidelines on the GDPR and the DSA are **final** since **17 September 2026**. The
evaluation is open for comments until **22 January 2027**. Snapshot: **[`STATUS.md`](STATUS.md)**.

---

## How this repo is organised

The repo deliberately separates three layers so that links stay stable over time:

| Layer | Folder | What it is | Mutable? |
|---|---|---|---|
| **Primary sources** | [`sources/`](sources/) | Register of every official document, with links to authoritative copies | append-only |
| **Operative-text extracts** | [`extracts/`](extracts/) | Plain text: [`adopted/`](extracts/adopted/) is the text in force, [`implementation/`](extracts/implementation/) the level 2 acts, [`guidelines/`](extracts/guidelines/) the Commission guidelines, [`edpb/`](extracts/edpb/) the EDPB and EDPS, [`enforcement/`](extracts/enforcement/) decisions with a fine, [`court/`](extracts/court/) court cases, [`prior-law/`](extracts/prior-law/) the e-Commerce Directive, [`proposals/`](extracts/proposals/) pending files, [`transposition-nl/`](extracts/transposition-nl/) the Netherlands | versioned |
| **Analysis** | [`docs/`](docs/) | The human-readable analysis that links *to* the layers above | living |

### Navigation

- **[`STATUS.md`](STATUS.md)** — where the file stands right now (one screen).
- **[`TIMELINE.md`](TIMELINE.md)** — full chronology, every entry linked to a source.
- **[`docs/summary.md`](docs/summary.md)** — the plain-language summary.
- **[`docs/gdpr-interplay.md`](docs/gdpr-interplay.md)** — what the EDPB says about the GDPR and the DSA, per article.
- **[`docs/enforcement.md`](docs/enforcement.md)** — supervision per platform, fines and court cases.
- **[`docs/pipeline.md`](docs/pipeline.md)** — level 2 acts, guidelines, reports and planned steps, per stage.
- **[`docs/provisions/`](docs/provisions/)** — one page per subject.
- **[`docs/what-changed.md`](docs/what-changed.md)** — the rules before the DSA against the DSA, and what other proposals would add.
- **[`docs/netherlands.md`](docs/netherlands.md)** — the Dutch act, the ACM, the AP and pending bills.
- **[`docs/fault-lines.md`](docs/fault-lines.md)** — what is contested now, by whom and why it matters.
- **[`docs/stakeholders.md`](docs/stakeholders.md)** — positions of parties outside the institutions.
- **[`docs/institutional-positions.md`](docs/institutional-positions.md)** — who applies the act, and the pending files that touch it.
- **[`docs/instruments/related-instruments.md`](docs/instruments/related-instruments.md)** — amended and related law.
- **[`docs/reporting-standard.md`](docs/reporting-standard.md)** — how the status pages are written.
- **[`sources/README.md`](sources/README.md)** — the document register.
- **Dutch memo** (private; needs access) — [Memo DSA: stand van zaken 31 december 2026](https://claude.ai/artifact/5oMr7bV4ff6qe39S2VA1Mt).

---

## Linking conventions

1. **Relative links only.** Never link to `github.com/...` absolute URLs inside the repo — relative
   paths survive renames, forks and a move to a private mirror.
2. **Deep-link into extracts, not PDFs.** GitHub's PDF viewer does not support reliable
   `#page=` anchors, so to point at a specific article use the markdown extract's heading anchor,
   e.g. `extracts/adopted/REG-2022-2065_online-platforms-art19-28.md#article-28-1`.
3. **Source PDFs are committed in `sources/`.** The register also records the authoritative URL of each document. See
   [`NOTICE`](NOTICE) §2. The markdown extracts in [`extracts/`](extracts/) are the *linkable* working copies — link
   `extracts/...md#anchor`, not `sources/...pdf#page`.

## Naming convention for documents

`<INSTITUTIONAL-ID>_<short-description>_<ISO-date>.<ext>` — the stable document number first,
ISO date last, so chronological sort always works
(e.g. `REG-2022-2065_dsa_2022-10-19`).

## Contributing / adding a document

Open an issue using [`.github/ISSUE_TEMPLATE/new-document.md`](.github/ISSUE_TEMPLATE/new-document.md),
or run the `register-document` skill: it adds the entry to [`data/documents.yaml`](data/documents.yaml)
and regenerates the register row in [`sources/README.md`](sources/README.md). A draft or final implementing measure also gets a text
version; see the [guide](extracts/implementation/_TRANSCRIPTION_GUIDE.md).

---

## Reusing this template for another EU file

This repo was made from the [EU legislative-tracker template](https://github.com/frankdevlabs/eu-legislative-tracker-template).
To track a different file: *Use this template* → fill `tracker.yaml` → run `python3 bootstrap.py` →
follow the template's `SETUP.md`.

## Disclaimer & licence

This is a **personal project** published in a personal capacity. It is **not legal advice** and does
**not** represent the views of any employer. See **[`DISCLAIMER.md`](DISCLAIMER.md)**.

- Original analysis and commentary in this repo: licensed under **CC BY 4.0** — see [`LICENSE`](LICENSE).
- EU documents and third-party works are **not** covered by that licence — see [`NOTICE`](NOTICE).
