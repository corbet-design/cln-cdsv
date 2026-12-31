# cdsv: design, voices

**Speaking voices.** How each speaking voice sounds and delivers speech, independent of scripts or synthesis engines.

| | |
|---|---|
| Family | `cds` (content design system): what is made to last and what generators draw from |
| Letter | `v`, voices |
| Belongs here | voice forms, guidance, named voice entries, sublevels, and reusable shared vocal states |
| Serves | narration and spoken dialogue in audio (`cgsa`), film (`cgsf`), keynotes (`cgsk`), and product speech |
| Does not belong here | words and phrasing (`cdst` tone); humour (`cdsh`); non-voice sound, music, and room space (`cdsz` zound); virtual actor faces (`cdsf`); TTS models, recordings, or audio mastering (`cgs*`, `cgsq`) |

## Layout

| Path | Holds |
|---|---|
| [form.toml](form.toml) | what can be decided for a voice |
| [guide.md](guide.md) | how to describe one well, and where the form comes from |
| [entries/](entries/) | one folder per voice (`entry.toml`, optional `words.md`, `examples/`); sub-folders are sublevels |
| [shared/](shared/) | reusable vocal states combined with any voice (`<voice> + <state>`) |

The layout, concepts, and review loop live in `cds/docs/LAYOUT.md`, `cds/docs/CONCEPT.md`, and `cds/docs/LOOP.md`.

`cds check .` checks this repository; `cds` comes from <https://git.corbet.ch/corbet-design/cln-cds>.
