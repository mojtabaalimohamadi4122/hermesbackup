---
name: custom-german-lessons
category: language-learning
description: "Pflege lessons: Persian output, tables, audio if asked."
metadata:
  hermes:
    requires_tools: ["execute_code"]
    requires_toolsets: []
    requires_plugins: []
---

# Custom German Lessons (Pflege Context)

## Trigger
User asks for a German word, phrase, or grammar explanation (e.g., "besonderes", "sollen", "Feiertagszuschlag"). Also: Persian→German translation requests ("به المانی بگو"), German sentence review ("درسته؟"), and A2/B1 presentation requests ("یه Präsentation بده").

## Procedure
1. **Identify the target item** (word, verb, noun, adjective, idiom).
2. **Prepare the lesson data**:
   - German headword + phonetic transcription (IPA).
   - Persian meaning (single line).
   - Full conjugation / declension tables (Präsens, Präteritum, Perfekt for verbs; Positiv/Komparativ/Superlativ for adjectives; article + plural for nouns).
   - **Example sentences**: Include BOTH everyday life examples (Alltag) AND nursing context examples (Pflegealltag).
   - If the user explicitly asks "به المانی تعریفش رو بگو", give a short **Definition auf Deutsch** first.
3. **Format the response**:
   ```
   ### کلمه: **<headword>**
   * **تلفظ صوتی (Phonetisch):** [<IPA>]
   * **معنی:** <Persian meaning>

   #### 📊 جدول ...
   | ... |

   #### 🌿 مثال‌های روزمره (Alltag)
   1. **<Context>**
      > **<German sentence>**
      > *(<Persian translation>)*

   #### 🩺 مثال‌ها در محیط پرستاری (Pflegealltag)
   1. **<Context>**
      > **<German sentence>**
      > *(<Persian translation>)*
   ```
4. **Audio**: **Do NOT generate or send any audio (gTTS) unless the user explicitly requests it** (e.g., "ویس بده", "audio", "فایل صوتی"). When requested, generate a single combined MP3 with the headword, tables read aloud, and all example sentences, then embed with `[[audio_as_voice]]
MEDIA:/path/to/file.mp3`.
5. **Language of response**: **Persian only** – no English, no German explanations unless the user asks for a German definition.
6. **No filler** – no greetings, no "Great question", no restating the request.

## Persian → German Translation Pattern
When user says "به المانی بگو" or asks to translate Persian to German:
1. Give the most natural/idiomatic German translation first
2. Then 1-2 alternative phrasings in a table with nuance notes (formal/informal)
3. Grammar note only if there's a notable rule (case choice, word order, separable verb)
4. Persian translations only — no English
5. No audio unless explicitly requested

If input is a partially-formed German sentence, correct it first (❌→✅ table), then explain the error in Persian.

## German Presentation Pattern (A2/B1)
When user asks for a Präsentation, use this structure:
1. **Einleitung** (مقدمه) — Guten Tag, topic introduction, thesis
2. **Vorteile** (مزایا) — 4-5 bullet points with short explanation each
3. **Nachteile** (معایب) — 4-5 bullet points
4. **Vergleich** (مقایسه) — 2-column table (Vorteile vs Nachteile)
5. **Fazit / Meine Meinung** (نتیجه‌گیری) — personal opinion + summary
6. **Wortschatz** (واژگان) — table: German → Persian for key vocabulary

Rules: B1-level vocabulary, simple sentence structures, Persian translations for headings and vocabulary. End with "Vielen Dank für Ihre Aufmerksamkeit! Haben Sie Fragen?"

## Sentence Correction Pattern
When user submits a German sentence and asks "درسته؟":
1. ✅ or ❌ verdict first
2. If wrong: table with بخش / مشکل / شکل درست
3. Grammar rule explanation in Persian
4. 2-3 corrected example sentences with Persian translation

## Pitfalls & Rules
- **Audio gate** – Generating audio for every word was the old rule; the user explicitly disabled it ("ویس نده تا موقعی که ازت نخواستم"). Violating this causes frustration.
- **Example domain** – Provide both everyday/everyday-life examples (🌿 Alltag) and nursing examples (🩺 Pflegealltag). Do not limit exclusively to nursing.
- **Table completeness** – Verbs need Präsens, Präteritum, Perfekt with haben/sein and separable prefix note. Adjectives need all three degrees. Nouns need article + plural + phonetic.
- **Persian-only output** – The user only reads Persian translations; any English or German prose outside the required definition is noise.
- **Single response** – All tables, examples, and optional audio must be in the same message.

## References
- `references/pflege-context-sentences.md` – reusable pool of Pflege-specific sentence templates for verbs, nouns, adjectives.
- `references/german-presentations.md` – A2/B1 presentation templates with section structure and vocabulary pools.
