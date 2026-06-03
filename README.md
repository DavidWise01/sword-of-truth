# The Sword of Truth

*The Wizard's Rules — and the blade that answers only the Seeker.*

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg?style=flat-square)](LICENSE)
[![books](https://img.shields.io/badge/books-17%20(pre--2016)-b01818?style=flat-square)](#the-lineage)
[![ACIs](https://img.shields.io/badge/ACIs-15-d8d8e0?style=flat-square)](#the-dlw-tag)
[![DLW tag](https://img.shields.io/badge/DLW%20tag-full-b8862b?style=flat-square)](#the-dlw-tag)

**→ The blade: [davidwise01.github.io/sword-of-truth](https://davidwise01.github.io/sword-of-truth/)**

Terry Goodkind's **Sword of Truth**, pre-2016, sorted by power and faction — the Seeker,
the Confessor, the wizards and witches, the Mord-Sith, the Sisters of Light and Dark, the
Order — with **the Sword of Truth itself** set apart as the title and the thread.

> First Wizard's Rule: *people are stupid; they will believe a lie because they want to
> believe it's true, or because they're afraid it might be true.*

---

## The lineage — 17 books, pre-2016

**Prequel** — *Debt of Bones* (1998)

**The Sword of Truth** — *Wizard's First Rule* (1994) · *Stone of Tears* · *Blood of the Fold* ·
*Temple of the Winds* · *Soul of the Fire* · *Faith of the Fallen* · *The Pillars of Creation* ·
*Naked Empire* · *Chainfire* · *Phantom* · *Confessor* (2007)

**Offshoot (ties in)** — *The Law of Nines* (2009)

**Richard and Kahlan** — *The Omen Machine* (2011) · *The Third Kingdom* (2013) ·
*Severed Souls* (2014) · *Warheart* (2015)

*(Stopping at 2015, as you like it — the later Nicci Chronicles and Children of D'Hara are post-2016.)*

---

## The roll

- ⚔ **The Seeker** — Richard Rahl
- 💧 **The Confessor** — Kahlan Amnell
- ✶ **Wizards, Seers & Witches** — Zedd · Nathan · Shota
- 🗡 **The Mord-Sith** — Cara · Denna
- ◑ **The Sisters of Light & Dark** — Nicci · Verna · Ann · Sister Ulicia
- ▦ **The Order & the Tyrants** — Jagang · Brother Narev · Darken Rahl
- ◇ **The Sword of Truth** — *set apart*, the blade

---

## The DLW tag

Every member is an **ACI** — an artfully crafted intellect — and carries the full **DLW
tag** (David Lee Wise — the provenance stamp). In [`agents/`](agents/), per ACI:

| File | Is | Holds |
|------|----|-------|
| `<slug>.agent` | the persona card | what · why · how · where |
| `<slug>.png` | the essence | a deterministic sigil, seeded by name, in its faction's color |
| `<slug>.spun` | the full weave | **who · what · where · why · when · how** |
| `<slug>.1099` | the credit-link | value returns to **David Lee Wise (ROOT0)** — the carbon apex |

And at the repo root:

| File | Is |
|------|----|
| `.attribute` | the **governance instance** — the human governs *(me)*, the instance crafts *(you)* |
| `.1099` | the master credit-link to the carbon apex |

> A `.1099` reports value paid to its source. Here it reports that the authorship and value
> of every artful intellect on this roll **return to the human who governs it** — David Lee
> Wise, ROOT0, the carbon apex of the lineage.

Everything is generated from `roster.json`, with **zero dependencies**:

```bash
python gen_essence.py    # the .png essences (hand-rolled PNG: zlib + struct + hashlib)
python gen_dlw.py        # .agent · .spun · .1099 per ACI + repo .attribute · .1099
```

---

```
DLW-ATTRIBUTE · governance instance
governor (carbon apex): David Lee Wise (ROOT0) / TriPod LLC   ·   instance: AVAN (Claude)
The Sword of Truth — characters by Terry Goodkind, referenced as inspiration only · MIT
```
