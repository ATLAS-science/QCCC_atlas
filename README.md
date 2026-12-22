# QCCC Authors Atlas

**Open the atlas: https://atlas-science.github.io/QCCC_atlas/**

A map of the people of **QCCC, the International Workshop on Quantum Classical Cooperative Computing**: a workshop on quantum and ordinary computers that solve one problem together.

- Every circle is a person who wrote a paper or gave a talk at QCCC.
- A line joins two people who wrote a paper together. A thicker line means more joint papers.
- People linked by a chain of co-authors (a co-author of a co-author, and so on) form a *group*.
  The colours show the largest groups.

Click a circle to see the person's QCCC papers and co-authors.
Type a name or a word of a title in the search box.

## A workshop with several hosts

QCCC has its own organizers and programme committee, but it met together with bigger conferences
(its *hosts*). It began in 2022 with IPDPS, met in 2023 with HPDC in Orlando, in 2024 with ICS in Kyoto, and in 2025 and 2026 with ISCA.

| Host | Conference | Years |
|---|---|---|
| IPDPS | IEEE International Parallel and Distributed Processing Symposium | 2022 |
| HPDC | ACM International Symposium on High-Performance Parallel and Distributed Computing | 2023 |
| ICS | ACM International Conference on Supercomputing | 2024 |
| ISCA | International Symposium on Computer Architecture | 2025-2026 |

In the [joint atlas of all conferences](https://zebozebo702.github.io/Atlas_Science/) the QCCC galaxy
lies partly inside the galaxies of its hosts, as much as its share of the editions held with each.

## What is inside

The papers and talks of every edition that could be found (see `data/workshops.yaml`). The exact numbers of the
current build are in [`data/stats.json`](data/stats.json).

- **Papers** come from dblp, which gives every author an id of their own: the workshop's
  part of a book shared with other workshops (found by the pages of the book's table of contents).
  The papers of 2023 come from the ACM record of the proceedings.
  The papers of 2026 (extended abstracts) come from the programme of the workshop.
- **Talks** (keynotes, tutorials, panels) and some papers come from the programme pages of
  the workshop and of its host. They are shown with a label and counted apart from the papers.
- **Not complete yet**: the talks of 2025, the sessions and session chairs.

## Files

| File | What it is |
|---|---|
| `data/sources/editions.tsv` | one row per edition: year, own number, host, dates, place, record of the proceedings |
| `data/sources/items.tsv` | one row per paper or talk: edition, kind, title, people (with their dblp ids), source |
| `data/programs/*.txt` | the programme of each edition, written by `tools/import_items.py` |
| `data/workshops.yaml` | the list of editions, written by `tools/import_items.py` |
| `data/people.yaml` | our own decisions about people, and the dblp ids |
| `docs/` | the web page (GitHub Pages) |

Build: `python3 tools/import_items.py && python3 tools/check_atlas.py && python3 tools/build_atlas.py`.
The tools and the page are the same in every conference atlas: see [CONFERENCE-ATLAS.md](CONFERENCE-ATLAS.md).

Corrections are welcome: use the button "Suggestions & corrections" on the atlas page.
