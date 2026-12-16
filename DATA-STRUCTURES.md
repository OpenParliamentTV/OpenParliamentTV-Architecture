# Cross-Parliament Data Structures

_Living document. Last updated 2026-12-13._

This document lists the **structural divergences** between the parliaments Open Parliament TV has implemented or evaluated for integration: where the generic hierarchy or ID model does not hold, where one parliament's source data has a different shape from the others, and where the platform's assumptions break down. It is background for [STAGE2-FORMAT.md](STAGE2-FORMAT.md), which defines the Stage 2 JSON format itself. Field-level schema details (exact ID strings, faction shapes, language codes) are documented there.

It is about the **shape** of each parliament's data (temporal hierarchy, ID model, how media relates to speech, agenda granularity). How the data is scraped is not covered.

---

## 1. The generic 5-level model

The platform and pipeline share an implicit hierarchy:

```
Parliament
  └── Electoral Period
        └── Session
              └── Agenda Item
                    └── Speech (with Speakers, Media, Text, Documents)
```

The platform encodes the first four levels into a single composite URL ID:

```
DE-0180231031
└┬─┘└┬┘└─┬─┘└┬┘
 │   │   │   └─ media seq (3 digits, per-session auto-increment at import time)
 │   │   └───── session number (4 digits, zero-padded)
 │   └───────── electoral period (3 digits, zero-padded)
 └───────────── parliament code (1+ hyphenated segments, e.g. DE, DE-RP)
```

The detail endpoint parses this by length alone (`getInfosFromStringID()` in `modules/utilities/functions.php`): length ≥ 8 = media, 7 = session, 3 = period. No regex enforces the slot widths.

There is no `parliament` table; parliaments live in `config.php` under `$config["parliament"][CODE]`.

This model **assumes the Bundestag shape**: a small-integer sequential Wahlperiode, a small-integer Sitzung within it, one MP4 per speech, one language per text. None of the other parliaments fits it fully.

---

## 2. Per-parliament structural summary

For each parliament, this section lists the structural facts that differ from the Bundestag baseline. Parliaments are grouped as **supranational**, **national**, and **regional** (the German Landtage, at the end).

> **Two distinct merge operations (don't conflate).** Several entries below describe how a parliament's sources are merged or joined. *Record matching* (e.g. Needleman-Wunsch) aligns two parallel lists, the speeches of the proceedings and the per-speech video clips, on metadata (speaker, sequence, duration) to decide which text belongs to which video. Its result is pairings, without timestamps. *Forced alignment* (e.g. aeneas) works within one already-matched pair of audio and text to decide at what second each sentence starts. Its result is per-sentence timestamps. Record matching runs first, forced alignment second. Neither cuts a continuous session recording into individual speeches; that needs a separate speech-segmentation step.

### Supranational

#### 2.1 EU (European Parliament): multiple structural mismatches

1. **One unnumbered sitting per day; the date is the session number.** A plenary day falls into parts separated by breaks (morning debates, voting time, afternoon and evening, each opened with "Resumption of the sitting"), but Rule 159(3) of the Rules of Procedure deems all sittings held on the same day a single sitting. The day has one set of minutes, one verbatim report (CRE) and one recording (`{YYYYMMDD}-0900-PLENARY`, also when the sitting starts at 17:00), so one session per day loses nothing. The sittings have no number, so `session.number = int("YYYYMMDD")` (e.g. `20251008`) is an 8-digit value that **does not fit the platform's 4-digit session slot**.
2. **Media is not 1:1 with speech.** All speeches of a sitting share one HLS master playlist (`videoFileURI`) and differ only in `media.additionalInformation.startOffset` (seconds). The platform's `media` table has no offset column, so the UI cannot seek to it.
3. **Multilingual by nature.** Each speech is delivered in one of 24 languages with simultaneous interpretation, but the pipeline emits a single `textContents[]` (English) and hardcodes `originalLanguage: "en"`. The source offers all 24 language renderings, and none are captured at present.
4. **Term hardcoded.** The electoral period is a constant in the merger; a new term requires a code change.
5. **Rich agenda vocabulary.** EU emits `agendaItem.number` (integer 1..N per day). It is useful structure, but nothing else uses it yet.

### National parliaments

#### 2.2 DE (Deutscher Bundestag, reference)

- The model fits because the model was built for it.
- One Sitzung per day, one MP4 per speech, sequential Wahlperiode (small integer), German.

#### 2.3 ES (Congreso de los Diputados)

- Sequential legislature. Per-session structure matches DE.
- **Text document number ≠ session number.** The Diario de Sesiones series (`DSCD-15-PL-<n>`) covers the Pleno and the Diputación Permanente in one numbering, so Diario 184 holds plenary session 178. `session.number` (and the session key) is the plenary session number from the MP4 path (`15_000400_178_…`); the Diario id is the text document id (`originTextID`, PDF `sourceURI`). Diputación Permanente sittings (organ 500, own numbering) are not emitted, since their numbers would collide with plenary ones in the platform ID.
- **One intervention, two clips.** Some interventions (e.g. a minister's answer and rejoinder in question time) are one source record with two MP4s, the questioner's clip recorded between them. The pipeline emits one speech per clip (`debug.clipIndex`), ordered by intervention id, so `media` stays 1:1 with the speech.
- **Joint debates: one speech, several agenda items.** The source lists an intervention in a joint debate once per initiative, with the same MP4. With one `agendaItem` per speech, the pipeline emits the speech once, under the initiative with the lowest expediente number, and keeps the others in `debug.jointInitiatives`.
- **Two renditions per co-official-language speech.** A speech in Catalan, Galician or Basque is printed in the Diario as spoken followed by its official Spanish version, and each MP4 carries the floor audio plus a Spanish interpretation track. The pipeline emits both as `textContents` entries covering the whole speech (as spoken, then `es`), `originalLanguage` naming the first, and aligns each against its own audio track.
- One structural quirk: the **proceedings-side never carries per-turn agenda titles** (everything is "Sesión plenaria"), and only the media-side classification supplies a usable `agendaItem.title` / `type`. So the agenda granularity comes from a different source than in DE.
- Coarse timing (HH:MM only) limits alignment quality.

#### 2.4 SE (Sveriges Riksdag): electoralPeriod semantic mismatch

1. **`electoralPeriod.number = 2025`** is the *riksmöte* start year, not a sequential term. Other parliaments use small integers. The 4-digit year **does not fit the platform's 3-digit period slot**. SE has two layers of "period": the *valperiod* (4-year electoral term) and the *riksmöte* (annual session within it, Sept–Sept). The model cannot express this.
2. **`agendaItem.id` is a cross-session "matter" reference.** SE emits `agendaItem.id: "HD01UbU20"`, a Riksdag matter ID (a legislative topic that can span several sessions). This gives agenda items an identity across sessions, which the model otherwise does not have.
3. **Media URI carries `#t=start,end` Media Fragment.** SE addresses per-speech windows by URI fragment on a per-debate MP4. This is the same structural issue as in EU (media not 1:1 with speech), solved in the URI where EU uses metadata.
4. **`isReply` boolean** marks brief follow-up turns within a debate. DE, EU and ES have such turns too but do not model them.
5. **`originPersonID`** carries the Riksdag intressent_id, a parliament-native person identifier emitted alongside the resolved entity ID.

#### 2.5 NO (Stortinget): three-level term hierarchy, globally-unique meeting IDs

1. **Three-level temporal hierarchy.** Stortinget has `stortingsperiode (4-year term) > sesjon (1-year session, Oct–Sept) > møte (single meeting)`. The Stage 2 model has two levels (electoralPeriod + session), so the sesjon level is lost. This is the same structural problem as in SE: there are two layers of "period" and the model has one. See §3.4 / §4.2.
2. **Stortingsperiode is a year-range string** (`"2025-2029"`, …), not an integer. The implementation keeps an internal lookup that maps it to a synthetic term integer. The §3.4 redesign would let us emit `{"number": 22, "label": "2025-2029", "type": "term"}` directly.
3. **`moteid` is globally unique, not session-scoped, and is `session.number`.** Stortinget assigns each meeting a 5-digit ID (`11518`) that is unique across all sesjoner and stortingsperioder. It is the obvious primary key and the key of the video archive, and the parser emits it as `meta.session` (`22_11518`), as the `originID` prefix and as `session.number`. It is unique but **overflows the platform's 4-digit `session.number` slot** (§3.1). The alternative that fits the slot is a computed sesjon-year ordinal, with `moteid` kept only as `originID`. It belongs to §3.4's electoralPeriod redesign (sesjon as `subPeriod`, with `session.number` scoped to it).
4. **`personID` is a short alphanumeric code** (`"JGS"`, `"MARNIL"`, `"EW"`), persistent across sesjoner and stortingsperioder, emitted as `people[].originPersonID`. It is one more case for promoting `originPersonID` to a first-class field (§4.4).

#### 2.6 TW (Legislative Yuan, 立法院): three-level session decomposition

1. **3-level meeting hierarchy** packed into `session.number`. TW's own structure is `term (屆) > session period (會期) > meeting (會次)`: three levels where DE has one ("Sitzung"). The pipeline encodes this as `session_period * 1000 + meeting_number`, e.g. `5011`. The three parts are kept in `meta.meetingCode: "院會-11-5-11"` (a TW-only field), but the platform does not keep them.
2. **Agenda items are speech kinds, not agenda points.** Each speech's `agendaItem` is its speech kind from open data dataset 221 (國是論壇, 法案發言, 質詢, 政黨質詢, 個人質詢, …), so a meeting has a handful of agenda items that group speeches by kind. The source names no finer per-speech agenda point (e.g. which bill a 法案發言 concerns). Speeches without a dataset-221 match fall back to the meeting title.
3. **No faction concept emitted.** TW members have party affiliations in the source records, but they are not emitted. Whether this is a difference in how Taiwanese parliamentary speech is organised (no parliamentary "groups" in the EU sense) or just a step that has not been implemented needs to be confirmed by someone who knows the parliament.
4. **Machine transcript first, official text weeks later.** Each speech carries ly.govapi.tw's WhisperX transcript as `textContents[].type: "generated"` (timed, one block per clip). Once the gazette is published, weeks after the sitting, the official per-clip text is added as `type: "proceedings"` (untimed, one block per speaker turn, listed first). So a speech can have two text entries in the same language.

#### 2.7 FI (Eduskunta): three-source join, term-vs-session-year period mismatch

- **Three-source merge.** Every other parliament joins two streams (proceedings and media). FI joins **three**: (1) the broadcast `speakers[]` array (per-speech video offsets, speaker, party, agenda and reply flag) as the **media spine**, (2) the per-speech records of the open data API for the verbatim text, and (3) an external person register for entity resolution. The first two are joined on `personNumber` plus the speech start time (the same `#t=` fragment shape as SE/EU/NO). The third stream is what FI adds.
- **Two layers of "period", model has one (same class as SE).** Sessions are keyed by *valtiopäivät* (parliamentary year) plus a number that restarts each year (`2026/58`), while the *vaalikausi* (4-year term) spans several years. The model flattens this to one `electoralPeriod.number`, the term start year (`2023`), and encodes `session.number = (year - 2023) * 1000 + number` so that the per-year numbers don't collide within the term (TW/NO composite-encoding class). The valtiopäivät year is the dropped intra-term level. `electoralPeriod.number = 2023` is a 4-digit value that **does not fit the platform's 3-digit period slot**, the same slot-width problem as SE (§3.1).
- **Bilingual, handled as metadata only.** Neither the speech records nor the minutes mark the language of a speech (Swedish speeches are tagged `fi`), so the adapter detects Swedish speeches from the text. Stage 2 records `originalLanguage` per speech, but the pipeline runs in Finnish throughout, so the Swedish speeches come out slightly worse. See §4.6.

#### 2.8 FR (Assemblée nationale): single-source spine

- **Single-source spine.** Every other parliament joins at least two streams. FR's text **and** per-speech video offsets come from one document: the compte rendu has the verbatim text, the agenda tree, the speakers and the per-speech offset (seconds into the séance recording). The merge is therefore a single ordered walk with no cross-source matching (compare DE's Needleman-Wunsch and the timestamp join of EU/FI). The only external lookups are the séance's one video URL and the recording's start time, both from the HTML compte rendu.
- **Offsets count from the recording, not the sitting.** The recording starts 10 to 15 minutes before the sitting opens, so a speech's clock time is the recording start (the local timestamp in the recording's file name) plus its offset, in Europe/Paris time; the scheduled sitting time in the compte rendu is not a usable anchor.
- **The text source matures in place.** The first, provisional compte rendu has no offsets, so the sitting is not merged until the complete version arrives. Later republications correct text and move offsets by up to tens of seconds. The download step rewrites a compte rendu whenever its published bytes change, and the mtime-driven stages re-merge it. This is a gap in time within a single source, unlike the structural gaps elsewhere: here, re-running the same stage on the same session adds data as the upstream source fills in.
- **Video retention.** The AN keeps séance recordings streamable for about 10–11 months; `videoFileURI` points at that stream, so published speeches lose playable video when it goes offline.
- **Two layers of "period", but the term stays a sequential integer (unlike SE/FI).** Sessions belong to an annual *session ordinaire/extraordinaire* whose séance number restarts each year, inside the 5-year legislature. FR keeps `electoralPeriod.number = 17` (sequential term, fits the slot) and makes the séance numbers unique across years in `session.number = (year - 2024) * 1000 + type_offset + num` (composite-encoding class of TW/NO/FI). So FR has the same dropped intra-term level as SE/FI/NO but, unlike SE and FI, does **not** pick a year for `electoralPeriod.number`.
- **One Stage 2 session = one séance, not one calendar day.** The AN runs several séances per day (1ère/2ème/3ème séance), each with its own compte rendu and its own video, so the session unit is the séance.
- **Media is not 1:1 with speech** (EU/SE/FI/NO class): one HLS master per séance, with the per-speech window given by a `#t=start,end` fragment and `additionalInformation.startOffset`. This is the §3.2 issue, solved the SE way (offset in the URI).

#### 2.9 PT (Assembleia da República): media-spine + verbatim-text two-source merge

- **Two-source merge with a media spine and a separate verbatim-text stream: the DE join shape, but the spine is the media side.** DE joins a proceedings spine to the media. PT joins (1) the video API as the spine (one *intervention* per speech with speaker, party, `interventionType` and per-speech offsets) against (2) the verbatim debate text. It is the same NW class as DE/ES, except that the media stream defines the speech set and the text is attached to it.
- **The text is grouped into speeches before the join.** The Diário records interjections from the floor (*apartes*) as speaker turns of their own and continues an interrupted speech under a repeated marker, so the turns are first grouped into speech units (one speaker's turns plus the apartes inside them). The units are joined to the interventions by Needleman-Wunsch on the speaker's surname (office holders resolved to their name) or the chair key, with a text-per-second plausibility check, matching first names, and, where the open data Intervenções record of an intervention gives its Diário pages, a page constraint. A matched speech carries the speaker's turns as `speech` (`main-speaker`), chair remarks as `speech` (`president`) and apartes as `comment` blocks; `people[].originPersonID` is the open data deputy id.
- **Agenda item per intervention from the sitting description.** The video API's sitting description lists the agenda items joined by ` / `; each intervention is assigned to an item by the words its one-line summary (a second video API endpoint) shares with the item, along a forward-only path.
- **`dateStart` is localised.** The video API's sitting start is Lisbon wall-clock time without an offset; it is emitted with the Europe/Lisbon offset.
- **Per-speech video is a server-side-clipped HLS stream** per speech, built from the JSON start/end times. So PT is "media not 1:1 with the *session* recording" (§3.2), but the player gets a clip URL per speech and needs no offset columns or fragment. The un-clipped session recording is the audio source for alignment (FR/EU pattern).
- **`electoralPeriod.number = 17` stays a sequential integer (FR class), not a year.** There are two layers of "period" (legislatura and *sessão legislativa*, the parliamentary year, in which the reunião numbers restart). As in FR, the term stays an integer and the dropped intra-term level goes into `session.number = sessão_legislativa * 1000 + reunião` (TW/FI/FR composite-encoding class).
- **One Stage 2 session = one reunião plenária** (a calendar-day sitting).

#### 2.10 AT (Österreichischer Nationalrat): media-spine two-source merge on a single shared id, server-trimmed HLS windows

- **Two-source merge with a media spine and an exact integer-id join (no record matching).** As in PT the spine is the media side (the Mediathek `redner` list, one on-camera speech each). Unlike DE/ES/PT there is **no Needleman-Wunsch / fuzzy matching**: the `std_id` of the stenographic protocol equals the media `st_objekte_id`, so the verbatim text is attached to each video clip by integer key. No other two-source join here is as simple (cf. SE's `anforande_nummer`, but in AT the one id covers both streams).
- **One source id is both the media and the text id.** That shared `std_id` is written to `media.originMediaID` **and** `textContents[].originTextID`. Since it is not a separate joint id, `speech.originID` is left unset (the normalizer would drop a redundant copy). In every other parliament the media and text ids differ.
- **Media not 1:1 with the session recording (§3.2), solved server-side via query params.** Every speech's `media.videoFileURI` is the same full-session HLS master, trimmed by `?startseconds=…&stopseconds=…`. The server returns only the per-speech window, so the platform gets a trimmed HLS URL it can play directly, with **no offset column or `#t=` fragment** (as with PT/DE-BY). This is a third variant of the §3.2 workaround, next to the EU/SE `startOffset` and the `#t=start,end` fragment. The resolver also returns per-speech MP3/MP4 clip assets, but they are inconsistent (sometimes absent, sometimes the whole session), so the trimmed HLS is the per-speech audio used for alignment.
- **Several sessions per calendar day.** On most plenary days the main sitting is followed by one or more sittings of a minute or two, each with its own Sitzungsnr: the Präsidium's announcements, or a vote on a deadline motion (*Fristsetzungsantrag*). Such a sitting can open after midnight, on the next calendar day. The date therefore does not identify a session; only `session.number` does (FR class, §3.6).
- **Two-level period axis, sequential integer term (DE/DE-BY/PT class).** `electoralPeriod.number = 27` is a sequential Gesetzgebungsperiode and `session.number` is the Sitzungsnr, so the key `27{NNN}` fits the platform slots. No dropped intra-term level (§3.4/§4.2 do not apply).
- **Agenda granularity is per *Debatte* (agenda-item level).** Speeches inherit their debate's title, so several speeches share one `agendaItem`. That puts AT between DE's per-speech titles and TW's grouping by speech kind.
- **Whole-session / procedural container entries end up in the speech set.** A "Präsidium" or session-overview `redner` can have a window of several hours and the full procedural text, and it is emitted as one long "speech". A speech-segmentation step is missing.
- **`originPersonID` = `pad_intern`**, the parliament-native person id (matching the protocol's `PAD_<n>` anchor), emitted alongside the resolved Wikidata id. This is the NO/SE/FI/DE-NW pattern (see §4.4).
- **Verbatim stenographic text, not the experimental PDF/VTT tier.** The text is official per-speech HTML, so AT is a two-source national parliament like DE/ES/PT. It does not belong with the Landtage whose text is reconstructed and joined onto a video spine.

#### 2.11 NL (Tweede Kamer): timed proceedings spine, clock-time windows cut from the day's recording, election-year period

- **Proceedings spine that carries its own timing, joined to the media by id and clock time (no record matching).** The report (*verslag*) records every floor turn with its text and its start and end clock time; the House's video site Debat Direct adds the recording: per debate, the calendar day's recording of the plenary hall. The speech set, the text and the timing all come from the text source (FR class); the media side has no per-speech records.
- **A speech is built from floor turns.** One speech is one floor turn (`Spreekbeurt`), with three adjustments: a turn under 15 seconds joins the neighbouring speech (a debate request, the chair's question and every "Steun." become one speech), a turn over 30 minutes is cut where its speaker takes the floor again after an interruption (`debug.part`), and a run of voting items, which has no speaker in the report, is one speech of the chair. `debug.turns` counts the turns of a speech.
- **One clip, several speakers (DE-ST class).** Interruptions and the chair's remarks stay inside the speech they fall in, each its own `textBody` item with `speaker`/`speakerstatus`, and `people[]` lists every speaker. Text nobody speaks (a suspension, the wording of what is put to the vote) is `comment` blocks.
- **Media not 1:1 with speech (§3.2), solved server-side and addressed in clock time.** `videoFileURI` is the day's HLS playlist with the speech's start and end clock time as `start`/`end` query parameters, which the stream server cuts out (AT's query-parameter variant, but in wall-clock time, not in seconds into a recording). So there is no video-relative reference frame: no offset and no fragment; `additionalInformation.stream` is the uncut playlist. The server answers with whole segments of 3.84 s, so a clip starts up to one segment before the speech and ends one to two segments after it (the DE-NI rounding).
- **`media.originMediaID` is not per speech.** It is the id of the Debat Direct debate, shared by every speech of that debate, and one debate can cover several agenda items of the report. `textContents[].originTextID` is the report's id of the floor turn. There is no joint id, so no speech-level `originID`.
- **Per-speech wall-clock times.** `dateStart`/`dateEnd` are the report's clock times, in Europe/Amsterdam time with their UTC offset.
- **Two layers of "period", and the term has no number.** The House numbers its sittings within a session year (*vergaderjaar*, September to September) and does not number its terms. `electoralPeriod.number = 2025` is the year the House was elected: a 4-digit value that **does not fit the platform's 3-digit period slot** (§3.1, SE/FI class), though like FI's it denotes the term itself. `session.number = (session year - 2025) * 1000 + number` (TW/FI/FR/PT composite-encoding class) and the session key is `{session year}-{number}` (`2026-005`); the sitting as the House cites it is in `meta.sourceLabel`. An election falls inside a session year, so one session year belongs to two terms and the term of a sitting cannot be read from the year in its key.
- **The text source matures in place (FR class).** A sitting's report is published as an interim version first and replaced by the corrected final one (`meta.reportStatus`); a newer version re-runs the sitting.
- **Agenda per item of the report, with a source-native id.** `agendaItem.id` is the report's id of the agenda item (a UUID) and `agendaItem.nativeType` the kind of item as the source names it; several speeches share one item (AT class).
- **`originPersonID`** is the House's person id from the report (a UUID), emitted alongside the resolved Wikidata id (see §4.4).
- **One Stage 2 session = one plenary sitting (*vergadering*)**, while the recording is one per calendar day.
- **One chamber.** `NL` is the House of Representatives; the Senate (Eerste Kamer) is not covered.

#### 2.12 IT (Camera dei deputati): media-spine two-source merge on record ids, `#t=` windows on the sitting MP4

- **Two-source merge with a *media* spine and an id join (no record matching).** The WebTV page of a sitting lists every intervention with its speaker and its time range in the recording, and for most of them the id of the stenographic-record intervention they start with; the record supplies the text. Those ids are the anchors: a join by id as in AT, but not one id per speech on both sides, because the record has more interventions than the page. It sets apart what the chair says in between and what a speaker says after an interruption; these lie between two anchors in the record and in the recording alike and are distributed over the page's interventions in order.
- **One clip, several speakers (DE-ST class).** What the chair says between two speakers is in the time range of the speaker before, so it stands in that speech as its own `textBody` item with `speaker`/`speakerstatus`, and the chair is listed in `people[]`.
- **Votes are speeches of the chair.** The page lists a vote as an intervention of the chair with a time range of its own, so it becomes a speech. `agendaItem.type` follows the phase a speech stands in (`voting` where the House votes), so the speeches of one agenda item can carry different types.
- **Media not 1:1 with speech (§3.2), the SE/DE-SH `#t=start,end` model.** One MP4 per part of the sitting's recording; per-speech windows by media fragment + `additionalInformation.startOffset/endOffset`, both offsets from the page. The last intervention of a sitting has no end on the page and runs to the end the archive states for the sitting.
- **Separate media and text ids.** `media.originMediaID` is the page's id of the intervention, which also addresses the player (`sourcePage` opens the WebTV at it); `textContents[].originTextID` is the id of the first record intervention of the speech, all of them listed in `debug.recordInterventions`. There is no joint id, so no speech-level `originID`.
- **Per-speech wall-clock times.** The page gives each intervention's clock time, so `dateStart`/`dateEnd` are absolute, in Europe/Rome time with their UTC offset. The offsets into the MP4 are a second, video-relative reference frame.
- **Agenda from a three-level title tree.** The page orders the interventions under agenda item > subject (the bill, the single interpellation) > phase (`Dichiarazioni di voto finale`, `Risposta`). `agendaItem` is the subject, or the item where it has none, with the tree's id as `agendaItem.id`; the phase survives in `debug.phase` only.
- **Two-level period axis, sequential integer term (DE/AT class).** `electoralPeriod.number = 19` is the sequential legislature and the sittings (*sedute*) are numbered through it, so `session.number` is the sitting number and the key `19{NNNN}` (`190731`) fits the platform slots. No dropped intra-term level (§3.4/§4.2 do not apply).
- **`originPersonID`** is the Chamber's person id, the id Wikidata records for deputies (see §4.4).
- **One chamber.** `IT` is the Chamber of Deputies; the Senate is a separate institution with its own video platform and records.

#### 2.13 DK (Folketinget): timed proceedings spine, `#t=` windows on the meeting MP4 computed from clock times, election-year period

- **Proceedings spine that carries its own timing, joined to the media by clock time (no record matching; NL class).** The transcript records every floor turn with its speaker, its text and its start and end clock time, turn after turn without a gap. The media side is one recording per meeting and has no per-speech records. The speech set, the text and the timing all come from the text source.
- **A speech is built from floor turns (NL class).** One speech is one floor turn (`Tale`). A turn under 15 seconds joins the neighbouring speech (mostly the chair giving the floor), and a break and the end of the meeting, which the transcript writes as turns without a speaker, are no speeches. `debug.turns` counts the turns of a speech.
- **One clip, several speakers (DE-ST class).** The chair's words and the short turns of others stay inside the speech they fall in, each its own `textBody` item with `speaker`/`speakerstatus`, and `people[]` lists every speaker. The heading of an agenda item, which the chair reads out, is text of the chair in the item's first speech. Text nobody speaks (a question as submitted, written announcements) is `comment` blocks.
- **Media not 1:1 with speech (§3.2), the SE/DE-SH `#t=start,end` model, with offsets computed from clock times.** One MP4 per meeting. A speech's window is its clock times minus the moment the recording starts, as media fragment + `additionalInformation.startOffset/endOffset`, the end 1.5 seconds late; `media.audioFileURI` is the same window of the recording's MP3 rendition. The transcript's times are accurate to a few seconds, and so are the windows.
- **`media.originMediaID` is not per speech (NL class).** It is the id of the meeting's video entry, shared by every speech of the meeting. The transcript has no id per speech, so there is no `originTextID` and no speech-level `originID`. `media.sourcePage` is the meeting's page on the Folketing's web TV with the speech's start time as fragment, which only keeps it unique per speech.
- **Per-speech wall-clock times.** `dateStart`/`dateEnd` are the transcript's clock times, in Europe/Copenhagen time with their UTC offset. The offsets into the MP4 are a second, video-relative reference frame.
- **Two layers of "period", and the term has no number (NL class).** The Folketing numbers its meetings within a *samling* (the parliamentary year, October to October; a year with a general election has two) and does not number its terms. `electoralPeriod.number = 2026` is the year the Folketing was elected: a 4-digit value that **does not fit the platform's 3-digit period slot** (§3.1, SE/FI/NL class). `session.number = (samling year - 2025) * 1000 + number` (TW/FI/FR/PT/NL composite-encoding class), 2025 being the year the term's first samling began in, and the session key is `{samling}-{number}` (`20261-007`); the meeting as the Folketing cites it is in `meta.sourceLabel`. A newly elected Folketing opens a samling of its own, so unlike NL's session year a samling belongs to one term.
- **The text source matures in place (FR/NL class).** A meeting's transcript is published preliminary and revised until it is final (`meta.reportStatus`); a replaced transcript re-runs the meeting. A speech whose transcription is not written carries no text until then (`debug.textPending`).
- **Agenda per item of the meeting's agenda, per question in the question time.** `agendaItem.id` is the item's number on the agenda (`2`), for a question of the question time item and question (`1.3`), so each question is an agenda item of its own. `agendaItem.nativeType` is the transcript's case type (`L`, `B`, `R`, `S`, `FM`). Several speeches share one item (AT class).
- **`originPersonID`** is the transcript's person id, emitted alongside the resolved Wikidata id (see §4.4). Ministers carry no party group in the source, so their speeches carry no faction.
- **One Stage 2 session = one meeting in the chamber (*møde i salen*)**, with one recording.

#### 2.14 PL (Sejm): timed statements plus an untimed record of the chair, clock-time windows cut from the sitting day's recording, sessions of several days

- **Proceedings spine that carries its own timing, joined to the media by sitting day and clock time (no record matching; NL/DK class).** The record lists every statement (*wypowiedź*) from the rostrum with its speaker, its text and its start and end clock time. The media side is one recording per sitting day and has no per-speech records. The speech set, the text and the timing all come from the text source.
- **Only part of the spine is timed.** Everything the chair says is one text per sitting day without times of its own, with a mark at the place of each statement and of each vote. What stands between two statements was said between the end of the one and the start of the other, and every vote has a clock time; from these the chair's passages get their time ranges. A passage of the chair is a speech of its own when it is long enough or holds a vote; it is cut where its votes turn to another agenda item and so that no part exceeds 15 minutes (`debug.votes`, `debug.part`). `debug.kind` tells a `statement` from a passage of the `chair`.
- **One clip, several speakers (DE-ST class).** A few words of the chair after a statement stay inside that statement's speech, each run its own `textBody` item with `speaker`/`speakerstatus`, and so does who interrupts a statement; `people[]` lists every speaker. Notes of the record (applause, interjections) are `comment` blocks. Statements handed in in writing are no speeches.
- **Votes are speeches of the chair (IT class).** A passage with votes carries the agenda item its votes belong to and `agendaItem.type = voting`, so the speeches of one agenda item can carry different types.
- **Media not 1:1 with speech (§3.2), solved server-side and addressed in clock time (NL class).** `videoFileURI` is the sitting day's HLS playlist with the speech's start and end as `start`/`stop` query parameters, in milliseconds since 1970, which the stream server cuts out to the second. There is no video-relative reference frame: no offset and no fragment; `additionalInformation.stream` is the uncut playlist.
- **`media.originMediaID` is not per speech (NL/DK class).** It is the id of the sitting day's transmission, shared by every speech of that day. `textContents[].originTextID` is the sitting day and the statement's number in it (`2026-11-05/23`), for a passage of the chair the place in the chair's text (`2026-11-05/0#040-2`). There is no joint id, so no speech-level `originID`. `media.sourcePage` is the transmission's page with the speech's start time as fragment, which only keeps it unique per speech (DK class).
- **Per-speech wall-clock times.** `dateStart`/`dateEnd` are the record's clock times, in Europe/Warsaw time with their UTC offset. A statement whose end time in the source is unusable has an estimated end (`debug.endEstimated`).
- **Two-level period axis, sequential integer term (DE/AT/IT class).** `electoralPeriod.number = 10` is the sequential term (*kadencja*) and the sittings (*posiedzenia*) are numbered through it, so `session.number` is the sitting number and the key `10{NNN}` (`10068`) fits the platform slots. No dropped intra-term level (§3.4/§4.2 do not apply).
- **One Stage 2 session = one sitting of one or more days.** A sitting mostly spans two to four days, with one recording per day; `meta.sittingDays` lists the days, and a speech's day shows in its `dateStart`. A session is therefore far larger than in the other parliaments: several hundred speeches and 20 to 50 hours of recording.
- **Agenda per item of the sitting's agenda.** `agendaItem.id` is the item's number on the agenda (`1`); several speeches share one item (AT class). What is said outside the numbered items (the opening of a day, formal motions, the members' statements at the end of a day) carries a title and no id.
- **`originPersonID`** is the term and the Sejm's member id (`10/24`), which the Sejm assigns per term, emitted alongside the resolved Wikidata id (see §4.4). Speakers who are no members carry none.
- **One chamber.** `PL` is the Sejm; the Senate is not covered.

### Regional parliaments (German Landtage)

#### 2.15 DE-RP (Landtag Rheinland-Pfalz)

- ~5-digit `meta.session` (`"18085"`) and the same shape as DE. There is no structural divergence at the hierarchy level, and the Stage 2 output conforms to the Bundestag-shaped model.

#### 2.16 DE-ST (Landtag Sachsen-Anhalt): three-level temporal hierarchy (Sitzungsperiode dropped)

- **Three-level temporal hierarchy.** The native model is `Wahlperiode > Sitzungsperiode > Landtagssitzung > TOP > Redebeitrag`. A Sitzungsperiode is a plenary block of 1–3 days under a single portal URL. The Landtagssitzung is the calendar-day unit that Plenarprotokoll citations use. The Stage 2 model flattens to `electoralPeriod > session`, so the Sitzungsperiode is recorded in `meta.sitzungsperiode` / `debug.*` only and is not first-class. This is the same intra-term grouping as in NO (`sesjon`) and SE (`riksmöte`). `meta.session` has 5 digits (`"08105"`) and is keyed by Landtagssitzung, which matches the DE/DE-RP shape at the schema level.
- **Canonical session number is not exposed as structured data.** The portal renders Sitzung numbers only in transcript prose ("Hiermit eröffne ich die NNN. Sitzung") and Tagesordnung / Plenarprotokoll PDF headers, never as a `data-*` attribute or JSON field. The pipeline takes it from the file name of the protocol PDF each sitting day links once the protocol is published (`{NNN}stzg.pdf`), else from the previous sitting day's number + 1.
- **One clip, several speakers.** Each speaking slot's clip comes with the Stenografischer Bericht text of that clip, which holds the main speech plus the presidium's remarks and members' questions, each opened by a speaker line. Each contribution is its own `textBody` item with `speaker`/`speakerstatus`, and `people[]` lists every speaker of the clip (main speaker first). Procedural slots (`Eröffnung`, `Abstimmung`, `Wahl`) have no person in their heading; their main speaker is the presiding officer.
- **Wall-clock from the protocol, not the video source.** The clips carry a duration but no start time. The Plenarprotokoll states the sitting's start, breaks (`Unterbrechung`/`Wiederbeginn`) and end, so `dateStart` = start + cumulative clip durations, with the clock moved to the resumption time at the clip the sitting resumed with (found by the protocol text after `Wiederbeginn`), in Europe/Berlin time with its UTC offset. The portal lists the clips by agenda item, while a sitting can take items out of order; the clock follows the protocol's order (`debug.sittingOrder`), `speechIndex` the portal's. Gaps between clips are not in the durations, so the times are approximate. Until the protocol is published (it follows the video), the clock starts at 09:00 (`debug.sittingTimesSource = "default"`).

#### 2.17 DE-SH (Landtag Schleswig-Holstein): three-level temporal hierarchy, video spine + experimental PDF→TEI text

- **Three-level temporal hierarchy.** The native model is `Wahlperiode > Tagung > Landtagssitzung > TOP > Redebeitrag`. A Tagung is a plenary block of 1–3 days. The Landtagssitzung is the calendar-day unit that Plenarprotokoll citations use. The Stage 2 model flattens to `electoralPeriod > session`, so the Tagung is recorded in `meta.tagung` / `debug.*` only and is not first-class. This is the same intra-term grouping as in DE-ST, NO (`sesjon`) and SE (`riksmöte`). `meta.session` has 5 digits (`"20119"`) and is keyed by Landtagssitzung, which matches the DE/DE-RP/DE-ST shape at the schema level.
- **Video spine + experimental PDF→TEI text.** The per-speech identity comes from the media stream. The Plenarprotokoll PDF is parsed via `optv.shared.pdf2tei` and joined onto that spine in the merger, so matched speeches have verbatim `textContents` (unmatched ones keep `[]`). This text path is **experimental and unvalidated** (no Whisper-QC/text-fidelity audit) and not yet platform-ready. DE-BE is a different case: it has neither a text spine nor a per-speech video spine. See the three regimes in §4.7.
- **Media not 1:1 with speech.** Per-speech windows on a shared recording are addressed with an HTML5 media-fragment URI (`#t=start,end`), the same `#t=` solution SE uses. Here the fragment is already in the source data and is not built by the merger.
- **Per-speech wall-clock times.** The mediathek list gives each speech's start and end as German clock time, so `dateStart`/`dateEnd` are absolute, emitted with their Europe/Berlin UTC offset (`debug.timesAreVideoRelative = false`), and `session.dateStart`/`dateEnd` span the sitting. The media fragment on the sitting MP4 is a second, video-relative reference frame (it runs from 3 s before to 3 s after the clock times).
- **Agenda granularity.** The source gives a `(TOP-no, thema)` pair per speech. The merger emits one `agendaItem.id = "TOP-{n}"` per speech, so the agenda is in practice per speech and slightly over-resolved (§3.5).

#### 2.18 DE-BE (Abgeordnetenhaus von Berlin): no source-side per-speech spine

- **The structural case where no source format provides per-speech segmentation.** The proceedings are published as Plenarprotokoll PDFs only. The open-data XML has metadata and a page-anchored agenda, and no proceedings text.
- **Video: session-level only.** The available recordings split each session into a few coarse segments (or post the full session), with no per-speech granularity on either channel.
- DE-BE is the most extreme case of the structural problem in §3.2 (media not 1:1 with speech): both media *and* text are session-level. The EU/SE startOffset workaround cannot be used until a spine has been derived. See the three regimes in §4.7.

#### 2.19 DE-BY (Bayerischer Landtag): video spine + experimental PDF→TEI text, native per-speech HLS masters

- **Video spine + experimental PDF→TEI text (the pilot for this tier):** the per-speech video spine gives the identity. The Plenarprotokoll PDF is parsed via `optv.shared.pdf2tei` and joined onto it in the merger, so matched speeches have verbatim `textContents` (unmatched ones keep `[]`), and DE-BY also runs `align`/`ner`. This text and alignment path is **experimental and unvalidated** (no Whisper-QC/text-fidelity audit) and not yet platform-ready. DE-BE differs: it has neither stream.
- **The source's native granularity is the speech.** DE-BY serves **one complete native HLS master playlist per speech**, without fragment, offset column or clip parameter. So `videoFileURI` is a per-speech clip that plays directly, and the platform needs nothing new (as with DE's one MP4 per speech, but in HLS). There is **no per-speech end/duration field** in the source.
- **Two-level period axis.** `electoralPeriod.number = 19` is a sequential Wahlperiode (DE class) and `session.number` is the Sitzungsnr, so the key `19{NNN}` fits the platform slots. Bavaria is a **pure two-level hierarchy** (Wahlperiode > Sitzung). Unlike DE-ST (`Sitzungsperiode`) and DE-SH (`Tagung`) it has **no dropped intra-term super-level**, so no `meta.tagung`/ `subPeriod` is needed (§3.4/§4.2 do not apply).
- **Per-speech wall-clock times** (DE-HH class): each clip's HLS filename contains its start time in UTC. The pipeline emits `dateStart` in Europe/Berlin with its offset and sets `debug.timesAreVideoRelative = false`.
- **Parliament-native person id** (the DE-NI / DE-NW class): each speech row in the sitting overview links the member's biography page, whose id is emitted as `people[].originPersonID` (none for state ministers).
- **Agenda granularity per TOP.** Each playlist is one debated item with its own title and its own set of speeches: one per Tagesordnungspunkt, and one per motion in the urgent-motions debate (Dringlichkeitsanträge). So the agenda model fits (one `agendaItem` per TOP, `TOP-{n}-{k}` per motion), without DE-SH's per-speech over-resolution (§3.5) or TW's coarse grouping by speech kind.

#### 2.20 DE-BW (Landtag von Baden-Württemberg): video spine + experimental PDF→TEI text, per-part MP4 + offset model

- **Video spine + experimental PDF→TEI text (DE-SH/DE-BY regime):** the Plenarprotokoll PDF is parsed via `optv.shared.pdf2tei` and joined onto the per-speech video spine in the merger, so matched speeches have verbatim `textContents` (unmatched ones keep `[]`); `align`/`ner` are wired. **Experimental and unvalidated** (no Whisper-QC; BW's single-debate continuation-merge makes the join of text and spine its hardest case) and not yet platform-ready.
- **Per-speech video is the SE/DE-SH `#t=start,end` offset model:** one MP4 per Sitzung-part, with per-speech windows addressed by an HTML5 media-fragment `#t=start,end` on `videoFileURI` plus `additionalInformation.startOffset/endOffset`. The per-speech **end** is set to the next speech's start within the same part (the source has only a start offset). `sourcePage` is the part's page with `?t={start}`, which its player reads to start at the speech.
- **Wall-clock from the protocol, not the video source.** The chapter list has no per-speech wall clock, but the Plenarprotokoll states the sitting's start, breaks and end to the minute. Part 1 of the recording starts at the sitting's start and each further part at the resumption after the break that ended the previous part (a short break inside a part, with the recording running on, does not split it), so `dateStart` = part start + offset in Europe/Berlin time and `debug.timesAreVideoRelative = false`, accurate to about a minute. Until the protocol is published (it follows the video), the times stay synthetic offsets without a timezone (`timesAreVideoRelative = true`).
- **Multi-part = a same-day Sitzung split into sequential video files** (not multi-day): a long sitting day is broken into sequential MP4s, each with its own chapter list (offsets restart per part) and **continuous** TOP numbering (a debate can run across the break: `TOP 4` in part 1, `Fortsetzung TOP 4` in part 2). Each part is an MP4 that is addressed on its own, so there is **no cross-file offset arithmetic**. The merger groups parts by (Sitzung, date), orders speeches by `(part, offset)`, and derives `agendaItem.id` from the parsed TOP number (so `TOP 4` / `Fortsetzung TOP 4` become one `agendaItem`). DE-BW keeps the speeches of every part under the one calendar-day session.
- **Two-level period axis (DE-BY class).** `electoralPeriod.number = 17` is a sequential Wahlperiode and `session.number` is the Sitzungsnr, so the key `17{NNN}` fits the platform slots. The hierarchy has two levels only, with no dropped intra-term super-level (§3.4/§4.2 do not apply).
- **Agenda granularity per TOP.** Each chapter is one Tagesordnungspunkt with its own title/description and speeches (one `agendaItem` per TOP, `id = "TOP-{n}"`), without DE-SH's per-speech over-resolution (§3.5) or TW's coarse grouping by speech kind.

#### 2.21 DE-HH (Hamburgische Bürgerschaft): video spine + subtitle text, then experimental PDF→TEI text, server-cut per-speech clip, real wall-clock, source-native UUID `originMediaID`

- **Video spine + subtitle text until the protocol, then experimental PDF→TEI text (DE-SH/DE-BY/DE-BW regime).** Each sitting carries text from one source. Until the Plenarprotokoll is published (3.5 to 5.5 months after the sitting), each speech carries the mediathek's WebVTT subtitles (from 2022-06-15; speech recognition, corrected for the mediathek), fetched for the speech's own clip and so timed against it: `textContents[].type = "generated"` with cue-derived sentence timings, no aeneas (the align stage only stamps `debug.alignSource = "subtitles"`). The subtitles follow the spoken words without interjections or speaker names. Once the PDF (ParlDok) is parsed via `optv.shared.pdf2tei`, it is joined onto the per-speech video spine in the merger instead (`type = "proceedings"`, unmatched speeches keep `[]`) and aligned with aeneas against each speech clip; a sitting already published with subtitles is re-run with `--rebuild` from a queue. The PDF path is **experimental and unvalidated** (no Whisper-QC/text-fidelity audit) and not yet platform-ready.
- **Per-speech video is a server-cut HLS clip (the PT model).** The source page lists one server-side-clipped HLS master per Tagesordnungspunkt (`/hls/clipFrom/{ms}/clipTo/{ms}/…`, ms into the day's recording) and each speech's offset + duration within it; the server cuts any range, so narrowing `clipFrom`/`clipTo` to the speech gives the speech's own clip, which is `videoFileURI` (no fragment; `media.duration`, `additionalInformation.startOffset = 0` / `endOffset = duration`). The sign-language stream of the same range is in `additionalInformation.signLanguageVideoFileURI`.
- **Per-speech wall-clock times.** Each speech has absolute wall-clock timestamps in the source. The pipeline emits them as UTC `dateStart`/`dateEnd` and sets `debug.timesAreVideoRelative = false`. The TOP-relative offsets (used to cut the speech clip) and the wall-clock times (used for display) are two separate reference frames.
- **Source-native per-speech identity.** A stable UUID per speech (the media record's id) is `media.originMediaID`; with no joint media+proceedings id there is no speech-level `originID` (DE-BY/DE-BW synthesise an id from position/offset). WP 22 pages also carry a numeric legacy id (`debug.speechLegacyId`). The speaker-function field is overloaded (the faction for MPs but a government role for senators), so the parser routes party values to `faction` and everything else to `role`.
- **Two-level period axis (DE-BY/DE-BW class).** `electoralPeriod.number = 23` is a sequential Wahlperiode and `session.number` is the Sitzungsnr, so the key `23{NNN}` fits the platform slots. The hierarchy has two levels only, with no dropped intra-term super-level (§3.4/§4.2 do not apply).
- **Agenda granularity per TOP.** Each video is one Tagesordnungspunkt with its own title and TOP number, and its speeches are joined to it; one `agendaItem` per TOP (`id = "TOP-{n}"` when numbered, else a capped title slug), without DE-SH's per-speech over-resolution (§3.5).

#### 2.22 DE-NI (Niedersächsischer Landtag): video spine + experimental VTT text, typed JSON API with per-speech stable speaker IDs and time-aligned VTT text

- **Video spine + experimental VTT text:** unlike the Landtage that publish PDF only, DE-NI's source has machine-readable, **time-aligned** text (WebVTT subtitles per subject). The subtitle text follows the Plenarprotokoll nearly word for word, but without interjections and without speaker labels, so it is assigned to speeches by time window only. Cue times count from the agenda item's start in the stream, shifted by a per-item offset (`vttOffset`). `parsers/vtt2json.py` places the cues in the stream accordingly and splits them by the speech windows, and the merger attaches them to the per-speech spine by `speechIndex` (`attach_text_by_index`). Matched speeches therefore have `textContents` **with cue-derived sentence timings**, and there is no separate aeneas alignment step (only `ner` runs). This VTT text path is **experimental and unvalidated** and not yet platform-ready. The merger also records `media.additionalInformation.subtitleVttURI`.
- **Per-speech video is the PT model (a per-speech server-side HLS clip), but parameterised**, with no separate file per speech: a clip endpoint returns a server-side-clipped playlist of the one stream per Sitzung, so the clip URL **is** the speech. As with DE-HH's server-cut clip, and unlike DE-BW's per-part MP4 with fragment, there is no media fragment. The server rounds the clip out to whole HLS segments (1 s or 10 s, depending on the stream), so it can start up to one segment before the speech. `media.additionalInformation.clipStartInStreamSecs` is that second, and sentence timings count from it.
- **Per-speech wall-clock times** (DE-HH class): `dateStart`/`dateEnd` come from the stream start time plus the per-speech offset, so `debug.timesAreVideoRelative = false`. WP 18 streams have no start time; it is estimated from the agenda items' start times, given to the minute (`debug.streamStartEstimated`).
- **Joint debates: one speech, several agenda items** (the ES class). Jointly debated agenda items list the same speech records. With one `agendaItem` per speech, the pipeline emits each speech once, under the first item of the debate, and keeps the others in `debug.jointAgendaItems`.
- **Source-native person identity.** Each speech has a UUID (used as Stage 2 `originID`) **and** a stable Abgeordneten-ID (used as `originPersonID`). The latter is a person identifier supplied by the parliament and a candidate for the §4.4 `originPersonID` field.
- **Three-level temporal hierarchy** (the DE-ST / DE-SH class, not DE-HH's pure two-level): **Wahlperiode > Tagungsabschnitt > Sitzung**. OPTV's `session.number` is the Sitzung. The Sitzung number is unique within the Wahlperiode, so the flat `19{NNN}` key works, and the dropped intra-term super-level (Tagungsabschnitt) is kept in `meta.tagungsabschnitt`/`debug` (§3.4/§4.2 apply).
- **`fraktion` is always the party** (even the presiding chair retains their party), the opposite of DE-HH's overloaded function field. The role lives in a separate `function` field (e.g. `Landtagspräsidentin`, `Ministerin für Inneres, Sport und Digitalisierung`), set for chair and government speakers; it is emitted as `people[].role`, and the chair's `context` (president, vice-president) comes from it. Government members' `fraktion` varies: some carry their party, others none, so some government speeches carry no faction.

#### 2.23 DE-NW (Landtag Nordrhein-Westfalen): video spine + experimental HTML-protocol text, parliament-native MdL id + real wall-clock

- **Video spine + experimental text from the HTML protocol:** the Plenarprotokoll is published as Word-export HTML with a marked speaker line per contribution, so DE-NW parses it directly instead of the PDF (no `optv.shared.pdf2tei` TEI step). The parser groups the speaker lines into one turn per spine speech (the chair's remarks, interposed questions and short interventions stay inside the speech they interrupt; the chair's opening of the sitting is its own turn), and the merger joins the turns onto the per-speech video spine per agenda item with the shared `join_text_to_spine`. Matched speeches carry verbatim `textContents` (unmatched keep `[]`), with the chair and questioners attributed in `textBody` and the chair listed in `people[]`; `align`/`ner` are wired. **Experimental and unvalidated** (no Whisper-QC/text-fidelity audit) and not yet platform-ready.
- **Per-speech video is the SE/DE-SH `#t=start,end` offset model** (one HLS stream per session, per-speech windows by media fragment + `additionalInformation.startOffset/endOffset`), but with an **offset-source variant**: the precise offsets are not in the session page. They are rendered server-side only when a single speech is selected, so each one takes a request of its own and there is no bulk feed. Each window ends at the next listed speech's start, so the chair's hand-over stays in the clip; when the next listed speech starts more than 5 minutes after the speech's own end (an item without speech list in between, e.g. the Fragestunde), the speech's own end is used.
- **Per-speech wall-clock times** (DE-BY / DE-HH / DE-NI / DE-SH class): the session header carries the scheduled session start as a full ISO datetime, so `dateStart`/`dateEnd` = session start + offset and `debug.timesAreVideoRelative = false`. The header's UTC offset is the server's on the day of the request, so only its local date and time are used, localised to Europe/Berlin.
- **Parliament-native person id** (the DE-NI / NO `personID` class): the source carries an MdL id for sitting members and a function id for chair/government speakers, emitted as `people[].originPersonID` (the §4.4 candidate field).
- **Separate `fraktion` + `funktion` fields, simpler than DE-HH's overloaded function field:** `fraktion` is always the party (empty for chair/government), `funktion` the chair/government role. The parser maps them directly to `faction` and `role` and needs no heuristic to tell them apart.
- **Two-level period axis (DE-BY/DE-BW/DE-HH class).** `electoralPeriod.number = 18` is a sequential Wahlperiode and `session.number` is the Sitzungsnr, so the key `18{NNN}` fits the platform slots. The hierarchy has two levels only, with no dropped intra-term super-level (§3.4/§4.2 do not apply).

#### 2.24 DE-SN (Sächsischer Landtag): video spine + experimental PDF→TEI text, daily-stream `#t=` offset model with both offsets inline + real wall-clock

- **Video spine + experimental PDF→TEI text (DE-SH/DE-BY/DE-BW/DE-HH regime):** the Plenarprotokoll PDF is parsed via `optv.shared.pdf2tei` and joined onto the per-speech video spine in the merger, so matched speeches carry verbatim `textContents` (unmatched keep `[]`); `align`/`ner` are wired. The mediathek list has no chair turns and the session page lists them without a name, so the presiding officer comes from the protocol's chair lines: matched speeches list them in `people[]` (`president`/`vice-president`). **Experimental and unvalidated** (no Whisper-QC/text-fidelity audit) and not yet platform-ready.
- **Per-speech video is the SE/DE-SH `#t=start,end` offset model on a per-DAY HLS stream.** One daily HLS recording per calendar date; per-speech windows by media fragment + `additionalInformation.startOffset/endOffset`. Unlike DE-BW (which carries only a start offset and synthesises the end as the next speech's start), DE-SN's source gives **both** start and end offsets inline; the end offsets mostly overrun the next speech's start, so each end is clamped to it.
- **Per-speech wall-clock times** (DE-BY / DE-HH / DE-NI / DE-NW / DE-SH class): each speech carries a wall-clock time, so `dateStart`/`dateEnd` are absolute: German local time, emitted with its Europe/Berlin UTC offset (`debug.timesAreVideoRelative = false`). The clip offsets and the wall-clock are two separate reference frames (the daily stream starts a few minutes before the first speech).
- **Two-level period axis (DE-BY/DE-BW/DE-HH/DE-NW class).** `electoralPeriod.number = 8` is a sequential Wahlperiode and `session.number` is the Sitzungsnr, so the key `08{NNN}` fits the platform slots. The hierarchy has two levels only, with no dropped intra-term super-level (§3.4/§4.2 do not apply). (Multi-day Sitzungen exist, each its own daily HLS stream, but each speech carries its own date, so the calendar-day split is handled without a Tagung level.) The list's Wahlperiode filter files WP 8's constituent sitting (2024-10-01) under WP 7, so the scraper derives each speech's WP from its date.
- **Per-TOP agenda from a per-speech `thema`.** Each speech carries a TOP number plus the agenda item's full official title with its Drucksache numbers (`thema`, identical to the session page), so `agendaItem.title` is richer than DE-SH's thin `thema` (§3.5); `id = "TOP-{n}"`. An Aktuelle Stunde holds several debates under one TOP and so one `agendaItem`; the per-debate titles are only in the REDAS debate records, which carry no TOP number.

---

## 3. Structural inconsistencies the model can't currently express

Each finding labels the layer where the fix belongs (Tools / Schema / Platform).

### 3.1 [CRITICAL] Platform composite ID slot widths break for EU and SE

**Symptom:** The platform builds `SessionID = parliament + period(%03d) + session(%04d)` at import time, and `getInfosFromStringID()` parses it by length.

| Parliament | period digits | session digits | composite | parser verdict |
|---|---|---|---|---|
| DE | 3 (018) | 4 (0231) | `DE-0180231` (7) | session ✓ |
| DE-RP | 3 (018) | 4 (0085) | `DE-RP-0180085` (7) | session ✓ |
| DE-ST | 3 (008) | 4 (0105) | `DE-ST-0080105` (7) | session ✓ (Sitzungsperiode lost in flattening) |
| DE-SH | 3 (020) | 4 (0119) | `DE-SH-0200119` (7) | session ✓ (Tagung lost in flattening) |
| DE-BY | 3 (019) | 4 (0054) | `DE-BY-0190054` (7) | session ✓, pure 2-level; nothing lost in flattening |
| DE-BW | 3 (017) | 4 (0118) | `DE-BW-0170118` (7) | session ✓, pure 2-level; nothing lost in flattening |
| DE-HH | 3 (023) | 4 (0018) | `DE-HH-0230018` (7) | session ✓, pure 2-level; nothing lost in flattening |
| DE-NI | 3 (019) | 4 (0080) | `DE-NI-0190080` (7) | session ✓ (Tagungsabschnitt dropped to `meta.tagungsabschnitt`) |
| DE-NW | 3 (018) | 4 (0117) | `DE-NW-0180117` (7) | session ✓, pure 2-level; nothing lost in flattening |
| DE-SN | 3 (008) | 4 (0025) | `DE-SN-0080025` (7) | session ✓, pure 2-level; nothing lost in flattening |
| ES | 3 (015) | 4 (0094) | `ES-0150094` (7) | session ✓ |
| AT | 3 (027) | 4 (0144) | `AT-0270144` (7) | session ✓, pure 2-level; nothing lost in flattening |
| IT | 3 (019) | 4 (0731) | `IT-0190731` (7) | session ✓, pure 2-level; nothing lost in flattening |
| PL | 3 (010) | 4 (0068) | `PL-0100068` (7) | session ✓, pure 2-level; a session is a sitting of one or more days, the day is not in the id |
| TW | 3 (011) | 4 (5011) | `TW-0115011` (7) | session ✓ (digits fit, but `session.number=5011` is a composite encoding of session period × 1000 + meeting number) |
| EU | 3 (010) | 8 (20251008) | `EU-01020251008` (11) | **mis-parsed as media** (length ≥ 8) |
| SE | 4 (2025) | 3 (122) | `SE-2025122` (7) | length matches session, BUT period substring is split at pos 3 → period=`"202"`, session=`"5122"` → **wrong values** |
| FI | 4 (2023) | up to 4 (`3058`) | `FI-20233058` (8/11) | **same class as SE**: `electoralPeriod.number=2023` (vaalikausi start year) overflows the 3-digit period slot; `session.number` is the term-unique encoding `(year-2023)*1000+number` |
| NL | 4 (2025) | up to 4 (`1023`) | `NL-20251023` (8) | **same class as FI**: `electoralPeriod.number=2025` (the year the House was elected; its terms have no number) overflows the 3-digit period slot; `session.number` is the term-unique encoding `(session year-2025)*1000+number` |
| DK | 4 (2026) | 4 (`1007`) | `DK-20261007` (8) | **same class as NL**: `electoralPeriod.number=2026` (the year the Folketing was elected; its terms have no number) overflows the 3-digit period slot; `session.number` is the term-unique encoding `(samling year-2025)*1000+number` |
| NO | 3 (022) | 5 (11517) | `NO-02211517` (8) | **mis-parsed as media** (length ≥ 8): `session.number = moteid` (globally-unique 5-digit) overflows the 4-digit slot, same class as EU. The slot-fitting alternative (sesjon-year ordinal) is the §3.4 fix |
| FR | 3 (017) | 4 (`2254`) | `FR-0172254` (7) | session ✓ (digits fit); `session.number = (year-2024)*1000 + type_offset + num` (TW/FI composite-encoding class), but unlike SE/FI `electoralPeriod.number = 17` stays a sequential legislature |
| PT | 3 (017) | 4 (`1059`) | `PT-0171059` (7) | session ✓ (digits fit); `session.number = sessão_legislativa*1000 + reunião` (TW/FI/FR composite-encoding class); like FR `electoralPeriod.number = 17` stays a sequential legislatura |

*Note on DE-SH:* it fits the slots: `session.number = 119` (Landtagssitzung), `electoralPeriod.number = 20`. The divergence is the Tagung level (1–42 within the term), which is dropped to `meta.tagung`, as DE-ST's is to `meta.sitzungsperiode`. The §3.4 / §4.2 redesign would promote it to `electoralPeriod.subPeriod.number`.

**Fix:**
- **Tools, recommended:** Stop encoding semantic information into oversized integer fields. Allocate sequential `session.number` for EU (plenary-day counter within term). For SE, switch `electoralPeriod.number` semantics to *valperiod* (4-year electoral term) and use riksmöte as a `subPeriod` (see §4.2). For NO, scope `session.number` to a computed sesjon-year ordinal via `subPeriod` (a small integer that fits the slot) and keep the globally unique `moteid` as `originID` only. NO currently sets `session.number = moteid`, which is unique but overflows the slot. All the recommended values are small integers that fit the slots.
- **Platform, alternative:** Replace length-based parsing with a per-parliament regex registry in config (`$config["parliament"]["DE"]["idFormat"]`). Each parliament declares its own widths. This is backwards compatible for DE. It doesn't fix the mismatch in the data (SE's year-as-period is still semantically wrong, NO's `moteid` collisions still happen at the data-model level), it only stops it from crashing.

### 3.2 [HIGH] Media is not 1:1 with speech

The Bundestag baseline assumes one video per speech. Most other parliaments have one recording per session (or per debate / per meeting-part) and address per-speech windows by some offset mechanism. The platform's `media` table assumes one video per speech and has no offset columns. The parliaments represent this in four ways:

- **URI media fragment** (`#t=start,end` on a shared recording): SE, DE-SH, DE-BW, DE-NW, DE-SN, FR, IT, DK. This works end-to-end today, because the fragment is in the URI and the player honours it.
- **Metadata offset** (`additionalInformation.startOffset`, no offset column on the platform side): EU. The UI cannot seek to it.
- **Server-side clip** (the source serves a per-speech clipped HLS stream): PT (per-speech clip), DE-HH (per-speech range cut from the day's recording), DE-NI (parameterised per-speech clip), NL (clock-time range cut from the calendar day's recording), PL (clock-time range cut from the sitting day's recording). The `videoFileURI` is a per-speech URL that the player streams directly, without fragment or offset column.
- **Native per-speech file** (the source's native granularity is the speech): DE-BY serves one HLS master per speech, so media is 1:1 and the platform needs nothing new, as for DE/DE-RP.

**DE-BE is the most extreme variant:** both media *and* text are session-level, so the offset workaround cannot be used until a spine has been built. See the questions in §4.5/§4.7.

**Fix (Schema + Platform):** Promote `media.startOffset` and `media.endOffset` (seconds, floats) to first-class Stage 2 fields. Tools-side: emit them for EU (currently buried in `additionalInformation`) and SE (currently in URI fragment). Platform-side: add `MediaStartOffset` / `MediaEndOffset` columns; player honours them via HLS `#t=` fragments. The server-side-clip and native-per-speech-file parliaments need nothing new.

### 3.3 [HIGH] EU originalLanguage hardcoded; multilingual `textContents` never emitted

EU emits a single English `textContents[]` with `originalLanguage: "en"`, whatever language the speech was given in. The source has verbatim text in all 24 EP languages, and none of it is captured. The platform's `text` table is already keyed on `(MediaID, TextType, TextLanguage)` and supports multiple rows per media, so the infrastructure is there.

**Fix (Tools):** Emit the actual per-speech `originalLanguage`, and one `textContents[]` entry per available language rendering. **Platform:** verify that the import path writes multiple `text` rows when given multiple `textContents[]` entries (currently appears single-call).

### 3.4 [HIGH] `electoralPeriod.number` mixes integer-term and year encodings

`electoralPeriod.number` is meant to be the electoral term: the multi-year period between general elections. The local names (Wahlperiode, Legislatura, Législature, 屆, Stortingsperiode, …) are translations of that one concept and make no structural difference. What differs is **how the term is encoded**:

| Encoding | Parliaments | Consequence |
|---|---|---|
| Small sequential integer | DE (21) and the German Landtage, AT (27), ES (15), EU (10), TW (11), FR (17), PT (17), IT (19), PL (10), NO (22)¹ | Fits the 3-digit slot; the model's intent |
| 4-digit year | DK (2026), FI (2023), NL (2025), SE (2025) | Overflows the 3-digit slot (§3.1); not numerically comparable to the integer codes |

¹ NO's source is a `"2025-2029"` year-range string, normalised to a synthetic sequential int.

So the field cannot be compared across parliaments, for one reason: DK, FI, NL and SE encode it as a year where the others use a sequential integer. **SE has a second, deeper problem:** its year is the wrong *level*. The *riksmöte* is an annual session below the 4-year *valperiod* (the actual term), so SE's `number` denotes a sub-period, not the term. FI's 2023, NL's 2025 and DK's 2026 are at least the term itself (the *vaalikausi* start year; the year the House or the Folketing was elected, whose terms have no number), only written as a year.

(SE's choice of the annual session is one case of a wider gap: NO, SE, FI, FR, PT, NL, DK, DE-ST and DE-SH all have an intra-term level the flat model can't express. Every parliament except SE keeps `electoralPeriod.number` on the term and puts the sub-level into `session.number` or `meta.*`. Only SE makes the sub-period the period number. See §4.2.)

**Fix (Schema):** Promote `electoralPeriod` from `{number: int}` to an object with more fields:
```json
"electoralPeriod": {
  "number": 16,
  "label": "2022–2026",
  "type": "term",
  "subPeriod": {
    "number": 4,
    "label": "Riksmöte 2025/26",
    "type": "year_range"
  }
}
```
- `type` ∈ `"term" | "year_range" | "session_year"` documents the semantic.
- Optional `subPeriod` accommodates SE's two-level structure (valperiod + riksmöte) and NO's two-level structure (stortingsperiode + sesjon); could carry EU annual sessions later.
- Platform: store `ElectoralPeriodLabel`, `ElectoralPeriodType`; backwards compatible (existing 3-digit number stays).

### 3.5 [MEDIUM] Agenda granularity varies by source, not by parliament

- DE: 1–8 Tagesordnungspunkte per Sitzung, each with multiple speeches; model fits.
- EU: fine-grained, numbered 1..N per day; the model fits and `agendaItem.number` adds useful structure.
- ES: proceedings-side has none; media-side classifier supplies them; the model fits but the source coverage is uneven.
- SE: each agenda item has a cross-session "matter" ID (`HD01UbU20`), which the model's session-scoped agenda granularity loses.
- TW: speeches are grouped by speech kind (dataset 221: 國是論壇, 法案發言, 質詢, …), a handful of agenda items per meeting; the source names no per-speech agenda point, so the model expects more granularity than exists.
- DE-SH: a per-speech `(TOP-no, thema)` pair, where one TOP number typically corresponds to one agenda item but each speech has its own per-turn `thema`. The merger emits one agenda item per speech with `agendaItem.id = "TOP-{n}"`, so the agenda records are in practice per speech and not per TOP. The model fits but is slightly over-resolved.
- DE-BY / DE-BW / DE-HH / DE-SN: per-TOP granularity, one `agendaItem` per Tagesordnungspunkt (DE-BY: one per motion in the urgent-motions debate); the model fits.
- NL: one `agendaItem` per agenda item of the report, with the report's UUID as `agendaItem.id`; the model fits.
- IT: the source has three levels (agenda item > subject > phase). `agendaItem` is the subject, and the phase survives in `debug.phase` and in `agendaItem.type` only.
- DK: one `agendaItem` per item of the meeting's agenda, and in the question time one per question, with the number on the agenda as `agendaItem.id`; the model fits.
- PL: one `agendaItem` per item of the sitting's agenda, with the number on the agenda as `agendaItem.id`; the votes on an item are speeches of the same item with the type `voting`. The model fits.

**Fix (Schema):** Add optional `agendaItem.originID` (parliament-native stable id). SE populates it with the matter ID. Platform: add `AgendaItemOriginID` column for de-dup on re-import and cross-session matter linking. Document explicitly that the model accepts coarse agenda (TW = one per speech kind) as well as fine (EU = one per item).

### 3.6 [MEDIUM] "Session" is not a unit across parliaments

The label "session" covers different real-world units:

| Parliament | What one Stage 2 session represents |
|---|---|
| DE / DE-RP / DE-ST / DE-SH / DE-BY / DE-BW / DE-HH / DE-NI / DE-NW / DE-SN / ES | one calendar day (one Sitzung / Landtagssitzung / Sesión) |
| AT | one Sitzung, but on most plenary days the main sitting is followed by one or more sittings of a minute or two with numbers of their own, so the date does not identify a session (as in FR) |
| EU | one calendar day (one unnumbered sitting, its parts deemed one sitting by Rule 159), one recording per day |
| SE | one protokoll (calendar day) with sub-debate "anförande" |
| TW | one meeting within a session period within a term |
| NO | one møte (calendar day), one or more video "del" parts |
| FI | one täysistunto (calendar day), one HLS session video with per-speech offsets |
| FR | one séance (sitting; several per calendar day), one HLS séance video with per-speech offsets |
| PT | one reunião plenária (calendar-day sitting), per-speech server-side HLS clips from one session recording |
| NL | one plenaire vergadering (sitting), per-speech clock-time ranges cut from the calendar day's recording |
| IT | one seduta (numbered sitting), one MP4 per part of the recording with per-speech time ranges |
| DK | one møde i salen (numbered meeting), one MP4 with per-speech time ranges computed from clock times |
| PL | one posiedzenie (numbered sitting) of one or more days, one recording per day with per-speech clock-time ranges cut from it |

**Question / fix (Schema):** Decide whether to add an optional `meta.subSession` field (cheap; lossless for TW meeting decomposition; UI displays it). Alternative: promote to first-class level (`Session > Sitting > AgendaItem > Speech`), which breaks every URL.

Lightweight recommendation: optional `meta.subSession` (free-form string) **and** optional `meta.sourceLabel` (replaces TW's ad-hoc `meta.meetingCode`). No URL change, no schema break.

---

## 4. Structural questions for architecture review

These can't be patched; they're decisions about what the model should represent.

### 4.1 Should "sitting" be a first-class level between Session and AgendaItem?

TW packs term/session-period/meeting into one field, so the platform does not keep the session period as a level. DE-ST has a **super-day** level (Sitzungsperiode = multi-day plenary block) above the canonical day-level Sitzung, currently dropped to `meta.sitzungsperiode`. DE-SH has the same shape under a different name (`Tagung`), currently dropped to `meta.tagung`. PL has the day *below* the session: its session is the multi-day sitting itself, and the sitting day survives only in `meta.sittingDays` and in each speech's date. Options:
- (A) Optional `meta.subSession` string: cheap, lossless display.
- (B) Promote to schema level (`Session > Sitting > AgendaItem`): breaks URLs.

Recommendation: (A) plus a clearly-named `meta.sourceLabel` to absorb parliament-specific identifiers without per-parliament special fields. DE-ST already populates `meta.sitzungsperiode` (integer) and DE-SH already populates `meta.tagung`; a future `meta.sourceLabel` could subsume both.

### 4.2 Should electoralPeriod be two-level (term + sub-period)?

SE has two levels (valperiod + riksmöte), and so does NO (stortingsperiode + sesjon). FI has vaalikausi + valtiopäivät year, the latter folded into the `session.number` encoding. FR has législature + session-ordinaire year, folded into `session.number` like FI but with the term kept as an integer. PT has legislatura + sessão legislativa, folded into `session.number` like FR with the term kept an integer. NL has the term, which has no number, + vergaderjaar, folded into `session.number` like FI, with the election year as the period number. DK has the same two levels (the term, which has no number, + samling), folded into `session.number` like NL. DE-ST has Wahlperiode + Sitzungsperiode (currently dropped) and DE-SH has the same shape (Wahlperiode + Tagung). EU and DE could optionally use a second level (annual sessions of a multi-year term). Today the schema flattens, and SE, FI, NL and DK encode the period as a year where the others use a small integer (SE's year is the riksmöte sub-period, not even the term). FR avoids that by keeping the legislature an integer. The `electoralPeriod` schema redesign in §3.4 implements the two-level model: once it lands, SE's riksmöte, NO's sesjon, FI's valtiopäivät year, FR's session-ordinaire year, NL's vergaderjaar, DK's samling, DE-ST's Sitzungsperiode and DE-SH's Tagung can all be promoted to `electoralPeriod.subPeriod.number`.

### 4.3 Should agenda items have stable cross-session identity?

SE uses matter IDs that span sessions; the platform autoincrements per session and loses this. Adding optional `agendaItem.originID` (§3.5) enables cross-session linking without forcing other parliaments to model it.

### 4.4 Should `originPersonID` be a first-class schema field?

SE emits it (Riksdag intressent_id), NO emits it (Stortinget `personID` short codes), DE-NI emits it (Abgeordneten-ID), DE-NW emits it (MdL id), DE-BY emits it (member id of the biography link), NL emits it (the person id of the report), IT emits it (the Chamber's person id), DK emits it (the person id of the transcript), PL emits it (the term and the Sejm's member id). EU has `epId` buried in `additionalInformation`. Bundestag and Yuan have similar identifiers in source data. It is useful as a stable cross-check and, for NO, as the speaker key across sesjoner. Promoting it is an additive change.

### 4.5 What is the model for parliaments where media ≠ 1:1 with speech?

EU, SE, NO and most of the German Landtage have per-session (or per-debate / per-meeting-part) video with per-speech offsets. Today's schema assumes one MP4 per speech. The `startOffset`/`endOffset` fix in §3.2 is the minimum; the broader question is whether the platform should ever slice videos at import time. Recommendation: no; store offsets and let HLS Media Fragments do the work in the player (the parliaments whose source already serves per-speech clips show that this works end-to-end).

### 4.6 How are multilingual transcripts represented?

The platform's DB is multilingual-ready; the pipeline is single-language. EU is the urgent case. NO is a secondary case (Bokmål + Nynorsk officially co-equal; current implementation forces `nb-NO`). FI is a third case (Finnish + Swedish officially co-equal): the sources do not mark a speech's language, so FI detects it from the text and records `originalLanguage` per speech, but runs the pipeline in Finnish throughout. This shows that `originalLanguage` is cheap to record as data even when switching models per speech is not built. Recommend: a Tools-side convention of one `textContents[]` entry per available language; platform writes one `text` row each; UI offers a language switcher.

### 4.7 What does the pipeline do for parliaments with no source-side speech enumeration?

There are three regimes, distinguished by which streams carry per-speech identity:

- **Both streams have per-speech identity** (DE, DE-RP, DE-ST, ES, EU, SE, TW, NO, FI, FR, PT, IT), or the text stream carries the speeches together with their timing (NL, DK, PL). The merger does its normal job.
- **Only the media stream has source-side per-speech identity** (DE-SH, DE-BY, DE-BW, DE-HH, DE-NI, DE-NW, DE-SN: video ✓, the text is not per-speech at source). The media spine defines the speeches, and the per-speech text is **reconstructed and joined onto it**, since the source does not provide it per speech. For the PDF Landtage this goes via `optv.shared.pdf2tei` (PDF → TEI → text joined on by speaker/agenda match, which also adds the presiding officer named in the matched text to `people[]` as `president`/`vice-president`/`interim-president` and gives the chair's lines in `textBody` the chair's name and `speakerstatus`). For DE-NW it comes from the speaker lines of the HTML protocol (grouped into one turn per spine speech and joined the same way, per agenda item), and for DE-NI from time-aligned WebVTT subtitles attached by `speechIndex`. DE-HH has the WebVTT subtitles of each speech's own clip until its protocol PDF is published and joined. Matched speeches have `textContents` and unmatched ones keep `[]`; the per-speech clip with its speaker and agenda metadata is usable on its own. **These text paths are experimental and unvalidated (no Whisper-QC/text-fidelity audit) and not yet platform-ready;** the open problem is the quality of the reconstruction (PDF extraction and the join of text and spine, or VTT placement), parliament by parliament.
- **Neither stream has per-speech identity** (DE-BE today). No merger can run; the parliament defers until a structured source materialises.

For the third regime, the options are:
- **(a) Accept third-party spine sources** with documented quality caveats and provenance metadata. Cheap to adopt, and it brings a large number of regional parliaments within reach. Risk: opaque upstream dependency, hard to validate against truth.
- **(b) Write parliament-specific spine extractors** (PDF parsers, or audio diarization for video-only sources). High quality, full control. Cost: significant effort per parliament.
- **(c) Defer the parliament** until a structured source materialises. Simple, but it doesn't scale, since every parliament that publishes PDF-only proceedings is in the same position.

Recommendation: don't pre-decide. The "ship one stream now, add the other later" path also unblocks DE-BE if its video side ever gains per-speech segmentation (currently it doesn't). Build a transcript-source parser only when it makes a parliament possible that could not ship otherwise.

---

## 5. Recommended sequencing

The work splits into layers with different blast radii:

1. **Schema 1.1, additive only:** §3.2 `media.startOffset/endOffset`, §3.4 `electoralPeriod` as an object with `subPeriod`, §3.5 `agendaItem.originID`, §3.6/§4.1 `meta.subSession` / `meta.sourceLabel`, §4.4 `people[].originPersonID`. Tools populates new fields; Platform import learns to read them (backwards compatible).

2. **EU/SE structural redesign:** §3.1, changing `session.number` semantics for EU and `electoralPeriod` semantics for SE (move to valperiod). Depends on resolving §4.1 (sitting model) and §4.2 (period model). Requires a data re-emission for the affected parliaments.

3. **Platform-side cross-parliament features:** §3.3 multi-language `text` import path. Concurrent with parliament rollouts.

A breaking schema 2.0 is not needed at present: every structural change above can be made additively.
