# Schema: the files and their fields

The field dictionary for [WWII unit records](README.md). Each section is one kind of file. The folder READMEs cover
what is particular to a folder: [`army/`](army/README.md), [`seabees/`](seabees/README.md),
[`fronts/`](fronts/README.md), [`film/`](film/README.md), [`roads/`](roads/README.md),
[`operations/`](operations/README.md), [`commands/comsubpac/`](commands/comsubpac/README.md), and each vessel's own.

Conventions that hold everywhere:

- **Tables are CSV** (RFC 4180, UTF-8, a header row). A cell of words (a `note`, a `quote`, a `station`) is quoted
  where it holds a comma or a quotation mark. **Records' words, lists and nested fields are YAML**, or Markdown with
  YAML front matter. **JSON and GeoJSON are generated**, never edited.
- **As typed.** A value transcribed from a record is exactly as the record has it; `?` stands for an illegible
  character. A correction goes in a `*_fix` field beside it, with its reason.
- **Citations** (`page`, `ref`, `source` or `map`) are in the forms listed in [`SOURCES.yml`](SOURCES.yml).
- **`basis`** says how a value is known; the README's table gives the common values, and each file below lists the
  ones it uses.
- Paths that begin `tools/`, `site/`, `guides/` or `reference/` are in the
  [kit](https://github.com/erichutchins/wwii-research-kit), not in this repository.

## ship.yml

One per vessel, in `boats/<hull>-<name>/` (submarines) or `ships/<hull>-<name>/` (surface ships).

| Field | Meaning |
|---|---|
| `name`, `hull`, `class` | As the Navy's lists give them |
| `kind` | `submarine`, `destroyer`, `destroyer escort`, `battleship`, `carrier`, `cruiser` |
| `plain` | What she was, in a line, in our words, for a reader who doesn't know the designation |
| `max_kts` | The speed check's limit (the kit's `tools/check_track.py`) |
| `dives` | Whether she has a depth log (`depths.csv`) |
| `silhouette` | The class profile in `silhouettes/silhouettes.yml` that draws her. One silhouette serves every ship of a class, so the link runs from the ship to the silhouette, never back; left out until her class has one |
| `map` | A block of wording and framing for the kit's map pages, all optional (anything left out takes the page's default for that kind of vessel). Inside it: `periods`, each patrol or month (`n`, `name`, `dates`, `area`, `co` as the report gives the commanding officer); `ports` and `places`, labels; `home`, the opening view; and the page's own words (`title`, `intro`, `listTitle`, `legend`, `labels`, and so on) |

A ship with no record transcribed yet has only a `ship.yml` (no `positions.csv`); the tools skip her.

**A ship of the other side** (`ships/jp-<name>/`, e.g. `ships/jp-w-15`) is a subject on the same terms: when the
kit holds a record she kept herself (a war diary, a battle report, a movement sheet). A ship only named in another's
record (a loss list, JANAC, a convoy's roster) stays a name in that record: a convoy's `ships:`, a patrol's
`japanese.yml`. Her `ship.yml` adds:

| Field | Meaning |
|---|---|
| `of` | Her nationality as the records give it (`jp`); left out, `us` |
| `name`, `short`, `name_ja` | Her name in English as the kit writes it (Minesweeper No. 15), the short form the pages and a convoy's `ships:` use (W-15), and her name as her own record writes it (第十五號掃海艇) |
| `alias` | The short key an address takes (`subject.html?s=w-15`); it must match the slug of her name in a convoy's `ships:`, so the convoy's row and her page link both ways |
| `hull` | No hull number: the designation the kit writes her by, her key in `inventory.yml` |

Her `positions.csv` keeps the record's zone (I for the Imperial Japanese Navy). A position written for an event (a
ship torpedoed, a ship sunk) is the event's, `on_track=no`. On an engagement page she is a participant with a
`track`, drawn in her side's ink, never a categorical colour; the engagement then says `against:` so that who is
ours isn't worked out from who has a track.

### A ship's log (log.yml) and her speeds

Where her record logs the action line by line (a Japanese battle report's 戦闘経過: helm, course, speed by name, each
depth-charge attack), `log.yml` holds those lines as written, one entry each, in the record's order:

| Field | Meaning |
|---|---|
| `date`, `time`, `zone` | As written; `time` empty for a line the record leaves untimed |
| `time_fix`, `fix_note` | A correction to a time read with doubt (`0?05`), with the reason; the reading stays |
| `course` | As written, converted from 北六五度東 to `N 65° E` (or `N`, `S`, `E`, `W`) |
| `speed` | The record's word (原速, 第一戦速, 停止); its knots are in ship.yml `speeds` |
| `helm` | As written (取舵 port, 面舵 starboard, 一杯 hard over) |
| `event` | `contact_report`, `charges_heard`, `action_stations`, `stand_down`, `ship_torpedoed`, `depth_charge`, `sonar_contact`, `search`, `survivors`, `rescue`, `rejoin`, `torpedo_wake`, `torpedoed`, `fire`, `beached` |
| `depth_m`, `charges` | A depth-charge attack's setting and number, as written |
| `original`, `translation`, `source`, `page`, `note` | As in japanese.yml |

ship.yml `speeds` maps each speed word to `{kts, basis, note}`: `reported` where a record gives her figure, else
`assumed` with its reason; `kts: null` for a word with no figure (曳航, under tow), from which she has no place until her next fix. From the log, the speeds and her fixes, `build_engagement.py` reckons her path inside an
engagement's window: from each fix she runs on the last course and speed logged; at the next fix it starts again, and
the route's note says how far off it was. It is a route of basis `reckoned`, computed, never entered by hand; helm
orders between courses are not modelled, and a line whose time is doubtful and uncorrected takes no part. She has no
place after a fix until a course and a speed are logged (she was under way, and where she went isn't written), nor after a
silence of more than 12 hours, until her next fix.

## An engagement (engagements/<id>/)

The model, the reasons for it, and how the pages draw it are in the kit's `guides/ENGAGEMENTS.md`; `tools/build_engagement.py` checks every field below.

**`engagement.md`**: YAML front matter, then the story in Markdown (a paragraph per statement, `##` headings; links
written `[[kind:id|words]]`: `cite`, `op`, `ship`, `unit`, `page`, `convoy`, `engagement`). The first paragraph is the
page's lede.

| Field | Meaning |
|---|---|
| `title`, `short`, `eyebrow` | The title, a short name, and a line of context above the title |
| `theater` | `pacific`, `mediterranean`, `europe` |
| `clock` | The zone letter the entries' times are in when an entry gives none (Haynsworth's `I`; Neuburg's `B`). Left out when the records don't say: the page then shows their times as local, unconverted |
| `window` | `{from: YYYY-MM-DDTHH:MMZ, to: ...}` in UTC: the span the engagement covers. Left out, it's the span of the timed entries. Entries outside it stay in the log, off the clock |
| `against` | Whom the subjects faced, as the records name them (`[de, it]`): a list of nationalities, written only when more than two meet in one frame (Algiers, where the RAF's record book and the city's paper stand beside Battery C). Left out, it is every nationality that isn't the followed subjects' own |
| `participants` | Who took part, each with an `id` (used by events and pages), `name`, `of` (its nationality as the record gives it: `us`, `jp`, `de`, `it`, `uk`, `fr`, ...; never a bloc), `kind` (`submarine`, `destroyer`, `convoy`, `air group`, `aircraft`, `tanker`, ...), and as it applies: `track` (a boat's patrol, `ss-385-bang/1`, or a ship, `dd-700-haynsworth`: its own record, read where it is, never copied), `convoy` (a `convoys/<id>`), `hull`, `co`, `sil` (a silhouette id; a tracked ship's comes from her `ship.yml`), `unit` (an Army unit in `army/units.csv`, `kind: army`: the pages follow it from one engagement to the next), `context: true` (on a participant with a `track`: a ship followed for context, the rest of a task group around the subjects, drawn in her side's ink and given no colour or lane of her own), `basis` (`reported` if not given; `inferred` when no entry names the unit itself, with the reason in `note`), `note` |
| `places` | Map labels: `name`, `lon`, `lat`, `small` |
| `steps`, `views` | The story's steps, framed (below, "Steps") |
| `relief`, `roads` | The map's base where the records' places sit closer than a world coastline tells: a `relief/<name>/` (or a list of them, coarse first; today's elevation, made by the kit's `build_relief.py`) and a traced road map, `roads/<name>-primary.geojson` (`relief: [algiers, algiers-town]`, `roads: oss967`) |
| `fronts` | The traced situation maps, `fronts/<name>.geojson`, in date order (`fronts: [12ag-1945-03-07, 12ag-1945-03-09, ...]`): the army group's picture of each day, context under the records. A participant with a `unit` also brings its own placed stations from a week before the window to its end |

At most three participants may have a US track in colour (the build's `MAX_BOATS`); any number more may have one marked `context: true`. The boats' attacks, ship contacts and
depth charges come from their own patrol folders, the Japanese records from each boat's `japanese.yml` inside the
window, and US radio intelligence from each boat's `frupac.yml` inside the window (below: each note becomes an entry
with `actor: FRUPAC`, `of: us`, `about` the ship it names, its `text` as `words`, the map as its source, zone I assumed
for its time and its position read off the map, both said to be ours; a note tied to an attack also joins that attack's
pairing as `intelligence`); `events.yml` holds only what belongs to this engagement.

**`events.yml`**: a list of entries, in the order of the account.

| Field | Meaning |
|---|---|
| `at` | `YYYY-MM-DD HHMM Z` as recorded, with its zone letter (or the engagement's `clock`); a date alone, or a month, when no time is recorded |
| `placed` | Why the time isn't the record's: `seq` (placed by the order of the account) or words ("Between 1245 and 1250; no time recorded") |
| `actor`, `of` | Who (a participant id, or a name as the record gives it); the actor's nationality (`us`, `jp`, `de`, `it`, `uk`, `fr`, ...), which may be left out when the actor is a participant id, whose `of` it takes. The press is told apart by its source's `kind` in `SOURCES.yml`, not by a side |
| `kind` | From the vocabulary in `tools/build_engagement.py` (`KINDS`): `contact_report`, `received`, `attack`, `hit`, `sank`, `rescue`, `log`, `station`, `report`, ... Add a word there rather than inventing one in a file |
| `to`, `from` | A message's recipients, or its sender (participant ids) |
| `title`, `words` | A heading; the record's words as typed (or ours, quoting it), when the record is in English |
| `original`, `lang`, `translation` | A record that isn't in English, instead of `words`: its words exactly as quoted, its language as a two-letter code (`de`, `it`, `fr`, `ja`), and our translation. Editorial notes go in square brackets in the translation, or in `note` |
| `source`, `ref` | The source in words; the citation (a `SOURCES.yml` form or a URL) |
| `pos`, `step` | A `positions.csv` id; the step of the story this entry belongs to (below, "Steps") |
| `basis`, `note` | `reported`, `derived`, `inferred`, `assumed`, `secondary`; what's assumed and why |

**Steps**: the story told in steps, each with a time and a frame. An entry's `step` names the step it belongs to (`s7`); the story's prose links to a step as `[[step:s7|at 1250
she was hit]]`, and the build fails on a link to a step no entry carries. A step's time is its earliest clocked
entry's; its framing comes from the front matter: `steps: {s7: {view: close, when: "6 April, 1245-1250"}}`, where
`view` names one of `views: {close: {name: Haynsworth's station, box: [[129.36, 26.62], [129.86, 27.04]]}}` (`box` is
`[[west, south], [east, north]]`) or is a box written inline, and `when` is the step's span in words. A step with no
`view` is framed on its own entries' positions. The build writes `steps` into `engagement.json` in time order.

**`claims.yml`**: the questions the records leave open. `question`, `answer`, `weight` (`record`, `photo`,
`recollection`, `inference`, `secondary`), `source` (words), `ref` (citation), `note`. Questions with competing
hypotheses go further in an evidence case.

**`positions.csv`**: `id,label,of,kind,date,time,lat,lon,from,brg,nm,lat2,lon2,basis,source,ref,note`. `of` is whose
position it is, as the record gives it (`us`, `jp`, `de`, ...), empty for a place (a town, a harbour, a landmark). A
position given as bearing and distance from another (`from`, `brg`, `nm`) is resolved by the build. `basis`: `fix`,
`reported`, `derived` (worked out from a grid reference or a reference point; the `source` says how), `decoded` (a
Japanese kana grid square whose key is established), `probable` (one whose key rests on an assumption, said in `note`),
`assumed`, `approx`. `hand-placed` (a reference point placed on a modern map) is defined and not yet used.

**Read from the participants' records** into `engagement.json` (never copied into the engagement's folder): each
boat's `tracks` (its fixes inside the window, one either side), `dives` (its `depths.csv` as states, `surfaced` or
`submerged` with the depth where logged and, where the row counts them, the `charges` and their `proximity`, from the
last state before the window) and `water` (the seafloor under its track from `seafloor.csv`, and its `layers.csv`
readings of the window's days and the day either side), its attack `sheets`, its depth charges as entries (a depth
order's row that counts charges is an entry too).

**Derived, never stored** (`tools/build_engagement.py` writes them into `engagement.json`; its docstring has the
reasons): on each participant `followed` (it has a track or a unit: a subject that is followed; a convoy is
the other side's record, read against the followed boats' sightings of it, and isn't) and `opposed`; on the engagement
`own` (the followed subjects' nationalities); on each entry and position `opposed` (its `of`, or its actor's, is among
`against`, or, when `against` isn't written, isn't among `own`); on each entry, claim and position `source_kind` and
`source_of`, its citation's `kind` and `of` in `SOURCES.yml` (a record, the press, a later account; whose).

## An engagement's routes (routes.yml)

Paths, mostly through the air: a bomber's course, a formation's line on a squadron's sketch, a sortie from its airfield.
A list; each entry is one path. Hand-edited; the build resolves the
points into `engagement.json` (`routes`).

| Field | Meaning |
|---|---|
| `id`, `label` | A short key; a label |
| `of` | Whose path (us, de, ...); required |
| `by` | What moved: `air`, `ground` or `sea`; required |
| `actor` | A participant id, optional: whose path it is (the bombers' group) |
| `basis` | `reported` (a course or track the record types), `sketched` (a sketch map's line, traced on its grid), `inferred` (a straight line between two places where no record gives the path) |
| `points` | A run of points, each `{lat, lon}` or a `positions.csv` id |
| `from`, `to` | Two `positions.csv` ids: a straight line between them (`inferred`) |
| `to`, `course`, `drawn_km` | A course as typed (degrees), drawn back from position `to` for `drawn_km`; the length is ours, not the record's |
| `arrow` | `false` where the direction isn't sure (a sketch whose arrowheads disagree) |
| `time`, `source`, `ref`, `note` | When, as typed; the source and its citation, as in `events.yml`; what's assumed and how it was drawn |

## An engagement's reach (reach.yml)

A weapon's range, drawn as a ring round where the battery was: what it could reach, not what it hit. A list; each entry is
one ring. Hand-edited; the build writes
`rings` into `engagement.json`.

| Field | Meaning |
|---|---|
| `id`, `label` | A short key; a label |
| `of` | Whose weapon (us, de, ...); required |
| `actor` | A participant id, optional: whose weapon |
| `at` | A `positions.csv` id, placed: the ring's centre |
| `weapon`, `range_yd` | The weapon as the record or the manual names it, and its range in yards as the manual prints it (horizontal, to the tracer's burn-out or the fuze), never a range worked out by us |
| `basis` | `reported` (the battery's place and weapon both in its own records), `inferred` (the weapon from another record, a sister battery's or the battalion's), `assumed` (the place assumed, near the unit it defended) |
| `source`, `ref`, `note` | The manual and its page, cited as in `events.yml`; what's assumed |

## An engagement's decisions (decisions.yml)

The choices the records show a ship or a command making, each set beside what the fleet's own bulletins said to do:
one published while the war was on, one with hindsight. A list, in time order; the build writes `decisions` into
`engagement.json`, and the engagement page draws each as a card.

| Field | Meaning |
|---|---|
| `id` | A short key (a page's sketch for the decision is keyed by it) |
| `at` | `YYYY-MM-DD HHMM`, on the engagement's clock: when the record shows the choice made |
| `actor`, `title` | Who chose, in words; the choice, in a line |
| `did` | `{words, source, ref}`: what the record says was done, in its words, cited as in `events.yml` |
| `advice` | A list of `{as, words, ref}`: what a bulletin said, in its words; `as` is `then` (published before or during the engagement) or `later` (afterwards, with hindsight), `ref` a page of it (`cominch-p009:3-5`) |
| `verdict`, `verdict_words` | `matched`, `differed` or `unclear`: the record beside the advice, in a line. Ours, and the page says so |

## An engagement's attack (attack.yml)

One air attack on a ship, reconstructed second by second from the ship's own antiaircraft action form. A mapping;
the build checks it and writes `attack` into `engagement.json`, and `Engage.attackFit` (the kit's `site/engage.js`)
fits a path to it on the page.

| Field | Meaning |
|---|---|
| `ship`, `plane`, `escort` | The ship (a participant id); the plane's and its pursuers' silhouettes (`silhouettes.yml` aircraft ids) |
| `first_shot`, `hit` | `YYYY-MM-DD HHMM`: the clock time of the first shot (placed, when the form gives none) and of the hit |
| `recorded` | name -> `{value, source, ref}`, each from the record: `course` and `speed_kn` (the ship's), `first_shot_rel`, `first_shot_yd`, `first_shot_ft`, `last_shot_rel` (degrees relative to the bow, yards, feet), `firing_s`, `tracking_s`, `first_hits_s` (seconds), `approach_kn`, `approach_ft`, `turn` (`right` or `left`: the plane's), `swing` (`port` or `starboard`: the ship's first turn), `bomb_yd`, `cloud_ft` |
| `assumed` | name -> `{value, basis}`: what the record doesn't give and the fit needs: `swing_rate_dps` (the ship's rate of turn), `bomb_at` (`farthest-aft`: where on the run the bomb fell), `reverse_at` (`plane-turn`: when the ship's swing reversed), `path` (`straight-turn-straight`) |
| `note` | What the fit does and doesn't claim |

## positions.csv columns (boats/*/patrol-N/, ships/*/)

One file per war patrol, or per ship: the same columns for both.

| Column | Meaning |
|---|---|
| `source` | Which part of the record the row is from (the values are below) |
| `ref` | Contact or attack number as the report numbers it |
| `date`, `time`, `zone` | Exactly as typed. `zone` is the Navy's zone letter (below) |
| `lat_raw`, `lon_raw` | Exactly as typed, in degrees and minutes (`19-26N`; a ship's diary may type tenths or seconds). `?` marks a digit that is illegible in the scan. Blank for a logged event with a time and no position |
| `page` | The cited page, e.g. `rg38-74802746/p16`: National Archives catalog item 74802746, object page 16 (`nara/rg38-74802746/p16.jpg` in the kit's cache after `tools/nara.py fetch`) |
| `note` | What the row is, in a few words: the contact, the port, what is assumed (a standard harbour position, "noon assumed") |
| `on_track` | `yes` = used for the track line. `no` = ship contacts, pre-departure readings, and fixes that contradict their neighbours |
| `lat_fix`, `lon_fix`, `date_fix`, `time_fix` | Corrections of evident typing errors in the originals. Raw values are never overwritten |
| `fix_note` | Why a correction was made, or why a fix is off the track |

`source`, in a submarine's war patrol report: `bt` (the bathythermograph, or density-layer, table, in GCT), `air`
(aircraft contacts: the boat's own position), `ship` (ship contacts: the **target's** position, never on the track),
`attack` (the torpedo attack data sheet), `gun` (a gun attack), `radar` (the radar countermeasures log), `noon` (the
daily noon position in the narrative), `narrative` (ports, arrivals, departures).

`source`, in a surface ship's war diary: `diary` (an 0800, 1200 or 2000 position from the diary's daily table),
`narrative` (ports, berths, departures and arrivals, with the diary's times), `event` (a logged event with a time,
usually no position), `air` and `attack` (an air contact or an attack logged the same way), `ship` (a ship contact),
`action` (a position typed on an Aircraft Action Report). Each ship's README says which she uses.

**Zone letters.** The letter is as typed; the hours are the Navy's *zone description*, the number added to local time
to give Greenwich Civil Time, so zone K is "−10" and local time is GCT + 10. In use in these files: Z (0, GCT); east
of Greenwich A (−1), G (−7), GH (−7½), H (−8), I (−9, Tokyo time), K (−10), L (−11), M (−12); west of it N (+1), O (+2), P (+3),
Q (+4), R (+5), S (+6), T (+7), U (+8), V (+9), W (+10), X (+11), Y (+12); and the half-hour zones written with two
letters: IK (−9½), KL (−10½), LM (−11½), TU (+7½), UV (+8½), VW (+9½, Hawaii war time), WX (+10½), XY (+11½). Where a
record types a number and no letter, the letter is written from the number and the ship's README says so.

**GCT, GMT, UTC.** A record's own time standard is kept as typed (GCT in the Navy's tables). Times this dataset
computes (the `utc` in generated files, an engagement's `window`) are labelled UTC; at these records' precision of a
minute the three are the same clock.

Port positions (Pearl Harbor, Midway, Saipan, Guam, Ulithi) aren't in the reports; they are standard harbour
coordinates and say so in `note`. Arrival times not given in the report are set to noon and marked "noon assumed".

## decklog.csv columns (boats/<boat>/)

A boat's positions from her deck logs (NAVPERS-134, the "Deck Log—Columnar Sheet"), one row per position: the
0800, 1200 and 2000 positions the columnar sheet gives each day, with the day's fuel, hours submerged and, where
given, water temperature and mileage. One file a boat, across her patrols, refits and passages. No remark text: the
remarks sheets name the crew, and the file holds positions and the day's figures only. BANG's
([`boats/ss-385-bang/`](boats/ss-385-bang/README.md)) is the only one so far.

| Column | Meaning |
|---|---|
| `date`, `date_fix` | The day as transcribed; a date that repeats is a date-line crossing (eastbound) or the day a patrol ended and a refit began |
| `zone`, `zone_fix` | The log's zone description as a number, not a letter (`-10`: local time is GCT + 10, zone K; `9.5`, Hawaii's +9½). `zone_fix` where the typed zone contradicts the position or the day's clock change |
| `hour` | `0800`, `1200`, `2000`, as the transcription labels its columns; `unlabelled` where it gives one position a day without its hour |
| `lat_raw`, `lon_raw` | As transcribed: degrees, minutes and sometimes seconds separated by spaces (`41 12.5N`, `21 21 14.00N`), sometimes without the hemisphere |
| `lat_fix`, `lon_fix`, `fix_note` | Corrections, as in positions.csv (a hemisphere not typed, a hemisphere typed wrong), and why a position is off the track |
| `basis` | `transcribed` (copied by hand at the archive, never read again against the page: a secondary source for the logs' values, `nara-deck-logs` in SOURCES.yml), or `assumed` for a port's position filled in to the second by the transcriber rather than copied from the log (Pearl Harbor, Midway, San Francisco, Portsmouth); blank on a row with figures and no position |
| `on_track` | `yes`, or `no` for a position that contradicts its neighbours (`fix_note` says how); blank with no position |
| `fuel_expended`, `fuel_on_hand` | The day's fuel in gallons, as transcribed; on the day's first row only |
| `hours_submerged` | Hours submerged that day; on the day's first row |
| `temperature` | Sea water temperature (°F), where transcribed (to May 1944) |
| `mileage_begin`, `mileage_end` | The day's opening and closing mileage (nautical miles), where transcribed |
| `ref` | The citation: the deck logs' series and box, `rg24-594258/box713` (SOURCES.yml `nara-deck-logs`); the logs aren't digitized, so there is no page |
| `sheet`, `row` | The transcription's tab and row, so every value can be found in it |
| `note` | The transcriber's own comment on the cell, word for word ("Had said: ...", "seems like bad data", a port's name), and what the file computed (a sum the transcription leaves as a formula) |

`basis: transcribed` means the value was copied from the log by hand at the archive, into a spreadsheet, and not read
again from an image here: it stands on that transcription, not on a scan anyone can open. A photograph of one
columnar sheet (4 July 1944: 0800 19-25 116-24, fuel expended 1140, on hand 55870) agrees with it.

`tools/check_track.py` speed-checks the deck log end to end, on its own (`<boat> deck log: N too-fast legs`). An
`unlabelled` position is placed at noon, assumed, for the check. The deck log isn't drawn on the patrols' tracks: set
beside the war patrol reports' fixes, BANG's positions disagree with them by up to about 100 nautical miles within
hours on station, and Patrol 1's unlabelled positions sit about a day west of the bathythermograph fixes of the same
date, so neither its hour nor its date is settled. Drawing one line from both needs those disagreements resolved fix by
fix first.

## depths.csv columns

| Column | Meaning |
|---|---|
| `date`, `time`, `zone` | As typed in the narrative (zone letters as in positions.csv). Where the report gives no time, the `quote` says how it was estimated |
| `event` | `dive` (submerged; depth not given), `surface`, `periscope` (back to periscope depth), `radar_depth`, `depth` (a depth ordered or reached), `passing` (a depth noted on the way down, not an order), `bottom` (sat on the seabed), `charges` (depth charges heard with no depth change), `bombs` (bombs or depth bombs dropped by aircraft), `quake`, `routine` (a summary like "submerged during daylight" covering several days without itemized times; the span ends at the date in the quote) |
| `depth_ft` | Depth in feet as logged |
| `charges` | Depth charges (or bombs: BANG's Patrol 6 counts them on `charges` rows, other patrols on `bombs` rows) counted in that entry, as the captain tallied them; blank where he gives no number |
| `proximity` | How close the captain judged them ("very close", "distant", ...) |
| `quote` | The captain's words, abridged with `...`; editorial notes in parentheses |
| `page` | Scan file, as in positions.csv |

A full depth log (BANG's) holds every dive, depth order and attack in the narrative. Other patrols may have only the
counter-attacks: a depths.csv of `charges` and `bombs` rows alone, read from the whole narrative and checked against the
report's anti-submarine section, with no dives (so no dive profile is drawn from it). The inventory's `antisub` says
which pages were read; a patrol with `antisub` and no depths.csv logged none. Charges heard at a distance are entered with their
`proximity` as written; bombs or charges the record says were not aimed at the boat (a friendly plane bombing another
boat, a load jettisoned in a raid) are entered too, their quote opening "(Not at this boat: ...)".

Where a dive gives no depth, none is written. The kit's dive profile fills those gaps with labelled assumptions
(periscope depth, about 60 ft; each logged depth held until the next entry).

## layers.csv columns

One row per reading in the report's density-layer table (taken with the
bathythermograph on a dive, usually once a day around 2000-2100 GCT).

| Column | Meaning |
|---|---|
| `date`, `time_gct` | As typed (GCT). Summary notes with no time have `time_gct` blank |
| `iso_ft`, `iso_deg` | "Isothermal to feet / degrees": the warm surface layer is `iso_deg` °F down to `iso_ft` feet |
| `grad_ft`, `grad_deg` | "Negative gradient to feet / degrees": below that, temperature falls to `grad_deg` °F at `grad_ft` feet. |
| `page` | The table's page, as in positions.csv |
| `date_fix` | Same corrections as positions.csv where the date was mistyped |
| `note` | Pencilled circles on the scans (someone at headquarters marking strong layers), second isothermal lines, faded values |

## attacks.csv columns and attack_sheets.yml

The torpedo attack data sheets (the report's "Torpedo Attack Report Form", usually two pages an attack): the numbers
in `attacks.csv`, one row per torpedo fired, and the sheet's words in `attack_sheets.yml`, one entry per attack. A gun
attack has no rows.

| Column | Meaning |
|---|---|
| `attack` | The attack's `ref` in positions.csv (`Attack 3`) |
| `date`, `time`, `zone` | As typed on the sheet; repeated on each torpedo's row, like every per-attack value. A time typed with seconds stays so, `1616-32` (positions.csv has the minute, 1616); `zone` is blank where the sheet types none (positions.csv has it) |
| `tube` | The tube fired, as typed |
| `own_course`, `own_speed`, `own_depth` | The boat's, as typed (degrees true, knots, feet, or `Surface`). A course swinging while firing is the typed range, `050-069` |
| `target_course`, `target_speed`, `target_range`, `target_draft` | The target's, as typed (degrees true, knots, yards, feet). A range typed for two targets keeps the one aimed at; the words are in the YAML. A draft in feet and inches (`8'3"`) is blank here and typed in `target_line` |
| `track` | Track angle with its side joined, `62S` / `86P`; a track typed without a side (`0`) or as a mark (`*`) stays so |
| `gyro` | Gyro angle as typed: three figures (`162`), or right or left of the bow (`10R`); ½ is written `.5`. A footnote mark is dropped here and quoted in the YAML |
| `depth_set`, `power`, `torpedo` | As typed (`6'`; `High`, or `---` for "- - -"; the mark, `14-3A`, `18`) |
| `hit`, `erratic` | As typed in the table, even where the remarks disagree (the `note` says so). Blank where the sheet types the hits once for the salvo ("2 Hits"); that is the YAML's `hits` |
| `interval`, `since_first` | The sheet's "Firing Interval", seconds as typed, in the column that says what it means: `interval` where the sheet types the gap since the torpedo before (0, 8, 8, 8), `since_first` where it types the time since the salvo's first (0, 8, 16, 24). One or the other for a whole attack, never both. A `0` after the first row starts another salvo, whose own time the sheet doesn't give. A typed minute (`1-05`) is written in seconds; a dash stays as typed |
| `spread` | The sheet's "Type Spread" where it types the kind (`divergent`, `longitudinal`, `NONE`); the words are `spread` in the YAML |
| `offset` | Where the sheet types an aim for each torpedo instead: its offset from the point of aim, as typed (`1.5R`, `0`, `1L` in degrees; `225'Aft`, `25'fwd`, `MOT` along the target) |
| `page` | The sheet's first page, the same as the attack's row in positions.csv |

`attack_sheets.yml` keys, each as typed and left out where the sheet has none:

- on nearly every sheet: `attack`, `type_attack`, `description`, `sunk`, `damaged`, `determined_by`, `target_line` and
  `own_ship` (the data lines), `spread`, `sea`, `overhaul`, `remarks`, `page`, `table_page` (the torpedo table's page),
  and `note` (what couldn't be read, and where the sheet disagrees with itself or the narrative);
- where the sheet has them: `hits` (typed once for the salvo), `torpedo_detail` (the table's rows of marks, serials and
  settings in words), `heading` and `sheet_heading` (the form's own heading where it differs), `time`, `date`,
  `position`, `draft`, `gyro`, `track`, `tubes`, `fire_control`, `sunk_or_damaged`, `probably_sunk`,
  `damaged_or_probably_sunk`, `actuation_actual`, `footnote` or `footnotes`, `sheet_note`;
- `sheet` (where one attack is typed on several sheets, `2(a)`, each citing its own first page) and `column` (where a
  summary table numbers its columns apart from the attacks, `(4)` over `3(b)`);
- for a patrol whose report has no data sheets, the attack is written from the narrative and says so: `torpedoes`,
  `type_of_target`, `shot`, `performance_satisfactory`, `location`, `narrative`, and `basis` (where each value came
  from).

The kit's `tools/check_attacks.py` recomputes every torpedo's track from own
course, gyro and target course and lists the ones that disagree; a typed value is never changed to agree.

## A patrol's Japanese record (japanese.yml) and claims (claims.yml)

The other side of a boat's attacks, from Japanese wartime records (JACAR,
`tools/jacar.py`) and, where no primary record has been found yet, from
combinedfleet.com. Transcribed the same way as the patrol reports: as
written, with the page, and with an English translation beside the original.

### japanese.yml fields (a list, one entry per record)

| Field | Meaning |
|---|---|
| `id` | `J01`, `J02`, … within the patrol |
| `source` | `jacar:<reference code>` (primary; the image is at `https://www.jacar.archives.go.jp/das/image/<code>`) or `combinedfleet:<page>` (secondary, e.g. `Daiyoku_t` = combinedfleet.com/Daiyoku_t.htm) |
| `page` | Page of the JACAR PDF (`jacar/<code>/pNN.jpg` in the kit's cache after `tools/jacar.py fetch`) |
| `ship`, `convoy` | Romanized as in English-language references (convoy TAMA-17 = タマ一七, Takao→Manila) |
| `event` | `departed`, `joined`, `torpedoed`, `sank`, `rescue`, `attacked_no_damage`, `sub_sighted`, `status`, `weather`, `air_cover` (an order for, or report of, a convoy's air escort), `loss_list` (a monthly loss table) |
| `date`, `time`, `zone` | As written. Zone `I` (−9, Tokyo time), which the Imperial Japanese Navy and its convoys kept |
| `lat_raw`, `lon_raw` | Converted from 北緯一九度〇六分 to `19-06N` (the original is in `original`) |
| `original` | The Japanese text, abridged with `…` |
| `translation` | English translation of `original` |
| `note` | Context, and agreement or disagreement with other sources |

A patrol's `claims.yml` pairs an attack with a Japanese record: `attack` (`ref` in positions.csv), `record` (a
`japanese.yml` id), `relation`, `note`. An attack can be another boat's, written `<boat>/<patrol>:<ref>` (e.g.
`ss-384-parche/1:Attack 2`). `relation` is `hit` (the attack caused that
record), `miss` (same moment, no damage), `probable` (time and place point to
this attack, but another boat is credited or was attacking too), `possible`
(times fit, but more than one attack could explain the record), or `no_loss`
(a claimed sinking with no matching entry in the Japanese loss list).

A pairing whose record is a loss carries, where JANAC lists it, `janac`: a list, one entry for each ship JANAC
lists for that loss, whoever it credits, as printed (`janac` in SOURCES.yml). Where the record has a ship damaged
that was lost later, the entry is JANAC's for that later loss, and its `note` says it was not this attack. Several
pairings with one record share their entries through a YAML anchor (`- &tosei {...}`, then `janac: [*tosei]`).

| Field | Meaning |
|---|---|
| `ship`, `date`, `type`, `tons` | As the list prints them (`type` as its "Type of Vessel"; `tons` gross for a merchant ship, standard for a warship) |
| `lat_raw`, `lon_raw` | The list's location, as printed (`19-26N`, `118-45E`) |
| `agent` | For a submarine's credit the boat the appendix names (`BANG`); otherwise the list's agent (`Army Mine`, `Navy Carrier-Based Aircraft`) |
| `probable` | `true` where the list prints the agent with an asterisk ("*Probable Agent"), else `false` |
| `ref` | The list's page: `janac:4/pN` (merchant losses) or `janac:3/pN` (naval losses) |
| `appendix` | The appendix's page for a submarine's credit: `janac:6/pN` |
| `note` | Ours, where needed |

`build_engagement.py` checks the fields and both pages; the engagement page shows the entry as a column of its own in
the Sources view, a postwar assessment beside the records. The pairing's `note` keeps the argument (where JANAC
disagrees with the records, and why); the credit itself is in `janac`, not repeated in the note.

## A patrol's awards (awards.yml)

The decorations a patrol earned, as their citations give them: the Navy's own assessment of the patrol when it was
awarded, beside the claims (`claims.yml`) and JANAC's postwar credit. A citation's tonnage is what was claimed then.
The file is about the patrol, not the people: the commanding officer is named as the citation names him, as the
records name captains elsewhere; every other award is kept by its kind and the holder's duty aboard, with no name,
and a name inside a quoted claim is replaced by `(the recipient)`. Read from the Hall of Valor's transcriptions
(`hov` in SOURCES.yml), every entry naming the boat's hull.

### awards.yml fields (a list, one entry per award)

| Field | Meaning |
|---|---|
| `award` | `Medal of Honor`, `Navy Cross`, `Distinguished Service Cross`, `Navy Distinguished Service Medal`, `Silver Star`, `Legion of Merit`, `Bronze Star Medal`, `Navy and Marine Corps Medal` |
| `award_no` | Which award of that decoration it was for its holder (`2` for "a Gold Star in lieu of a Second Award") |
| `role` | The holder's duty as the citation words it (`Commanding Officer`, `Diving Officer`, `Torpedo Data Computer Operator`); blank where it gives none |
| `name` | The commanding officer only, rank and name as the citation gives them |
| `patrol_by` | How the award was placed in this patrol: `number` (the citation names the patrol: "the FIRST War Patrol") or `dates` (its period falls on this patrol's) |
| `start`, `end` | The period the citation gives, as dates; blank where it gives none or one date |
| `claim` | The citation's words on what the patrol sank or damaged, abridged with `...` |
| `synopsis` | `true` where the source holds the site's summary, not the citation's words |
| `source` | `hov:<entry id>` |

A citation that names neither the patrol nor dates that fall on one is not placed. The dates can disagree with the
patrol report's by days (a citation counts from the patrol's start in another port) or name the wrong patrol; where
the number and the dates disagree, the dates place it.

## A convoy (convoys/<id>/convoy.md)

The convoy as a whole, in YAML front matter, and in the body which values are reported, secondary or inferred. An
empty value means not recorded; `(inferred)` or `(secondary)` after a value labels it.

| Field | Meaning |
|---|---|
| `convoy`, `name_ja` | Its name, romanized and as written (TE-04, テ04) |
| `plain` | What it was, in a line, in our words (a six-ship Yulin–Moji convoy carrying iron ore) |
| `from`, `to`, `via`, `sailed`, `arrived` | Ports and dates as the records give them |
| `size` | How many ships, as a record counts them |
| `cargo` | The convoy's, in a few words |
| `attacked_by` | Patrols, as `<boat>/<n>` |
| `sources` | Each `jacar:<code> pN` (or another citation) with a comment saying what it gives |
| `route` | Its way through the nodes of the kit's `reference/lanes/lanes.yml`, in order (the one file a convoy needs from outside this repository). No lane is traced from a chart yet, so every waypoint is assumed, and each says why |
| `voyage` | Stops and known points, Tokyo time: `at` (`YYYY-MM-DD HHMM I`, or the day), `place` (a lanes node), `event` (`sailed`, `joined`, `passed`, `arrived`), `words`, `source`, `basis`, `approx` |
| `ships` | Who was in it, below |

Each entry in `ships` is one ship, merchant or escort, from a record that names it in the convoy. Her own events
(torpedoed, sank, rescue) stay in the patrol's `japanese.yml`; this is who was in the convoy, what each carried and
where it was bound.

| Field | Meaning |
|---|---|
| `ship` | Romanized as in English-language references |
| `role` | `merchant`, `escort`; `designated rescue ship`, `oiler` or `transport` where the record says so |
| `number` | Its number in the convoy (第十番船 = 10), if a record gives it |
| `from`, `to` | Dates in the convoy (sailed or joined; arrived, left or sank); left out if not recorded |
| `cargo`, `cargo_t`, `cargo_for` | What it carried, metric tons as written, and where it was to be landed, as the record says. Left out means not recorded, not "empty" |
| `fate` | Lost or hit in the convoy, with the `japanese.yml` entry |
| `source`, `page` | The record (`jacar:<code>`) and page |
| `basis` | `reported` (the record says it), `secondary`, `inferred` |
| `note` | The words read, and anything assumed |
| `sil`, `sil_basis` | Her silhouette (an id in `silhouettes/silhouettes.yml`, or a kind: `cargo`, `tanker`, `escort`, `gunboat`, `destroyer`), and what the plate is to her: `own`, `class` (her class's plate lists her), `class, assumed: ...` (it doesn't name her), `representative` (a type standing for her) |

## The escort command's convoy tables (convoys/*.csv)

Every convoy the 1st Surface Escort Division (第一海上護衛隊, its diaries opening on 10 April 1942) ran on its trunk
routes, month by month from its war diaries (`jacar:C08030137700` to `C08030142200`, April 1942 to March 1945). Each month's diary carries a
statistics table (船団護衛状況統計表), route charts (each convoy a line from the day it left one port to the day it
reached the other, with its number, escort, commodore's team and ships written over its sailing day) and, in
1942, a 戦闘詳報 whose table (護衛実施経過概要) writes each convoy's dates. Four tables hold them, every value as
written (kanji or Arabic numerals as on the page, `?` for an illegible character, empty for a blank cell), each row
citing its pages in `source` (`jacar:<code> pNN`, several separated by `; `). These are the convoys as their own
command counted them; a convoy with a page of its own is in `convoys/<id>/convoy.md`.

`escort-routes.csv`: one row per route and direction per month, from the statistics table.

| Field | Meaning |
|---|---|
| `month` | `YYYY-MM` |
| `region`, `route`, `direction` | As written: 北区域, 西区域, 東区域; the route's header (馬公六連間); 南航 or 北航. The 其他 (other) column is route `其他` |
| `route_en` | The route in English, ports joined by an en dash (Mako–Mutsure), as the header orders them |
| `convoys`, `ships` | 回数 and 船舶数: convoys and ships sailing that month |
| `max_ships`, `min_ships`, `mean_ships` | 一個船団最大隻数, 最小隻数, 平均隻数 |
| `escorted_own`, `escorted_other`, `unescorted` | Convoys escorted by the command's own ships, by another command's, and sailed without escort (護衛兵力ヲ附セザルモノ) |

`escort-months.csv`: one row per month, the totals under the table: ships and convoys escorted, convoys that met a
submarine (and the per cent written), submarines claimed sunk, ships lost (and the per cent), the same since the
war (or the command's operations) began (`cum_`), and `notes_ja`, the 記事 cell as written.

`sailings.csv`: one row per convoy.

| Field | Meaning |
|---|---|
| `month`, `chart` | The month and the chart's or table's title as written |
| `route_en`, `from_port`, `to_port` | The route in English; the ports as written (六連, 馬公) |
| `convoy` | Its number or name as written (一〇一, 583, ヒ67); right-to-left writing put in reading order, and said so in `note` |
| `escort`, `command_team`, `ships` | As written, escorts in the order written; ナシ (none) as written |
| `sailed`, `arrived` | `YYYY-MM-DD`. `arrived` is empty when the record does not give it |
| `arrived_basis` | `written` (the table or chart writes the date) or `line` (read from where the convoy's line meets the port on the chart, to the day) |

`marks.csv`: every attack, loss or submarine sighting the charts and tables mark, and every row of a loss table:
`month`, `convoy`, `ship`, `event` (`torpedoed`, `sank`, `attacked`, `sub_sighted`, `mined`, `air_attack`, ...),
`date`, `time` (Tokyo time, zone I), `position_raw` (as written), `original` (the Japanese as written),
`translation`. A mark paired with a boat's attack is entered again in the patrol's `japanese.yml` with its
`claims.yml` pairing; this table keeps every mark, paired or not.

## The Navy's daily summary of ships attacked (convoys/attacked-ships.csv)

Every ship attack in the Imperial Navy General Staff's handwritten day-by-day summary, 大東亜戦争経過概要（護衛対潜関係）
(December 1941 – December 1943, `jacar:C16120656400` to `C16120658800`; January 1944 – February 1945,
`jacar:C16120659200` to `C16120660500`; one part a month), and the loss tables some months add. One row per ship per
entry, every value as written (`?` for an illegible character). The summary compiles the Combined Fleet's signals,
so it repeats a ship's own telegrams, can date a bare entry when the loss was reported, and leaves out what never
reached it (guides/JAPANESE-RECORDS.md, "The daily summary"): its silence is not evidence.

| Field | Meaning |
|---|---|
| `month`, `date`, `time` | The part's month (a line filed in the next month's part keeps that part's month); the day the line is under (`YYYY-MM-DD`, or the month where the day is not read); the time as written |
| `entry` | `daily` (a line of the day-by-day narrative) or `table` (a row of a month's table of ships sunk and damaged, or of a raid's losses). A ship can be in both: the table often completes the line's name |
| `ship_ja`, `ship` | As written; romanized as in English references |
| `class`, `kind`, `tons` | The requisition class (A Army, B Navy, C civil), the kind (貨 cargo, 油 tanker, 貨客, or a warship's type) and tons, as written |
| `cargo_ja`, `cargo`, `passengers` | The cargo as written and in English; passengers (便乗者) as written |
| `place_ja`, `place`, `lat_raw`, `lon_raw` | The place as written and in English; figures only where the page writes them |
| `attacker` | `submarine`, `aircraft`, `mine`, `surface`, `unknown`, from the page's sign or word |
| `result_ja`, `result` | As written; `sunk`, `heavily damaged`, `damaged`, `slightly damaged`, `beached`, `no damage`, `torpedoed`, `missing`; empty where the line gives none. Groundings, collisions and storm losses the page ticks are kept, `attacker` `unknown`, the cause in `note` |
| `convoy` | Only where written |
| `original`, `translation` | The line as written, abridged with `…`, and in English |

## US radio intelligence (frupac.yml)

The National Museum of the Pacific War's Fleet Radio Unit Pacific map
collection (846 overlays, mid-1943 to 1945, on UNT's Portal to Texas History)
plots what US radio intelligence knew of Japanese shipping, day by day, in
pencil. `tools/frupac.py` finds the maps for a ship or a date. The zoom
viewer (`https://texashistory.unt.edu/ark:/67531/<map>/m1/1/zoom/`) serves
full-resolution tiles and the notes are legible there; the plain page images
are only ~1500 px wide. The collection is CC BY-NC-ND, so the maps are linked
and read in place, never copied.

### frupac.yml fields (a list, one entry per note)

| Field | Meaning |
|---|---|
| `id` | `F01`, `F02`, … within the patrol |
| `map` | Portal ark id (`metapth1733069` → `https://texashistory.unt.edu/ark:/67531/metapth1733069/`) |
| `map_date` | The map's date in the catalog |
| `view` | Zoom-viewer query that frames the note: append to `…/<map>/m1/1/zoom/?` |
| `text` | The note as written, line breaks as ` / `, `?` for an unsure reading |
| `dtg` | The message date-time group written with the note (day + time, zone not given) |
| `date`, `time` | The event's day and time as written (`1515/29` → the 29th, 1515); the month is the map's |
| `lat_est`, `lon_est` | Decimal degrees, **estimated** from where the mark sits on the map: against a printed grid where there is one (±0.1–0.2°), otherwise against the overlay's `120`/`130` meridian labels assumed to sit on 20N (±0.3°). Blank when the note has no mark of its own |
| `ship` | As written (FRUPAC's romanization) |
| `event` | `torpedoed`, `sank`, `attacked`, `torpedo_attack`, `torpedo_track`, `sub_contact`, `sub_sighted`, `df_sub` (a direction-finding fix on a submarine), `claim` (a US boat's own report), `convoy`, `position`, `arrival`, … |
| `attack` | The boat's attack (`ref` in positions.csv) the note belongs to, if any |
| `relation` | `match` (the same event), `candidate` (time and place fit but something doesn't), `context` (nearby, probably not this boat) |
| `note` | Reasoning, and agreement or disagreement with the boat's report |

**Assumption:** FRUPAC notes carry no zone letter. They are taken to repeat
the Japanese time (zone I, −9), which the matches bear out (below).
The kit's `tools/check_crossrefs.py` prints each note against its attack in UTC.

**In an engagement:** the kit's `tools/build_engagement.py` reads a tracked boat's `frupac.yml` like her
`japanese.yml`. Every note whose `date` and `time` (zone I assumed) fall in an engagement's window becomes an entry of
it, with `actor: FRUPAC`, `of: us`, `basis: assumed` and the zone assumption in its `note`; the note's own `event` word
is kept beside the engagement's kind. FRUPAC is a source about the convoy, not a participant. The mapping of event
words, and how the pages show the notes, is in the kit's `guides/ENGAGEMENTS.md`.

## Recognition silhouettes (silhouettes/silhouettes.yml)

The conventions (views, units, parts, how each plate was traced) are in the file's own header; each entry cites its
plate in `source` or `plate` and `sources`. One optional field records where on the plate's scan the outline was traced
from:

| Field | Meaning |
|---|---|
| `crop` | The section of the scan the outline was traced from, for finding the drawing on the scan and for starting a later retrace there; no page draws it, and `silhouettes.json` leaves it out. A ship has one; an aircraft has one per view (`crop: {plan: ..., front: ..., profile: ...}`). Each holds `scan`, `box`, `mirrored`, `px_per_ft` and, for a drawing printed sideways, `turn` |
| `scan` | The page image: `ia:<Internet Archive identifier>/<leaf>` (the leaf number of the item's page images, as the entries cite it), `ibiblio:<path>` for an image on ibiblio (HyperWar), or `gbooks:<Google Books id>/p<PDF page>` for a page of a Google Books PDF, rendered at 400 dpi |
| `width` | The width in pixels of the page image the box was measured on, when it isn't the one the archive serves (TM 9-2800's boxes are on a 2246 px page) |
| `box` | `[x, y, w, h]` in the scan's own pixels at the full resolution the archive serves (the item's JPEG 2000 leaf; HyperWar's full-size image): the outline's extent laid on the drawing |
| `mirrored` | `true` when the outline is the drawing flipped left to right (the plate draws the bow or nose on the left). Plan and head-on views are symmetric about their centre line and are `false` |
| `turn` | Degrees clockwise the section is turned before the outline is laid on it, for a drawing printed sideways (`90`), or a fraction of a degree to level a scan's waterline; `turn_centre` `[x, y]` when it was turned about a point other than the page's centre |
| `px_per_ft` | The scan's pixels to a foot at the drawing: the box's width over the span (plan, head-on) or the length (profile, ship) |

Each silhouette has two versions: the solid shape (level 1: a ship's or vehicle's `parts`, built into `d`; an aircraft
view's `d`) and a detailed one, the same shape with the plate's own key lines and small white areas knocked out in the
paper colour (level 2). The detail is in the solid path's own frame, beside it: on a ship or vehicle at the entry's
level, on an aircraft inside each view (`plan: { w, h, d, detail }`). `silhouettes.json` carries it as it is.

| Field | Meaning |
|---|---|
| `detail` | `{ lines, fills }`: `lines` an SVG path of polylines, drawn as a stroke in the paper colour (0.4 pt at print size, no fill); `fills` an SVG path filled with the paper colour, even-odd (glazing, windows, an opening between struts). Either may be empty. Or `none`: the plate draws nothing inside the outline worth taking. Left out: not done yet |
| `detail_note` | With `detail: none`, why (one line) |

`detail` is written by `tools/silhouette_detail.py`, never by hand: every mark is a threshold, opening or skeleton of
the plate's pixels inside the outline, placed by `crop`. The thresholds it used are in
`silhouettes/detail-params.yml` (hand-edited), by entry and, for aircraft, by view, so a rerun reproduces the result:
`method` (`lines`: the plate's dark ink lines; `marks`: its white marks on a solid silhouette; `lines+marks`; `none`
or `skip`, each with a `note`), and as needed `dark`, `white`, `min_len`, `orient` (`h` or `any`), `inset`, `thin`,
`min_fill`, `edge`, `tol`, `search`, `offset` (a fixed `[dx, dy]` where the search drifts), `rules`, `hug`, `within_ink`, `max_fill` and `drop` (rectangles `[x0, y0, x1, y1]` in the path's units whose pieces are left out).

An aircraft may also carry a third version, `level6`: a drawing retraced smooth from the plate, with its canopies and propellers. The drawing is in
`silhouettes/level6/<id>-<view>.svg`, one file a view, in the outline's own frame (span or length 100 units). The
book and the pages use it where a silhouette is shown large enough for its lines; `silhouettes.json` carries the field,
not the drawing.

| Field | Meaning |
|---|---|
| `views` | The views drawn. Each file holds three paths: `body` (black, #1b1b1b), `lines` (the plate's panel lines knocked out, grey #9a9a9a; set them white at strip sizes) and `glass` (canopy glazing, white at every size) |
| `source`, `sources` | The plate the drawing was retraced from, when it is not the outline's own |
| `prop` | The propellers the plates leave out, drawn in: `blades`, `dia` (feet), and either `source` and `sources`, or `assumed` (why that size) |

A ship's `level6` is `{view: profile}`: the drawing is `silhouettes/level6/<id>.svg`, in feet, x from the stern, the
waterline at y=0 and heights drawn upward (negative y), bow to the right, retraced from the entry's own plate. Its paths are
classed `body` (black), `lines` (the plate's lines knocked out, grey; white at strip sizes) and `white` (paper white at every
size: the Japanese merchants' well decks, and under the ONI 208 liners' line drawings, which keep their plates' white
superstructures).
A ship-specific drawing on a class entry names its `file` (in `silhouettes/level6/`) and its `ship`, and its `source`
opens with an asterisk: it draws that one ship from her photographs, not the class plate (SUMNER: USS Haynsworth, with
its tones in classes `tone`).

The boxes were found by laying the outline on the scan's thresholded ink at the scale, flip and place that fit best,
so they are as close as the outline is to the drawing. An entry with no `crop` says why in a comment: drawn by hand to
printed heights, traced from a vector drawing, or a scan not yet matched.

## 3D models (models/<id>.yml)

One ship, class or aircraft in three dimensions: `<id>.yml` is hand-edited, measurements in feet, each part from a drawing
the file cites; `<id>.glb` is generated from it by `tools/build_models.py` and never edited. A `.glb` is glTF 2.0 in one
file, an open format that three.js (its `GLTFLoader`), Blender and most 3D programs read.

| Field | Meaning |
|---|---|
| `name`, `kind` | What it is, in words; `aircraft`, `submarine`, `destroyer` or another kind of ship. `aircraft` sets the frame (below) |
| `silhouette` | Its entry in `silhouettes/silhouettes.yml` |
| `sources` | `SOURCES.yml` ids |
| `drawn_from` | A list: what was measured, and the page it was read from in the source's citation form |
| `assumed` | A list: what no drawing gives, and what stands in for it. A model is only as good as this list is honest |
| `note` | Anything a user should know: what is left off, which mark or date it is |
| `origin` | `[x, y]`: the point of the drawings' frame that is the `.glb`'s zero |
| `paints` | name -> a paint (below) |
| `tables` | name -> `[[x, height], ...]`: a height that runs along the hull (the deck at the side), straight between its rows |
| `shapes` | name -> `{parts, moving}`: something placed more than once, or that turns (a gun, a propeller), in its own frame |
| `parts` | The model, a list of parts (below) |

**The frame.** Feet, as the drawings are read. A ship's `x` runs forward from the stern, `y` up from the drawn waterline, `z` to
starboard. An aircraft's `x` runs aft from the nose, `y` up from the thrust line, `z` to starboard. The `.glb` is in metres, `y`
up, the bow or the nose toward `+z` and starboard toward `-x`, as glTF asks.

**What turns** is a node of its own in the `.glb`, named (`Mount 51`, `Mount 51, guns`, `propeller`), its pivot at its own zero. A gun
trains to starboard by a negative turn about `y` and elevates by a negative turn about `x`; a propeller turns about `z`. `asset.extras`
carries `made_from`, `drawn_from`, `sources` and `assumed`, so the file still says where it came from when it is away from this folder.

**A paint** has a `color` (`"#rrggbb"`) and as needed `rough`, `metal` and `alpha` (0 to 1). `top` names another paint for the faces that look
up (a deck on a grey house). Or it is `bands`, `[[up to, paint], ...]` along `axis` (`y` unless given): the hull's colours, cut where they meet.

### Parts

A part is one kind, its paint, and what the kind needs. Any part may have:

| Field | Meaning |
|---|---|
| `paint` | A name in `paints` |
| `mirror` | `true`: the same again on the other side |
| `repeat` | `[how many, [dx, dy, dz]]` |
| `sides`, `crease` | How many sides a round thing has; the angle in degrees past which an edge is drawn sharp |
| `from`, `assumed`, `note` | Where this part was read, or that it is assumed and on what ground |

A height may be a number, a table (`deck`) or a table and a sum (`deck+2.5`), read at the part's own `x`.

| Kind | Value | Fields |
|---|---|---|
| `box` | `[x0, x1, y0, y1, z0, z1]` | |
| `rod` | `[from, to, radius, radius at to]`: a cylinder or a cone | |
| `lathe` | `[[radius, distance along the axis], ...]`: a turned shape | `at`; `axis` (`x`, `y`, `z` or a direction) |
| `tube` | points: a pipe | `r`; `closed` |
| `block` | `[[x, z], ...]`: an outline seen from above, stood up | `y` `[bottom, top]`; `both`: the outline is one side of a symmetrical whole |
| `side` | `[[x, y], ...]`: an outline seen from the side | `z` `[near, far]`, either a list with one value a point |
| `wall` | `[[x, z], ...]`: plating along a path (a bulwark, a gun tub) | `y` `[bottom, top]`; `thick`; `both`; `closed` |
| `oval` | `[radius along, radius across]`: a raked casing (a stack) | `rows` `[[x, y, scale, tilt], ...]` |
| `wire` | points: a line with no thickness (a stay, an aerial) | |
| `rail` | `[[x, z], ...]`: posts and lines | `y`; `h` (the lines' heights); `every` (the posts' spacing); `line` (the lines' paint); `both`; `closed` |
| `ladder` | `[foot, top]` | `wide`; `every`; `across` (`x` or `z`); `rungs_only` |
| `loft` | `[{x, at: [[half breadth, y], ...]}, ...]`: a hull from its cross sections, keel to deck | `points` (resample each section to so many); `smooth`; `step`; `span` `[x0, x1]`; `edge` (a table of the plan's half breadths) and `sheer` (a table of the deck's height), which the sections are scaled to; `stem` and `stern` `[[y, x], ...]`, the profile's ends, `blunt` for round ones; `name` |
| `ports` | `[first x, last x, how many]`: openings laid on a side | `over` (a loft's name) or `at_z`; `y`; `size` `[long, high]`; `off` |
| `figures` | `[text, x, y, height]`: a hull number | `over` |
| `place` | a name in `shapes`, stood at a point as a node | `at`; `train` and `elevate` in degrees; `name`, or `[starboard's, port's]` with `mirror` |
| `blades` | `[how many, tip radius, root radius, widest chord, pitch]`: a propeller about `x` | `hand` (`-1` turns the other way); `fullest` |

For aircraft:

| Kind | Value | Fields |
|---|---|---|
| `fuselage` | `[[x, half breadth, bottom, top, height of the widest line], ...]` | `square` (how full the section is; 2 is an ellipse); `hood`: `width` and `top` of the glass along `x`, `well` (the cockpit's ends), `floor`, `inside` (its paint) |
| `canopy` | the hoops' `x`s | `frame` (paint); `rails` `[[angle round from starboard, x0, x1], ...]` |
| `wing` | `[[out, leading edge, trailing edge], ...]`: a wing or tailplane, both sides | `height` (a number or `[[out, y], ...]`); `thick` `[at the root, at the tip]`; `fillet`; `steps`; `under` (paint); `name` |
| `fin` | `[[x, y], ...]`, front edge, top, rear edge | `thick` |
| `hinge` | `[out from, out to, fraction of the chord, the same at the far end]`: a line on a wing | `over` |
| `marking` | `hinomaru` or `star-and-bar` | `r`; `over` a wing (`out`, `chord`, `faces`) or the `body` (`x`, `y`); its paints: `edge` and `field`, or `white` and `field` |

A shape's `moving` is name -> `{at, elevates, parts}`: what moves on it, about `at`. YAML reads a bare `on` as true and `-.6` as text, so
a field is `over` and a number below one is written `-0.6`.
