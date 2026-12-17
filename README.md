---
pretty_name: Tenegram Multilingual UI Corpus
license: cc-by-4.0
task_categories:
  - translation
  - text-generation
language:
  - en
  - sv
  - de
  - fr
  - es
  - it
  - pt
  - nl
  - ja
  - af
  - sq
  - am
  - ar
  - hy
  - az
  - eu
  - be
  - bn
  - bs
  - bg
  - my
  - ca
  - ceb
  - zh
  - hr
  - cs
  - da
  - eo
  - et
  - tl
  - fi
  - fy
  - gl
  - ka
  - el
  - gu
  - ht
  - ha
  - he
  - hi
  - hu
  - is
  - ig
  - id
  - ga
  - jv
  - kn
  - kk
  - km
  - rw
  - ko
  - ku
  - ky
  - lo
  - la
  - lv
  - lt
  - lb
  - mk
  - mg
  - ms
  - ml
  - mt
  - mi
  - mr
  - mn
  - ne
  - no
  - ny
  - or
  - ps
  - fa
  - pl
  - pa
  - ro
  - ru
  - sm
  - gd
  - sr
  - sn
  - sd
  - si
  - sk
  - sl
  - so
  - su
  - sw
  - tg
  - ta
  - tt
  - te
  - th
  - tr
  - tk
  - uk
  - ur
  - uz
  - vi
  - cy
  - xh
  - yi
  - yo
  - zu
  - ace
  - ak
  - as
  - ay
  - ban
  - bal
  - bm
  - ba
  - bem
  - bho
  - bi
  - bug
  - yue
  - ckb
  - ce
  - cv
  - dv
  - doi
  - dz
  - ee
  - fo
  - fj
  - ff
  - kl
  - gn
  - hak
  - hil
  - hmn
  - ilo
  - kab
  - ks
  - ki
  - rn
  - kg
  - kok
  - ln
  - lmo
  - nds
  - lua
  - lg
  - luo
  - mai
  - mni
  - nan
  - min
  - nah
  - nap
  - nso
  - om
  - pap
  - qu
  - rom
  - rm
  - sg
  - sat
  - crs
  - shn
  - scn
  - st
  - ss
  - tet
  - bo
  - ti
  - tpi
  - to
  - ts
  - tn
  - ug
  - vec
  - war
  - wo
  - wuu
  - ast
  - br
  - co
  - haw
  - kea
  - mfe
  - nr
  - oc
  - pcm
  - sc
  - sco
  - se
  - skr
  - ve
  - zgh
size_categories:
  - 10K<n<100K
tags:
  - multilingual
  - localization
  - i18n
  - user-interface
  - low-resource-languages
  - parallel-corpus
  - microblog
configs:
  - config_name: translations
    default: true
    data_files:
      - split: train
        path: data/translations.jsonl
  - config_name: languages
    data_files:
      - split: train
        path: data/languages.jsonl
  - config_name: parallel_wide
    data_files:
      - split: train
        path: data/parallel_wide.csv
---

# Tenegram Multilingual UI Corpus (192 Languages)

A parallel user-interface localization corpus from **[Tenegram](https://www.tenegram.com)** — the minimalist, text-only 10-word microblog.

Every string in this dataset comes directly from Tenegram's production interface catalog (`316` UI keys across `192` languages, `59,630` validated string pairs in total, including `13` right-to-left scripts and dozens of low-resource languages such as Santali, Standard Moroccan Tamazight, Shan, Manipuri, Kabyle, Papiamento, Tok Pisin, Northern Sami, and Hawaiian).

- **Live platform:** [https://www.tenegram.com](https://www.tenegram.com)
- **Active language directory:** [https://www.tenegram.com/languages](https://www.tenegram.com/languages)
- **Version:** `1.0.0` (2026-12-17)
- **License:** [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

## Dataset Structure

All files are UTF-8 encoded and located in `data/`:

| File | Rows | Description |
| :--- | ---: | :--- |
| `data/translations.jsonl` | 59,630 | Long-format JSON Lines (one record per `lang_code` + UI `key` pair). |
| `data/translations.csv` | 59,630 | Identical long-format table as standard CSV. |
| `data/languages.jsonl` | 192 | Per-language metadata (BCP-47 tag, autonym, RTL flag, timezone, coverage). |
| `data/languages.csv` | 192 | Per-language metadata as standard CSV. |
| `data/parallel_wide.csv` | 316 | Cross-lingual matrix (`316` UI keys × `192` language columns). |

### Column Schema (`translations`)

- `lang_code` (`string`): Tenegram locale code (e.g. `en`, `sv`, `ar`, `zh-hant`, `pt-br`, `sr`, `sat`, `zgh`).
- `bcp47` (`string`): Standard BCP-47 language tag (e.g. `zh-Hant`, `pt-BR`, `sr-Latn`). Serbian is standardized in Latin script (`sr-Latn`).
- `language_en` (`string`): English language name.
- `language_native` (`string`): Native autonym.
- `rtl` (`bool`): `true` for right-to-left scripts (`ar`, `he`, `fa`, `ur`, `ps`, `sd`, `ug`, `yi`, `ckb`, `dv`, `bal`, `ks`, `skr`).
- `key` (`string`): Hierarchical dot-key in Tenegram's UI dictionary (e.g. `composer.placeholder`, `feed.retennedBy`).
- `section` (`string`): Top-level functional UI module (`app`, `nav`, `composer`, `sidebar`, `feed`, `thread`, `profile`, `embed`, `notifications`, `saved`, `login`, `settings`, `push`, `help`, `support`, `feedback`, `errors`).
- `ui_context` (`string`): Disambiguating UI role hint used during localization (e.g. verb vs. noun for compact buttons and tabs, singular `_one` vs. plural `_other`).
- `source_en` (`string`): Minimalist English source string.
- `translation` (`string`): Validated target-language UI string.
- `placeholders` (`string`): Comma-separated dynamic variables (such as `{count}` or `{handle}`) mechanically verified to match the source string.
- `is_human_locked` (`bool`): `true` if manually edited or locked against automated retranslation in Tenegram's translation engine.

## Methodology & Quality Assurance

1. **Minimalist Source Design:** Tenegram's interface is written in concise, low-clutter English designed for single-column mobile and desktop cards without avatars, photos, or videos.
2. **Context-Aware Localization:** Each key is paired with structural UI role hints (button action verbs vs. state labels vs. pluralized counters) and translated idiomatically rather than word-for-word, preserving locked product constants (`Tenegram`, `Reten`, `Pro`, `Free`, `RSS`, `IDEA`, `TRIM`).
3. **Mechanical Placeholder & Entity Verification:** Every exported translation passes deterministic post-validation confirming that all `{placeholder}` variables, `@tenegram` / `#tenegram` entities, and support addresses survive intact, and that Serbian (`sr-Latn`) contains zero residual Cyrillic characters.

## Citation

If you use this dataset in research, evaluation benchmarks, or localization tools, please cite:

```bibtex
@dataset{tenegram_multilingual_ui_2026,
  author       = {Tenegram},
  title        = {Tenegram Multilingual UI Corpus: Parallel Microblog Interface Strings Across 192 Languages},
  year         = {2026},
  version      = {1.0.0},
  publisher    = {Tenegram},
  url          = {https://www.tenegram.com}
}
```
