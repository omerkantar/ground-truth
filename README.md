# Ground Truth

**An interactive timeline of who documents al-Araqib, from where, with what tools, and who can't.**

Live site: **https://ground-truth.oli.zone**

Ground Truth follows 44 records about al-Araqib, an unrecognised Bedouin village in the Naqab/Negev, from the Ottoman Land Code of 1858 to July 2026. Every record is asked the same four questions:

| # | Question | What it asks of the record |
|---|---|---|
| 01 | **Who documents?** | Who made the record, and for whom |
| 02 | **From where?** | The vantage point: orbit, aircraft, kite, ground, below ground, or paper and archive |
| 03 | **With what tools?** | The instruments: registers, film cameras, kite rigs, photogrammetry, courts |
| 04 | **Who can't?** | Who is left out of the record, and what it cannot show |

The site was made for **Practice Atlas** (Elisava, MAIAD), Group 02 "The documenters". We used it to read Forensic Architecture's investigation [*Destruction and Return in al-Araqib*](https://forensic-architecture.org/investigation/destruction-and-return-in-al-araqib) (2015 to now) against the longer history of the land and its record.

---

## Why the timeline starts in 1858

FA's work begins in 2015, but the documents it argues against are much older. The Ottoman category of "dead land" (*mawat*) became what Kedar, Amara and Yiftachel call the **Dead Negev Doctrine**. In 2012 the Beersheba District Court still relied on it when it rejected the al-Uqbi family's land claims. Only the long record shows what FA's method changed, and what it did not.

## What you can do on the site

- **Move through time.** Scroll sideways, use the `←` `→` keys, press *Earlier* / *Later*, or click anywhere on the time axis.
- **Read one record.** The left panel shows the date, title, a short text, the four answers, related media, and the sources for that record.
- **Read through one question.** The buttons at the top (or keys `1` to `4`) switch every card on the timeline to its answer for that question. *See all 44 answers* opens them as one list, grouped by era. Press the same key again, `0` or `Esc` to clear.
- **Watch the land change.** The schematic map on the right is redrawn for each date. Layers switch on and off as houses, forests, graves and kite surveys appear and disappear. The map is not to scale.
- **See the vantage point.** The *From where* ladder next to the map lights up the vantage of the current record: Orbit, Aircraft, Kite, Ground, Below ground, or Paper and archive.
- **Compare two readings.** Under the map, *Official record says* and *Memory and counter-record say* show how the state and the community describe the same date.
- **Count the demolitions.** A small chart shows cumulative demolitions since 27 July 2010, using dated news counts.
- **Open the archive.** *About & all sources* lists the FA investigation's facts, team, methodologies, exhibitions, events, publications, image credits and outside sources.
- **Link to a record.** Every record has its own address, for example `#record-25` for the Ground Truth forum on 1 January 2016.

### Keyboard shortcuts

| Key | Action |
|---|---|
| `←` / `→` | Previous / next record |
| `1` `2` `3` `4` | Read every record through one question |
| `0` or `Esc` | Clear the question |
| `Home` / `End` (on the time axis) | First / last record |
| `Esc` | Close the intro, the answer list or the archive |

## The 44 records

Records are coloured by who made them:

| Kind | Records | Examples |
|---|---|---|
| State | 11 | Ottoman Land Code (1858), RAF aerial survey (1945), Israel Land Administration photo for court (2007) |
| Community | 11 | First burials in the al-Tūri cemetery (1914), return and rebuilding (1998–2000), a resident photographs the village (2014) |
| Research and art | 7 | FA starts working with the families (2015), kite camera over the al-Uqbi cistern (2016), FA publishes the investigation (2017) |
| Court | 4 | District Court rules the land is state land (2012), court upholds the 1954 confiscation (2023) |
| Press and public | 11 | Protest in Tel Aviv (2010), Turner Prize shortlist (2018), demolished for the 244th time (2025) |

The timeline is divided into six eras: *Before the state*, *Expulsion and confiscation* (from 1948), *Return* (from 1990), *Demolitions* (from July 2010), *Counter-forensics* (from 2015) and *Now* (from 2022). Records that come from FA's own investigation are marked, and three background records are shown with a dashed label.

### A note on the numbers

FA's own pages give different totals: "over 120 times since 1954" in the abstract and "over 170 times over the past sixty years" in the main text. News reports count from the first demolition on 27 July 2010 and reach 244 by 24 December 2025. The chart uses the dated news counts.

---

## Project structure

```
.
├── public/
│   ├── index.html        # the whole site: markup, styles, data and script in one file
│   └── media/            # 10 open-licence photographs (see Image credits)
├── wrangler.jsonc        # Cloudflare Workers config (static assets, custom domain)
├── .gitignore
└── README.md
```

The site has no build step and no dependencies. The only outside requests are the Geist fonts from Google Fonts, plus images and links that point to Forensic Architecture, Wikimedia Commons and other sources.

### How a record is stored

All records live in the `E` array inside `public/index.html`. One record looks like this:

```js
{ t: 2016.85, date: "Nov 2016", sub: "Community satellite", kind: "research", fa: 1,
  title: "A kite camera over the al-Uqbi cistern",
  text: "FA's kite camera photographs the Cistern of Muhammad Ibn Salame al-Uqbi. …",
  glyph: "cistern", n: "Nov 2016", u: "cistern survey",
  who: "Forensic Architecture with the al-Uqbi family.",
  where: ["KITE"], whereText: "Directly above the cistern.",
  tools: ["Kite camera", "Plastic-bottle rig"],
  cant: "Underground water works: invisible from a satellite, visible only from close above or on foot.",
  off: "State land.", mem: "A family cistern, still there.",
  media: [FAIMG.cistern],
  src: [["FA, media", FA]] }
```

| Field | Meaning |
|---|---|
| `t` | Position on the time axis as a decimal year (used for sorting and the map layers) |
| `date`, `sub` | The date as shown, and a short label under it |
| `kind` | `state`, `community`, `research`, `legal` or `public` (sets the colour) |
| `fa` | `1` if the record is part of FA's investigation |
| `ctx` | `1` for a background record (dashed label) |
| `title`, `text` | Headline and short explanation |
| `glyph`, `n`, `u` | The small drawing on the card, and the key number with its unit |
| `who` | Answer to 01, *Who documents?* |
| `where`, `whereText` | Answer to 02: vantage codes (`ORBIT`, `AIR`, `KITE`, `GROUND`, `BELOW`, `PAPER`) and a sentence |
| `tools` | Answer to 03, *With what tools?* |
| `cant` | Answer to 04, *Who can't?* |
| `off`, `mem` | What the official record says, and what memory and the counter-record say |
| `img`, `cap`, `capu` | Optional local photo, its caption and credit, and the link to its source |
| `media` | Films, images and documents to *watch, look, read* |
| `src` | Sources for the facts in this record, as `[label, url]` pairs |

To add a record, copy an existing one, give it a new `t` value, and place it in date order. The record count, the axis and the lens lists update by themselves.

## Run it locally

Any static file server works:

```bash
python3 -m http.server 8000 --directory public
```

Then open http://localhost:8000. To run it through Cloudflare's local runtime instead:

```bash
npx wrangler dev
```

## Deploy

The site is served as static assets by a Cloudflare Worker named `ground-truth` on the custom domain `ground-truth.oli.zone` (see `wrangler.jsonc`). From this folder:

```bash
npx wrangler deploy
```

Wrangler asks you to sign in to Cloudflare the first time. No secrets or environment variables are needed, and none are stored in this repository.

---

## Image credits

Only open-licence or public-domain images are stored in `public/media/`:

| Record | File | Credit and licence |
|---|---|---|
| 1940s | `survey-1940s.jpg` | Survey of Palestine, Beersheba region. Public domain |
| 2007 | `ila-aerial-2007.jpg` | Aerial photo of al-Araqeeb. Israel Land Administration, public domain |
| 17 Apr 2010 | `village-apr-2010.jpg` | Emanuel Yellin, public domain |
| 12 May 2010 | `protest-may-2010.jpg` | Protest in Tel Aviv. Shy Halatzi, CC BY-SA 3.0 |
| 27 Jul 2010 | `demolished-jul-2010.jpg` | A demolished house, 31 July 2010. Emanuel Yellin, public domain |
| 31 Jul 2010 | `yiftachel-jul-2010.jpg` | Oren Yiftachel in al-Araqeeb. Emanuel Yellin, public domain |
| 21 Apr 2014 | `abu-madegam-2014.jpg` | Aiob Abu Madegam, CC BY-SA 3.0 |
| Late 2014 | `truth-commission-2014.jpg` | Still from *First Truth Commission in Israel*. Israel Social TV, CC BY 3.0 |
| Feb 2025 | `shelter-2025.jpg` | Improvised shelter. Shlomo Rodded / PikiWiki Israel, CC BY 2.5 |
| Jul 2026 | `cemetery-2026.jpg` | The cemetery, 25 July 2026. Shai Kendler, CC BY 4.0 |

Images from Forensic Architecture, films and press articles are **not** copied into this repository. The site only links to them on their original pages, and they remain the property of their authors.

## Main sources

- Forensic Architecture, [*Destruction and Return in al-Araqib*](https://forensic-architecture.org/investigation/destruction-and-return-in-al-araqib) (2017, updated 2018 and 2021), and the [Ground Truth platform](http://www.naqab.org/).
- Eyal Weizman, *Forensic Architecture: Violence at the Threshold of Detectability* (Zone Books, 2017).
- Eyal Weizman and Fazal Sheikh, *The Conflict Shoreline* (Steidl, 2015).
- Alexandre Kedar, Ahmad Amara and Oren Yiftachel, *Emptied Lands: A Legal Geography of Bedouin Rights in the Negev* (Stanford University Press, 2018).
- Hagit Keysar and Debby Farber (2020), on community kite and balloon mapping with Public Lab.
- Zochrot, [al-Araqib village page](https://www.zochrot.org/villages/village_details/52884/en).

The full list of sources, record by record, is on the site under *About & all sources*.

## Credits

Forensic Architecture's investigation was commissioned by the village of al-Araqib and made with Zochrot, Public Lab and the families of the village. This timeline is a student reading of that work, not part of it. Where an answer to the four questions is our own interpretation rather than a documented fact, it is written as such.

Made by Group 02, "The documenters": **Lídia Puig Ruiz**, **Riccardo Pantanali** and **Oli Kantar**. Practice Atlas, Elisava MAIAD, December 2026.

## Licence

No licence has been chosen for the code and text yet, so all rights are reserved by the authors. The photographs keep their own licences, listed above.
