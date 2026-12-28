# How to describe a voice

## 1. What this category decides, and its border

`cdsv` describes **how a speaking voice sounds and speaks**, independent of any script or synthesis engine. A voice may emulate a real person under the rule in `cds/docs/CONCEPT.md`.

Two voices can match in `timbre`, `pitch`, `age`, `gender`, and `pace` and still sound like two different people. Vocal-tract formant dispersion (`disp(F5 - F4)`) carries speaker identity across utterances while vocal-fold F0 and jitter drive acoustic similarity (López et al., 2013), and even identical twins diverge in source-filter filler acoustics and Vocal Profile Analysis voice quality (San Segundo et al., 2017) alongside learned prosodic and articulatory habits. Capture those distinguishing cues in `timbre`, `phonation`, and `signature`.

- **Words, phrasing, and grammatical voice** belong to tone (`cdst`).
- **Humour, wit, and comedic timing** belong to `cdsh`.
- **Non-voice sound, music, room space, and distance** belong to zound (`cdsz`).
- **Faces of virtual actors** belong to `cdsf`.
- **Engines, model IDs, speaker presets, codecs, and loudness mastering (LUFS)** belong to generators and technical quality checks.

## 2. Where to start: essence and the first five

Fill in `essence` (`character`, `signature`, `never`) first — those three make any entry usable, comparable, and mixable. When adding concrete traits from `identity` and `delivery`, start with these five:

1. `languages` — what it speaks (`en-GB`, `de-DE`).
2. `gender` — perceived vocal gender.
3. `age` — perceived vocal age in years.
4. `timbre` — spectral colour (`dark`, `warm`, `balanced`, `bright`, `light`, `nasal`, `hollow`), the primary driver of vocal-tract identity.
5. `pace` — articulation rate in words per minute.

Measure `pitch` (median F0 in Hz) from an audio example rather than guessing a number up front.

## 3. How to describe one well

- **Fields** hold measurable numbers (`pitch`, `pace`, `age`) and repeatable choices (`timbre`, `pauses`, `delivery-mode`).
- **Describe positive physical traits and keep descriptions dry:** Name concrete vocal qualities (`warm`, `breathy`, `measured`) so an entry states what the voice *is*; put prohibitions in `never` for review and quality checks rather than writing negative meta-instructions (`"do not drift"`), which reference-anchored generators warn against. Keep room acoustics and recording-FX words (`reverb`, `phone`, `tape`) out of `cdsv` — those belong to `cdsz` and technical quality checks.
- **Specify distinguishing identity; keep turn-level overrides minimal:** For persistent character voices, fill `essence` and every `identity = true` trait that sets the speaker apart, while leaving neutral defaults unset so sublevels and shared entries compose cleanly; keep situational overrides (`delivery`, `expression`) minimal so the voice stays stable across turns.
- **Keep identity separate from turn-level delivery:** Intrinsic speaker traits (`identity = true`) anchor who is speaking across every utterance; situational delivery (`identity = false`) adapts to the scene.
- **`words.md`** holds what fields cannot: subtle rhythmic habits (e.g. "slows slightly before numbers, never chuckles"), pronunciation quirks, and negative boundaries.
- **`examples/`** carry the sound itself (`sample.wav`). Match the spoken text in the sample to the voice's character and mood (ElevenLabs Voice Design and Azure SSML both note that the model adapts delivery to the semantic tone of the script).
  - Pick clean, dry speech of 5–15 seconds that isolates the trait you want kept.
  - Set `shows` in `example.toml` to the fields the clip demonstrates (or `[]` for the whole voice), and write a `note` telling the listener what to hear and what to ignore (e.g. `"Listen to the downward sentence endings and soft breath. Ignore the topic."`).

## 4. Sublevels and shared entries

- **A sublevel** inside an entry (`<voice>/at-work/`, `<voice>/at-work/tired/`) overrides only what changes for that setting. `identity = true` fields rarely change in a sublevel; `delivery` and `expression` fields (`pace`, `pauses`, `articulation`, `effort`, `mood`) do. Use `clear = [...]` to drop an inherited field.
- **A shared entry** (`shared/<state>/`) holds a reusable vocal state meant to combine across voices (`<voice> + tired`, `<voice> + urgent`). Keep `identity` fields empty in shared entries so any voice can wear them.

## 5. Mixing

Mixing turns two or three voices into a new independent entry (`from` in `entry.toml` records what came from whom). Generalized voice morphing separates F0 (`pitch`), spectral envelope (`timbre`), aperiodicity (`phonation`), and temporal rate (`pace`, `pauses`); unweighted averaging across all traits fails.

| Mix behaviour | Fields | Rule |
|---|---|---|
| **Can lie in between** | `age`, `pitch`, `timbre` (`dark`–`light`), `pace`, `pauses`, `pitch-range`, `articulation`, `effort`, `breath` | Interpolate along ordered scales; keep `pitch` and spectral `timbre` weight anatomically coherent |
| **Select compatibly or take whole** | `languages`, `accent`, `gender`, `timbre` (`nasal`, `hollow`), `phonation`, `intonation`, `delivery-mode`, `mood` | Take `accent`, `languages`, `intonation`, `delivery-mode`, and `mood` whole from one parent; select compatible `phonation` and non-scale `timbre` traits rather than smearing unrelated vocal-tract settings |
| **Must be authored anew** | `character`, `signature`, `never` | Re-rank `character`, write a fresh `signature` so the mix does not vanish into the mean, and take the union of `never` vetoes |

- **What usually goes wrong:** (1) *averaging trap* — blending three voices pulls spectral traits toward a bland, generic assistant; (2) *accent drift* — trying to split the difference between two dialects produces an unnatural hybrid; (3) *source-effort conflict* — e.g. pairing `effort = "whisper"` with voiced `pitch` or `phonation = ["clean"]` (modal phonation).
- **How `"warmer"` moves fields:** adds `"warm"` to `character`; shifts `timbre` from `bright`/`light` toward `warm`/`dark` (dropping `nasal`); softens `phonation` from `tense`/`raspy` toward `clean` or `slack`; nudges `pitch` slightly down; eases `pace` slightly down and opens `pauses` (`tight` -> `natural`/`measured`); pulls `effort` back from `projected` toward `soft`/`conversational`; and moves `mood` from `neutral`/`serious` toward `warm`/`calm`.

## 6. Together with others

| Companion | Must agree | May contrast on purpose |
|---|---|---|
| **Faces (`cdsf`)** | Vocal `age` with face `age`; `gender` with face `presentation` unless deliberately cast; `mood` with `expression` | Composed face with dry or playful voice; unexpected vocal `age`/`gender` for comic contrast |
| **Tone (`cdst`)** | `languages` with `language-tag`; `delivery-mode` and `mood` with `formality`, `warmth`, and `enthusiasm` | Calm, unhurried voice reading clipped or wry prose |
| **Zound (`cdsz`)** | Voice `effort` and `mood` with bed `density` and `character` (speech needs `register = ["mid"]` headroom); room `space` stays in `cdsz` | Sparse, stark soundscape under urgent speech |
| **Motion (`cdsm`)** | `pace` and `pauses` with `cut-rhythm` and `audio-sync = "speech-paced"` | Unhurried voiceover across fast montage (short `shot-duration`) |
| **Humour (`cdsh`)** | `intonation`, `pauses`, and `mood` with `signal` (`deadpan` needs `even`/`grounded` contour, not `excited`) | Formal `broadcast` delivery of absurd mock-document jokes |
| **Brand (`cdsb`)** | `character` and `never` with brand `character` and `never` | Character voices in stories outside the house narrator |
| **Keynotes (`cdsk`)** | Vocal projection, `delivery-mode`, and register match `cast` and `speaker-place` | Dry deadpan voice inside dramatic `sting` staging |
| **Stories (`cdss`)** | Voice traits align with story `characters` and honour `never` | Warm calm voice against a `bittersweet` ending |

## 7. Invented sample (for illustration only; never create under `entries/` or `shared/`)

```toml
# entries/sample/entry.toml (invented)
contract = 1
about = "Invented sample: calm technical narrator for software walkthroughs."
state = "draft"

[fields]
character = ["calm", "warm", "unhurried"]
signature = "warm chest timbre with unhurried downward endings before numbers"
never = ["never uptalk", "never ad-read hype"]
languages = ["en-GB"]
accent = "Neutral non-regional British"
gender = "female"
age = 34
pitch = 185
timbre = ["warm"]
phonation = ["clean"]
pace = 140
pauses = "measured"
pitch-range = "moderate"
intonation = "grounded"
articulation = "crisp"
effort = "soft"
breath = "subtle"
delivery-mode = "narration"
mood = "calm"
```

```toml
# entries/sample/examples/calm-explainer/example.toml (invented)
contract = 1
shows = ["pace", "pauses", "intonation"]
like = true
note = "Listen to the unhurried gap before new terms and decisive downward endings. Ignore the script."
```

## 8. This form follows ...

- **Adopted schemes:** W3C SSML 1.1 & IETF BCP 47 (`languages`, `accent`, `gender`, `age`, `pitch`, `pitch-range`, `pace`, `pauses`), W3C EmotionML 1.0 (`mood` representation) & Vocabularies for EmotionML (`excited`, `angry`, `sad`), **CapSpeech** (`I1–I5` intrinsic traits `age`, `gender`, `timbre`, `pitch`, `accent`; `E1–E4` expressive traits `pace`, `mood`, `pitch-range`, `effort`), **Data-Speech / Parler-TTS** and **LibriTTS-P** (separating intrinsic speaker identity from utterance delivery and recording acoustics), **Laver/Ladefoged phonation**, **ToBI**, **Connected speech / Elision**, **Praat / F0-span** (`PMC13239389`; `<2`, `2–4`, `4–7`, `>7` semitones are operational bands over the 10th–90th percentile F0 span), and perception/morphing studies (`PMC3847701`, `PMC5698260`, `arxiv:2404.13418v1`).
- **Departures and why:**
  1. Begins with `essence` (`character`, `signature`, `never`) per `cds` layout.
  2. Keeps `pace` (in WPM) as the `cds` house term instead of SSML `rate` or phonemes/sec, and separates `pauses` from articulation `pace`.
  3. Splits CapSpeech `I3` into `timbre` (spectral weight and supralaryngeal traits such as `nasal`, typed as `choices` like `cdsz.timbre`) and `phonation` (vocal-fold vibration mode, avoiding `cdsi.texture`).
  4. Expands `mood` beyond EmotionML's `everyday-categories` using TTS delivery styles (`azure-ssml`, `qwen3-tts`, `elevenlabs-vd`), uses `effort` instead of `volume`/`loudness` (owned by `cdsz` and technical quality checks) or `projection` (owned by `cdsi`), and uses `delivery-mode` instead of `role`/`style`/`register` (reserved by `cds` or owned by `cdsk`, `cdso`, `cdsz`).
  5. Omits word-level pronunciation (W3C PLS — script/generator), SNR/reverberation/audio quality (DataSpeech `snr`/`reverberation`, ElevenLabs `Audio Quality` — `cdsz` and technical quality checks), and model-specific tags/parameters (model profiles).
