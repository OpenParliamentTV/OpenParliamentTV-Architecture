# Integrating Open Parliament TV

This guide is for developers who want to use Open Parliament TV (OPTV) content in their own websites, apps, bots or research tools: link to a speech, to a moment in it or to a quoted sentence, reuse transcripts and video, export records, or follow new speeches. All examples use the German Bundestag instance at `https://de.openparliament.tv`. Every OPTV instance serves the same paths under its own domain (see [SHORTCODES.md](SHORTCODES.md)).

The JSON:API conventions and search parameters are specified in [PLATFORM-API.md](PLATFORM-API.md), example responses are in [PLATFORM-DATAOBJECTS.md](PLATFORM-DATAOBJECTS.md), and every instance has interactive API documentation at `/api/` (e.g. <https://de.openparliament.tv/api/>).

## 1. Before you start

### Licences and attribution

API responses are published under the [ODC Open Database License (ODbL) v1.0](https://opendatacommons.org/licenses/odbl/1-0/), as stated in every response's `meta.api.license`. Video, transcripts and images come from the parliaments and other sources and carry their own terms:

| Content | Creator | Licence |
|---|---|---|
| Video and audio of a speech | `data.attributes.creator` | `data.attributes.license` |
| Transcript | `data.attributes.textContents[].creator` | `data.attributes.textContents[].license` |
| Thumbnails and entity images | `thumbnailCreator` | `thumbnailLicense` |

`license` and `thumbnailLicense` can contain HTML (a link to the terms of use). Wherever you show OPTV content, credit it as "{creator} via Open Parliament TV" and link to the speech page, as the platform itself does.

### Rate limits and API keys

The API (`/api/v1/…`) allows 240 requests per minute per IP address and reports the limit in the `X-RateLimit-Limit` response header. Requests above the limit are answered with `429` and a `Retry-After` header (in seconds). Web pages have a separate limit. If you need more, ask the instance's administrators for an API key and send it in an `X-API-Key: <key>` header (`?apikey=<key>` works as a fallback). A key raises your limit; it grants no additional access.

## 2. Linking to speeches and searches

### Page URLs

Every item has a page and an API resource with the same path:

| Type | Page | API |
|---|---|---|
| Speech (media) | [`/media/DE-0190128021`](https://de.openparliament.tv/media/DE-0190128021) | [`/api/v1/media/DE-0190128021`](https://de.openparliament.tv/api/v1/media/DE-0190128021) |
| Person | [`/person/Q15813142`](https://de.openparliament.tv/person/Q15813142) | [`/api/v1/person/Q15813142`](https://de.openparliament.tv/api/v1/person/Q15813142) |
| Organisation (party, faction, …) | [`/organisation/Q2207512`](https://de.openparliament.tv/organisation/Q2207512) | [`/api/v1/organisation/Q2207512`](https://de.openparliament.tv/api/v1/organisation/Q2207512) |
| Term | [`/term/Q104696754`](https://de.openparliament.tv/term/Q104696754) | [`/api/v1/term/Q104696754`](https://de.openparliament.tv/api/v1/term/Q104696754) |
| Document | [`/document/1034`](https://de.openparliament.tv/document/1034) | [`/api/v1/document/1034`](https://de.openparliament.tv/api/v1/document/1034) |
| Session | [`/session/DE-0190128`](https://de.openparliament.tv/session/DE-0190128) | [`/api/v1/session/DE-0190128`](https://de.openparliament.tv/api/v1/session/DE-0190128) |
| Agenda item | [`/agendaItem/DE-1673`](https://de.openparliament.tv/agendaItem/DE-1673) | [`/api/v1/agendaItem/DE-1673`](https://de.openparliament.tv/api/v1/agendaItem/DE-1673) |
| Electoral period | [`/electoralPeriod/DE-019`](https://de.openparliament.tv/electoralPeriod/DE-019) | [`/api/v1/electoralPeriod/DE-019`](https://de.openparliament.tv/api/v1/electoralPeriod/DE-019) |

People, organisations and terms are identified by their Wikidata ID. To build a page URL, take an item's `links.self` and remove `/api/v1`. Don't build it from the `id`: the `id` inside a relationship is not always in URL form. For example, an agenda item relationship carries `"id": "1673"`, while its URL needs `DE-1673`.

### Speech page parameters

| Parameter | Effect |
|---|---|
| `q`, and any other filter of `/api/v1/search/media` | Highlights the sentences that match the search in the transcript and lists them as jump points in the player. |
| `playresults=1` | Plays the matching sentences one after another, starting with the first. Overrides `t`. |
| `t`, `f`, `c` | Jump to a moment or show a quote, see [section 3](#3-linking-to-a-moment-or-a-quote). |

Example: <https://de.openparliament.tv/media/DE-0190128021?q=Klimaschutzgesetz&playresults=1>

### Searches

`/search` takes the same parameters as `/api/v1/search/media` (see [PLATFORM-API.md](PLATFORM-API.md#2-search)), so any API query can be opened as a result page: <https://de.openparliament.tv/search?q=Klimaschutzgesetz&personID=Q15813142>

Every speech in an API search result carries `_finds`, the sentences that matched the query:

```json
"_finds": [
  {
    "data-start": "11.480",
    "data-end": "16.600",
    "class": "timebased",
    "context": "Ich bin wirklich unglaublich stolz und zufrieden, dass wir hier heute ein <em>Klimaschutzgesetz</em> verabschieden werden. "
  }
]
```

To link to a single hit, add its start time as `t`, the same way OPTV's own result list does: <https://de.openparliament.tv/media/DE-0190128021?q=Klimaschutzgesetz&t=11.480>

## 3. Linking to a moment or a quote

A citation URL opens a speech at a given time and highlights the quoted sentences in the transcript. When it is shared on social media or in a messenger, its preview image is a quote card with the quoted text and the speaker. The "Share quote" dialog on a speech page produces this kind of URL after you select text in the transcript.

```
https://de.openparliament.tv/media/DE-0190128021?t=11.480,16.600&f=IchBinWirk,KlimVeraWerd&c=l
```

| Light (`c=l`) | Dark (`c=d`) |
|---|---|
| ![Quote card for the URL above, light](https://de.openparliament.tv/content/client/images/meta-image.php?type=quote&id=DE-0190128021&t=11.480,16.600&f=IchBinWirk,KlimVeraWerd&c=l) | ![Quote card for the URL above, dark](https://de.openparliament.tv/content/client/images/meta-image.php?type=quote&id=DE-0190128021&t=11.480,16.600&f=IchBinWirk,KlimVeraWerd&c=d) |

| Parameter | Value | Effect |
|---|---|---|
| `t` | `start` or `start,end`, in seconds from the beginning of the speech video, with decimals | The player jumps to `start` and plays; it does not stop at `end`. With both values, the transcript highlights every sentence whose start time lies in the range from `start` (inclusive) to `end` (exclusive). Sentences in comment paragraphs (applause, interjections) are never highlighted. |
| `f` | `prefix,suffix` | A short checksum of the quoted text, see [3.2](#32-computing-f). The quote card requires it. It doesn't change which sentences are highlighted. |
| `c` | `l` (default) or `d` | Light or dark quote card. |

The parameters can be combined with `q` and can appear in any order.

### 3.1 Choosing `start` and `end`

Transcripts are timed per sentence, so a quote always covers whole sentences: use the `timeStart` of the first quoted sentence and the `timeEnd` of the last. Both are in `data.attributes.textContents[].textBody[].sentences[]`, in `/api/v1/media/{id}` and in search results:

```json
"textBody": [
  {
    "type": "speech",
    "speaker": "Klaus Mindrup",
    "speakerstatus": "main-speaker",
    "text": "<p data-type=\"speech\"><span class=\"timebased\" data-start=\"1.000\" data-end=\"8.680\">Sehr geehrter Herr Präsident! </span>…</p>",
    "sentences": [
      { "text": "Sehr geehrter Herr Präsident!", "timeStart": "1.000", "timeEnd": "8.680" },
      { "text": "Liebe Kolleginnen und Kollegen!", "timeStart": "8.680", "timeEnd": "11.480" },
      { "text": "Ich bin wirklich unglaublich stolz und zufrieden, dass wir hier heute ein Klimaschutzgesetz verabschieden werden.", "timeStart": "11.480", "timeEnd": "16.600" },
      { "text": "Das ist ein Riesenfortschritt für unser Land.", "timeStart": "16.600", "timeEnd": "21.000" }
    ]
  },
  {
    "type": "comment",
    "speaker": null,
    "speakerstatus": null,
    "text": "<p data-type=\"comment\">…</p>",
    "sentences": [
      { "text": "(Beifall bei der SPD sowie der Abg. Dr. Anja Weisgerber [CDU/CSU])", "timeStart": "16.600", "timeEnd": "31.360" }
    ]
  }
]
```

The times are strings with three decimals and can be used as they are. This is the transcript structure of the Stage 2 format; [STAGE2-FORMAT.md](STAGE2-FORMAT.md#speaker-status) explains the `speakerstatus` values. Quote only from paragraphs with `"speakerstatus": "main-speaker"`, because the quote card always names the speech's main speaker, even when the quoted sentence was said by the session chair. Speeches that are not aligned to their video (`"aligned": false`) have no sentence times, so you can't cite them by time.

### 3.2 Computing `f`

`f` is built from the quoted text, i.e. the quoted sentences joined with a space:

1. Trim the text and split it at every space character.
2. Take the first three words for the prefix and the last three for the suffix. In quotes of fewer than six words, the two overlap.
3. Reduce each word to a code of up to four characters: remove every character that is not an ASCII letter, ASCII digit or whitespace (punctuation, umlauts, `ß` and `_` are removed), remove whitespace, lowercase it, keep the first four characters and capitalise the first.
4. Join the three codes of the prefix, join the three codes of the suffix, and separate the two with a comma.

| Quoted text | `f` |
|---|---|
| Ich bin wirklich unglaublich stolz und zufrieden, dass wir hier heute ein Klimaschutzgesetz verabschieden werden. | `IchBinWirk,KlimVeraWerd` |
| Sehr geehrter Herr Präsident! | `SehrGeehHerr,GeehHerrPrsi` |
| Danke schön. | `DankSchn,DankSchn` |

JavaScript (equivalent to the share dialog):

```js
function optvWordCode(word) {
  const root = word.replace(/[^\w\s]|_/g, "").replace(/\s+/g, "").toLowerCase();
  return root.slice(0, 1).toUpperCase() + root.slice(1, 4);
}

function optvFragment(quote) {
  const words = quote.trim().split(" ");
  const prefix = words.slice(0, 3).map(optvWordCode).join("");
  const suffix = words.slice(-3).map(optvWordCode).join("");
  return prefix + "," + suffix;
}
```

Python:

```python
import re

def optv_word_code(word):
    root = re.sub(r"[^\w\s]|_", "", word, flags=re.ASCII)
    root = re.sub(r"\s+", "", root).lower()
    return root[:1].upper() + root[1:4]

def optv_fragment(quote):
    words = quote.strip().split(" ")
    prefix = "".join(optv_word_code(w) for w in words[:3])
    suffix = "".join(optv_word_code(w) for w in words[-3:])
    return f"{prefix},{suffix}"
```

`re.ASCII` matters: without it, Python's `\w` keeps umlauts and the codes differ from the share dialog's. The platform only checks that `f` is present and contains nothing but letters, digits, commas and spaces, so a slightly different code still works. Computing it as above gives the same URL as the share dialog.

### 3.3 Quote cards

The quote card is a 1120 × 600 PNG:

```
https://de.openparliament.tv/content/client/images/meta-image.php?type=quote&id=DE-0190128021&t=11.480,16.600&f=IchBinWirk,KlimVeraWerd&c=l
```

It shows the sentences highlighted for the same `t` range, plus the name, photo and faction of the speech's main speaker and the date. When a speech page URL carries both `t` and `f`, the page uses the card as its `og:image` and `twitter:image`, so posting the citation URL shows the card as the preview. You can also embed the PNG directly; it is cacheable for 30 days.

The canonical URL of every speech page (`<link rel="canonical">`, `og:url`) is the bare `/media/{id}`, without parameters.

### 3.4 Pitfalls

- **Keep the commas literal.** The player reads `t` from the address without URL-decoding it, so `t=11.480%2C16.600` neither jumps to nor highlights the quote. Build the query string yourself rather than with `urlencode()` or `URLSearchParams`, which both encode the comma. The quote card accepts both forms.
- **No `#t=` on speech pages.** Media fragment syntax is ignored on `/media/…`. It only works on the video file itself ([section 4](#4-video-subtitles-and-iiif)).
- **`t` without `f`** jumps and highlights, but the preview image is the speech's regular image instead of the quote card.

### 3.5 Example: from a word to a citation

This script searches one day's speeches for a word, takes the first main-speaker sentence that contains it, and prints the citation URL and its quote card. It needs only the Python standard library.

```python
import json
import re
import urllib.parse
import urllib.request

BASE = "https://de.openparliament.tv"


def get_json(url):
    with urllib.request.urlopen(url) as response:
        return json.load(response)


def word_hash(word):
    root = re.sub(r"[^\w\s]|_", "", word, flags=re.ASCII)
    root = re.sub(r"\s+", "", root).lower()
    return root[:1].upper() + root[1:4]


def fragment(quote):
    words = quote.strip().split(" ")
    prefix = "".join(word_hash(w) for w in words[:3])
    suffix = "".join(word_hash(w) for w in words[-3:])
    return f"{prefix},{suffix}"


def find_quote(word, date):
    """First timed main-speaker sentence containing `word` on `date` (YYYY-MM-DD)."""
    query = urllib.parse.urlencode({"q": word, "dateFrom": date, "dateTo": date})
    result = get_json(f"{BASE}/api/v1/search/media?{query}")
    for media in result["data"]:
        for text in media["attributes"]["textContents"]:
            for paragraph in text["textBody"]:
                # The quote card names the speech's main speaker, so quote only them.
                if paragraph.get("speakerstatus") != "main-speaker":
                    continue
                for sentence in paragraph["sentences"]:
                    if word.lower() in sentence["text"].lower() and sentence.get("timeStart"):
                        return media, paragraph, sentence
    return None


def citation_urls(media_id, start, end, quote, word=None, theme="l"):
    # The comma in t and f must stay a literal ",": do not urlencode these values.
    params = f"t={start},{end}&f={fragment(quote)}&c={theme}"
    page = f"{BASE}/media/{media_id}?{params}"
    if word:
        page += "&q=" + urllib.parse.quote(word)
    card = f"{BASE}/content/client/images/meta-image.php?type=quote&id={media_id}&{params}"
    return page, card


found = find_quote("Klimaschutzgesetz", "2019-11-15")
if found:
    media, paragraph, sentence = found
    page, card = citation_urls(media["id"], sentence["timeStart"], sentence["timeEnd"],
                               sentence["text"], word="Klimaschutzgesetz")
    print(f"{paragraph['speaker']}: „{sentence['text']}“")
    print(page)
    print(card)
```

Output:

```
Klaus Mindrup: „Ich bin wirklich unglaublich stolz und zufrieden, dass wir hier heute ein Klimaschutzgesetz verabschieden werden.“
https://de.openparliament.tv/media/DE-0190128021?t=11.480,16.600&f=IchBinWirk,KlimVeraWerd&c=l&q=Klimaschutzgesetz
https://de.openparliament.tv/content/client/images/meta-image.php?type=quote&id=DE-0190128021&t=11.480,16.600&f=IchBinWirk,KlimVeraWerd&c=l
```

The [Plenum First Said](https://github.com/ungeschneuer/plenum_first_said) bot works this way: it posts words said in the Bundestag for the first time and links each one to the sentence it was said in, so the post's preview is the quote card.

## 4. Video, subtitles and IIIF

### Video and subtitles

`videoFileURI` and `audioFileURI` point to the parliament's own media files, and all OPTV times are relative to them. Each speech's transcript is also available as WebVTT, with one cue per timed sentence:

```
https://de.openparliament.tv/api/v1/media/DE-0190128021/transcript.vtt
```

The optional `type` parameter (`proceedings` for the official record, `generated` for automatic transcription) and `lang` parameter select a transcript. Without them you get the official record in the instance's default language. The endpoint sends `Access-Control-Allow-Origin: *`, and so does the Bundestag's video host, so a plain HTML5 player works on any site. A [media fragment](https://www.w3.org/TR/media-frags/) (`#t=start,end`) on the video file makes the browser play just the quoted range:

```html
<video controls crossorigin="anonymous"
       src="https://cldf-od.r53.cdn.tv1.eu/1000153copo/ondemand/app144277506/145293313/7401920/7401920_h264_720_400_2000kb_baseline_de_2192.mp4#t=11.48,16.6">
  <track kind="subtitles" srclang="de" label="Deutsch" default
         src="https://de.openparliament.tv/api/v1/media/DE-0190128021/transcript.vtt">
</video>
```

Browsers load a subtitle track from another origin only when the `<video>` has `crossorigin`, and that in turn requires CORS headers on the video file. If a parliament's video host doesn't send them, leave `crossorigin` out and serve the VTT from your own domain.

### IIIF

Speeches and sessions are also available as [IIIF Presentation API 3.0](https://iiif.io/api/presentation/3.0/) resources, for IIIF viewers and annotation tools:

| Resource | URL |
|---|---|
| Speech manifest | [`/api/v1/media/DE-0190128021?format=iiif`](https://de.openparliament.tv/api/v1/media/DE-0190128021?format=iiif) |
| Session manifest, one canvas per speech | [`/api/v1/session/DE-0190128?format=iiif`](https://de.openparliament.tv/api/v1/session/DE-0190128?format=iiif) |
| Collection of a parliament | [`/api/v1/iiif/collection/DE`](https://de.openparliament.tv/api/v1/iiif/collection/DE) |
| Collection of an electoral period | [`/api/v1/iiif/collection/DE/DE-019`](https://de.openparliament.tv/api/v1/iiif/collection/DE/DE-019) |
| Search results as a collection | [`/api/v1/iiif/search?q=Klimaschutzgesetz`](https://de.openparliament.tv/api/v1/iiif/search?q=Klimaschutzgesetz) |

Instead of `?format=iiif`, you can also request a manifest with `Accept: application/ld+json`. Manifests reference the WebVTT transcript as a `supplementing` annotation. Entity mentions appear as `tagging` annotations, with media fragment selectors such as `t=70.94,85.3`.

## 5. XML exports

Speeches and sessions are available as XML in two parliamentary exchange formats:

| Format | Speech | Session |
|---|---|---|
| [Akoma Ntoso](https://docs.oasis-open.org/legaldocml/akn-core/v1.0/akn-core-v1.0-part1-vocabulary.html) 1.0 | [`/api/v1/media/DE-0190128021?format=akn`](https://de.openparliament.tv/api/v1/media/DE-0190128021?format=akn) | [`/api/v1/session/DE-0190128?format=akn`](https://de.openparliament.tv/api/v1/session/DE-0190128?format=akn) |
| TEI following the [ParlaMint](https://github.com/clarin-eric/ParlaMint) conventions | [`/api/v1/media/DE-0190128021?format=parlamint`](https://de.openparliament.tv/api/v1/media/DE-0190128021?format=parlamint) | [`/api/v1/session/DE-0190128?format=parlamint`](https://de.openparliament.tv/api/v1/session/DE-0190128?format=parlamint) |

`format=akomantoso` and `format=tei` are aliases, and `Accept: application/akn+xml` or `Accept: application/tei+xml` work as well. Both formats keep the link to the video: Akoma Ntoso links each speaker's turn (`<speech>`) to `videoFileURI#t=start,end`, and ParlaMint ties each sentence to a `<timeline>`.

## 6. Feeds

Feeds list the 50 most recent items, newest first, as RSS 2.0 by default or as Atom with `?format=atom`:

| Feed | URL |
|---|---|
| New speeches | [`/feed/media`](https://de.openparliament.tv/feed/media) |
| New sessions | [`/feed/sessions`](https://de.openparliament.tv/feed/sessions) |
| Speeches by a person | [`/feed/person/Q15813142`](https://de.openparliament.tv/feed/person/Q15813142) |
| Speeches by members of an organisation | [`/feed/organisation/Q2207512`](https://de.openparliament.tv/feed/organisation/Q2207512) |
| Speeches on a term, document or agenda item | [`/feed/term/Q104696754`](https://de.openparliament.tv/feed/term/Q104696754), [`/feed/document/1034`](https://de.openparliament.tv/feed/document/1034), [`/feed/agendaItem/DE-1673`](https://de.openparliament.tv/feed/agendaItem/DE-1673) |
| Speeches in a session | [`/feed/session/DE-0190128`](https://de.openparliament.tv/feed/session/DE-0190128) |
| Search results | [`/feed/search?q=Klimaschutzgesetz`](https://de.openparliament.tv/feed/search?q=Klimaschutzgesetz), with any `/api/v1/search/media` parameter |

## 7. Reference

- [PLATFORM-API.md](PLATFORM-API.md): response envelope and search parameters
- [PLATFORM-DATAOBJECTS.md](PLATFORM-DATAOBJECTS.md): example responses for every item type
- [PLATFORM-URLS.md](PLATFORM-URLS.md): all frontend and API URL patterns
- [STAGE2-FORMAT.md](STAGE2-FORMAT.md): the transcript structure (`textContents`, `speakerstatus`, sentence timings)
- `/api/` on every instance: interactive API documentation, with the OpenAPI specification at `/api/openapi.yaml`
