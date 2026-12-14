# Local news source data

This repository records which government sources award-winning local news stories used, where a reporter can get each of those sources, and which tools say they provide them. San Francisco is the first city.

- 511 journalism award contests and 50,106 award entries.
- 83 San Francisco stories in the source inventory. 57 of them use government sources.
- 295 uses of government sources, on 200 entry points.
- 118 tools. Each one is described from its own pages.

Start with the award data in [`awards/`](awards/), the source inventory in [`inventory/`](inventory/), or the tool data in [`tools/`](tools/). A reporter’s guide website builds its pages from these tables alone. The author of this repository also builds [OpenCivicQuery](https://github.com/jdzhrch/Open-Civic-Query), one of the 118 tools (see the author statement at the end).

## What is in this repository

The data has three parts.

The award data lists U.S. journalism award contests and the entries that won in each contest’s latest edition. Every entry carries a label for the place it is about. This makes it possible to pick out the award-winning stories about one city.

The source inventory starts from San Francisco’s award-winning stories. It records every source each story used, government or not. For each government source it records the document and the entry point where a reporter can get it. For each entry point it records how a reporter can get the records.

The tool data lists tools that offer government records in another way: services, AI connectors and open-source code. Each tool is described in its own words. A second table records which entry points each tool says it provides.

| Part | File | One row is | Rows | Links to |
|---|---|---|---|---|
| Award data | `awards/programs.tsv` | one award contest, with a link to its latest winners list and how complete that list is | 511 | |
| | `awards/entries.tsv` | one award entry, with the place it is about | 50,106 | contests; inventory stories |
| Source inventory | `inventory/stories.tsv` | one story in the inventory, with its city, link and a one-sentence summary | 83 | |
| | `inventory/uses.tsv` | one use of one source by one story, government or not, with its class | 1,066 (295 government uses on an entry point) | stories; entry points |
| | `inventory/government-sources.tsv` | one government document or statement in a story, with the question it answers | 478 | stories; entry points |
| | `inventory/entry-points.tsv` | one entry point, with its kind, level, layer and how to get it | 200 | |
| Tool data | `tools/tools.tsv` | one tool, with the records, places, price, form and link it states | 118 | |
| | `tools/claims.tsv` | one tool that says it provides one entry point, with the page that says so and what the tool says it leaves out | 170 | tools; entry points |

Two documents give the rules. [`docs/award-inclusion-rule.md`](docs/award-inclusion-rule.md) states which contests are in the award table and lists the 20 contests that were taken out, with the reason. [`docs/sources-and-entry-points.md`](docs/sources-and-entry-points.md) defines government sources, entry points, source uses, the five layers and the line between a source and a tool.

All tables are tab-separated UTF-8 text with one header row. A field that contains a tab, a quote mark or a line break is wrapped in double quotes, so read the files with a CSV library and set the delimiter to a tab. An empty field means the value is missing or does not apply.

An example shows how the tables connect. KQED Public Radio’s story “Fake Red Curbs Cause Confusion in San Francisco” is story 1 in `inventory/stories.tsv`. In `awards/entries.tsv`, entry 4141 carries `story_id` 1: second place for Feature Story/Light Subject, Radio/Podcast division, in the 2025 Greater Bay Area Journalism Awards (contest R030, San Francisco Press Club). In `inventory/uses.tsv`, story 1 has nine uses. One of them has the class `government record` and the entry point California Legislative Information. In `inventory/government-sources.tsv`, source s003 is the document behind that use: the California daylighting law. Its holder is the California Legislature. It answers the question “Whether California law bans parking within 20 feet of a crosswalk and when it took effect”. In `inventory/entry-points.tsv`, California Legislative Information is a state system in layer 1. Its row says the site has an official bulk download with current records, and that a free outside service, the Open States API, says it offers these records. In `tools/claims.tsv`, one tool names this entry point (OpenCivicQuery), seven tools say they cover every state legislature, and for one tool the pages do not settle it. OpenCivicQuery’s row says the tool leaves out the text of California’s codes. Each tool’s price and form are in `tools/tools.tsv`.

## Definitions

The full definitions are in [`docs/sources-and-entry-points.md`](docs/sources-and-entry-points.md). These are the ones a reader needs first.

- A government source is a record or a statement from a public body: a city, county, school or special district, a state or federal agency, a legislature or a court. An elected official whom the reporter interviewed counts as an interviewee. Leaked records and records of foreign governments are not government sources here.
- A source is recorded only when the story names it or links to it. How the reporter got it (for example “told to reporter” or “records request”) is recorded only when the story says so.
- An entry point is one place where a kind of government information can be obtained. There are six kinds: a system (a database or search system), an agency website (an agency’s or an official’s website and publications; an official’s account on a social media platform counts here), a records request channel, a press office, a body’s meetings, and a court’s case records. A source that the story does not tie to any place gets an entry point of the kind `unidentifiable`.
- A source use is one use of one entry point by one story. Three pages from one agency website in one story make one use.
- Each entry point has a layer: 1, a ready interface exists and is free; 2, a ready interface exists and is paid; 3, the records are public and no ready interface exists; 4, the records are public by request (records requests and press offices); 5, no ready record exists, or the information is not public. A records request channel is in layer 5 when the records that the stories used from it are closed to the public by law.
- A tool’s claim on an entry point is `named` when the tool’s own pages name that body or system. It is `class` when the pages claim a whole class that includes it, such as every state legislature or every Legistar site. It is `unclear` when the pages do not settle the question. A claim says only what the tool says about itself.

## How the data was made

The data comes from one chain of seven steps. Each step below says what was done and gives the accuracy checks that exist for it.

1. Award contests. Contests were listed under the inclusion rule in [`docs/award-inclusion-rule.md`](docs/award-inclusion-rule.md): 511 contests, 186 in the core tier and 325 in the extended tier. Core organizers were matched against official rosters. Five states were drawn at random as a completeness check. Newsrooms in those states reported winning 85 contests that met the rule, and 79 of them (93 percent) were already in the table. The six missing contests were added.
2. Winners lists. For each of the 434 contests in the sample (`in_sample = yes`), the latest edition’s winners were collected from the organizer’s list or, for some contests, from news reports. The result is 50,106 entries, each with a link to its source. The lists of 372 contests are complete, 24 are partial, 37 come from news reports that name only some winners, and 1 contest has no list found. A check of 60 random entries against their sources found 58 that matched on every field. One error was a “Co-Winner” written as “Winner”, and the other was a missing set of work links. A second check drew 20 contests at random from those with complete lists. Nineteen were complete, and one missed an entry where the page layout fused two rows. The errors found, and related errors in the same contests, were corrected.
3. Place labels. Each outlet was labeled once as local (one city, town or county), metro (a metro area, with the city it is named after as its anchor), state, national or unknown. Each entry title was labeled with the one city, town or county it points to, if any. A place in the title gives a `sure` label. Without one, a local outlet gives its city as `sure`, and a metro outlet gives its anchor city as `suspected`. All other entries have no place. The labels come from the award lists alone, before any story was read. The result is 24,918 sure, 12,435 suspected and 12,753 with no place. A check of 100 outlets and 100 entries found no outlet in the wrong city and one wrong `sure` entry label. A second check of 40 entries from 20 contests that were added later found one wrong label.
4. San Francisco’s entries. San Francisco has 152 sure and 305 suspected entries. Repeats of the same title were merged, which gives 421 stories in a fixed random order. The merge compares whole titles, so a story that was entered under a longer or shorter title can appear twice.
5. Form screen and story text. Single reported stories and series with named stories were kept. Awards for a whole outlet or a whole career, photo, design and headline awards, opinion and reviews, student divisions, and portfolios with no named story were left out. Of the 421 stories, 222 passed. Seven of these were the same story under another title, which leaves 215. Each story was then checked for whether it is about San Francisco. A story about a region or the state that has real San Francisco material counts as partly about the city. Of the 215, 100 are about the city or partly about it. The full text of 83 of those could be read. Story text is not published here. A check of 43 stories against an earlier, separate pass found the same form decision for 40.
6. Sources and entry points. Each of the 83 stories was read for the government sources it names or links. Each source got one row, with a one-sentence question that the source answers in the story. A source that is outside the definition (for example an elected official whom the reporter interviewed) was left out. This gives 478 government sources in 57 stories. The other 26 stories name no government source; most of them are arts, sports, religion and profile features. Each government source was tied to an entry point, which gives 295 uses on 200 entry points. Then every other source in the 83 stories was recorded, which gives 1,066 uses in all. A check of seven stories against an earlier pass matched closely. In three stories the new rows split a source in two or added one, and one city document that the story described only vaguely was missed. The second reading of the 83 stories found one government source that the first reading had missed. A check of two stories against an earlier record of their sources found that they matched.
7. Access and tool statements. For each of the 107 entry points that are systems, agency websites, meetings or courts, these facts were recorded: whether an official API or bulk download exists and returns current records, whether a free or paid outside service offers the records, and whether these cover the records the stories used. The layer follows from those facts: 35 entry points are in layer 1, 3 in layer 2 and 69 in layer 3. Of the 74 records requests and press offices, 71 are in layer 4. The other three are records request channels in layer 5, because the records that the stories used from them are closed to the public by law: one person’s Social Security records, one person’s tax returns, and a county child welfare report. Next, a list of 319 candidate entries was gathered from earlier inventories, ten searches by record type, and a catalog of newsroom AI tools. Each entry’s own pages and documentation were read. Each entry got a role, and 118 entries have the role tool. For each tool, its pages were read against the 200 entry points, and each match was recorded as `named`, `class` or `unclear`. Each unclear match was then looked up in the tool’s own coverage list where it has one. The pages of the tools with a claim were read again for statements of what the tool leaves out. A check of 40 random `named` or `class` claims against the tools’ pages found 29 supported, 10 weaker than recorded, none unsupported, and 1 that could not be checked because the page did not load. The weaker claims were corrected. The tools’ pages were read between 2026-12-01 and 2026-12-13.

## Limits

- The inventory covers one city, San Francisco.
- Award-winning stories use more sources than daily stories. The inventory describes reporting that won awards.
- What a tool covers is what the tool says about itself on its own pages. Those pages were read between 2026-12-01 and 2026-12-13. Nothing about a tool was verified by using it. A tool may have changed since then.
- Labels can be wrong. The accuracy checks for each step are in the section above.
- Text written for this dataset (story summaries and source descriptions) names a person only in a public role: an official, a candidate, an agency’s staff member, the head of an organization, or the named subject of a profile. Historic court cases keep their names. Titles and headlines are given as published and can carry other names. A link is left out when its address carries a name that was taken out of the text.
- About 3 percent of award entries (1,459) have an empty outlet, because the winners list gives none in a form that could be read. In some of them the outlet’s name sits in the title. Such an entry gets a place label only from its title.

## Repeating the work in another city

Every award entry already has a place label, or `none` when it points to no place. Work for another city starts at step 4: take the city’s `sure` and `suspected` entries from `awards/entries.tsv`, then follow steps 5 to 7. The city’s own entry points need new layers, because access to city records differs from city to city. Federal entry points and their layers can be reused, and so can state entry points for a city in the same state. The tool list in `tools/tools.tsv` is national and can be reused. The tools’ statements about the new city’s entry points have to be read anew.

In the tables, the city is a column (`city` in `inventory/stories.tsv`). A new city adds rows, and it needs no new files.

## Columns

### awards/programs.tsv

One row is one award contest. 511 rows. Key: `program_id`.

- `program_id`: the contest’s id, such as R001 or N014. The letter only reflects when the contest was added to the table.
- `program_name`: the contest’s name.
- `organizer`: the organization that runs the contest.
- `organizer_url`: the organizer’s page about the contest.
- `organizer_kind`: `journalism`, `outside` (an organization outside journalism) or `unclear`.
- `organizer_country`: the country where the organizer is based.
- `state`: the two-letter state of a state or local contest; `US` for a national contest; `MULTI` for a contest open to several states.
- `program_type`: the kind of organizer, such as state press association, state broadcasters association, AP state contest, SPJ chapter, press club, regional Emmy, regional Murrow, national or other.
- `level`: `local`, `state`, `multi-state` or `national`, from who may enter by place.
- `geographic_eligibility`: who may enter, by place, in words. When the contest’s pages do not state it, the value describes the work the contest covers or says `not stated`.
- `media_types`: the media the contest accepts.
- `audience`: `professional`, `both` for a professional contest with student divisions, or `unclear`.
- `tier`: `core` or `extended` (see the inclusion rule).
- `basis`: what the contest judges: `work` (specific published or broadcast work), `person` (a journalist or an outlet on the year’s body of work) or `unclear`.
- `in_sample`: `yes` for contests that journalism organizations run, `no` for others, `review` when unsettled. Winners were collected only for `yes`.
- `still_running`: whether the contest still runs: `yes`, `no` or `unclear`.
- `winners_url`: the most recent winners list found.
- `winners_kind`: what that list is: a full list on a page, a file with a full list, an index of sub-pages, a partial list, a news article, none found, or unclear.
- `latest_winners_year`: the edition label of that list. Organizers label editions by the year of the work or the year of the ceremony.
- `years_public`: the years from 2023 to 2026 with public results.
- `collected_edition`: the edition whose entries are in `awards/entries.tsv`, in the organizer’s own label (it can be a range).
- `collected_list_url`: the source of the collected entries.
- `collected_list_type`: `complete list`, `partial list`, `news report only` (a news report that names only some winners) or `not found`. The four `collected` columns are empty for the 77 contests outside the sample. The one sampled contest with no list found has no edition and no address.
- `collected_entries`: the number of entries collected for that edition.

### awards/entries.tsv

One row is one award entry. 50,106 rows. Key: `entry_id`.

- `entry_id`: the entry’s number, from 1 up.
- `program_id`: the contest (links to `awards/programs.tsv`).
- `year`: the edition, in the organizer’s label.
- `category`: the category as the source names it.
- `division`: the division as the source names it, such as a size class or a medium.
- `placement`: the placing as the source names it, such as First Place, Winner or Honorable Mention.
- `outlet`: the outlet as the source names it.
- `work_title`: the title of the work. When the source credits an entry only by person, this field holds the credited names.
- `work_url`: a link to the work when the source gives one. Several links are separated by ` | `.
- `source_url`: the winners list the entry comes from.
- `place`: the city, town or county the entry is about, or empty.
- `place_state`: the two-letter code of that place’s state. A few entries carry a Canadian province or Bermuda.
- `place_status`: `sure`, `suspected` or `none` (see step 3).
- `place_basis`: what gave the place: `title`, `outlet`, `metro outlet` or `none`.
- `story_id`: the inventory story this entry belongs to (links to `inventory/stories.tsv`), or empty. A story that won several awards has several entries.

### inventory/stories.tsv

One row is one story in the inventory. 83 rows. Key: `story_id`. A story’s awards are in `awards/entries.tsv` under the same `story_id`.

- `story_id`: the story’s number in San Francisco’s fixed random order. The numbers have gaps, because most stories did not reach the inventory.
- `city`: the city whose inventory holds the story.
- `outlet`: the outlet that published it.
- `title`: the title of the award entry.
- `headline`: the story’s own headline on its page.
- `url`: the link to the story.
- `about_city`: `yes` (about the city) or `partly` (about a region or the state, with real material about the city).
- `note`: one sentence on what the story reports. Empty for the 26 stories that name no government source.

### inventory/uses.tsv

One row is one use of one source by one story. 1,066 rows. 295 of them have an entry point. There is no key column: a row is a use.

- `story_id`: the story (links to `inventory/stories.tsv`).
- `class`: the class of the source. The government classes are `government record` (a record on an entry point in layers 1 to 3), `government by request` (a records request or a press office) and `government, unidentifiable` (the story does not say where the information came from). The other classes are `interview`, `observation`, `own analysis`, `own earlier coverage`, `news report`, `non-government record`, `private material` and `foreign government record`.
- `kind`: for a government source on an entry point, the kind of entry point. For other sources, the kind of source: `interview`, `statement`, `observation`, `own analysis`, `own earlier coverage`, `news report`, `web page`, `report or document`, `study`, `dataset`, `social media post`, `internal record` or `private material`.
- `sector`: who the source is: `government: city`, `government: other local`, `government: state`, `government: federal`, `government (not in list)` (a public body outside the city’s list of entry points), `public employee`, `individual`, `expert`, `company`, `nonprofit or community group`, `news outlet`, `union or professional association`, `university or research body`, `religious body`, `campaign or party` or `other`. For a foreign government record, the level is the foreign government’s own.
- `entry_point`: the entry point of a government use (links to `inventory/entry-points.tsv`); empty for other uses. This table carries no names of interviewees or of other non-government sources.

### inventory/government-sources.tsv

One row is one government document or statement in a story. 478 rows. Key: `source_id`.

- `source_id`: the source’s id, such as s003.
- `story_id`: the story (links to `inventory/stories.tsv`).
- `entry_point`: where a reporter can get it (links to `inventory/entry-points.tsv`).
- `need`: one sentence on the question this source answers in the story.
- `source`: a short name for the document or statement.
- `holder`: the public body that holds it.
- `kind`: the kind of record: `legislation`, `report or document`, `internal record`, `statement`, `web page`, `court record`, `meeting record` or `dataset`.
- `named_how`: how the story refers to it: `linked`, `named` or `described`.
- `story_link`: the link the story gives to it, if any. Several links are separated by ` | `.
- `obtained`: how the reporter got it, only when the story says so, one of `public online`, `told to reporter`, `court filing`, `records request` or `archive visit`; otherwise `not stated`.
- `public_record`: whether anyone can read the record without asking the holder for it: `yes` (the holder published it, or it sits in an open archive or a court file), `no` (a reporter has to ask for it, as with an internal email or a statement to a reporter, or the holder keeps it from the public), or `unknown`. This is a different question from the layer. Layer 4 says that a reporter can ask for the records.
- `official_url`: the holder’s own address for the record, when it is known.

### inventory/entry-points.tsv

One row is one entry point. 200 rows. Key: `entry_point`.

- `entry_point`: the entry point’s name.
- `kind`: `system`, `agency website`, `records request`, `press office`, `meetings`, `court` or `unidentifiable`.
- `level`: `city`, `other local`, `state` or `federal`.
- `layer`: 1 to 5 (see Definitions); empty for unidentifiable entry points. Three entry points in this version are in layer 5. All three are records request channels.
- `url`: the entry point’s own address.
- `official_interface`: `api`, `bulk` (a bulk download) or `none` (looked for, none exists). This column and the service columns below are empty for records requests, press offices and unidentifiable entry points, where the question does not apply.
- `official_interface_url`: the address of that interface.
- `official_interface_current`: whether the official interface returns current records: `yes`, `no` or `not checked` (the interface exists and asks for a key or blocked the request, so this was not verified); empty when there is no official interface.
- `free_service`: a free outside service that says it offers these records, or `none`.
- `free_service_url`: its address.
- `paid_service`: a paid outside service that says it offers these records, or `none`.
- `paid_service_url`: its address.
- `covers_used`: whether the interface and services above cover the records the stories used: `yes`, `partly`, `no` or `unknown`; empty when there is none.
- `how_to_get`: one sentence on how a reporter can get the records. For an entry point in layer 5, it says instead that the holder does not release the records to the public, and what the story says about how the reporter got them.

### tools/tools.tsv

One row is one tool. 118 rows. Key: `tool`. The descriptive columns hold what the tool states on its own pages. `kind`, `price_category` and `status` are labels this project assigned from those pages. The pages were read between 2026-12-01 and 2026-12-13, and every price was checked again on 2026-12-13. “Not stated” means the pages read did not say.

- `tool`: the tool’s name.
- `kind`: `service`, `ai connector` or `open-source code`.
- `record_types`: the kinds of records the tool says it offers.
- `places`: the places the tool says it covers.
- `period`: the time span the tool says it covers.
- `gives`: `content` (the records themselves), `pointer` (links or alerts that point to records), `both` or `not stated`.
- `price`: the price in the tool’s own terms: what a free tier offers and the lowest paid price, in the currency and period the tool gives, not converted.
- `price_category`: one of four labels.
  - `free`: a reporter pays nothing to get the records. A free key, a free account, or an open site with no account, paywall or paid plan counts as free.
  - `free tier plus paid`: a lasting free plan, or free use for some users such as journalists or non-commercial users, and paid plans.
  - `paid`: no lasting free plan. A free trial, one-time sign-up credits and public-benefit access on request do not count as a free tier. A tool that gives only a quote reads “paid (no public price; ...)”.
  - `price not public`: the tool’s own pages do not say whether it charges.
  - A connector or program that needs another service’s paid key to work is labeled by that key. An optional paid step does not change the label.
- `ai_interface`: the interface for AI assistants or programs: `mcp`, `api`, `both`, `none` or `not stated`.
- `status`: `operating`, or `not reachable` when the tool’s pages did not load on the days they were read (no tool in this version).
- `built_on`: the system or interface the tool says it draws its records from, when it names one.
- `url`: the tool’s address.

### tools/claims.tsv

One row is one tool that says it provides one entry point. 170 rows: 104 `named`, 35 `class` and 31 `unclear`. Key: `tool` and `entry_point` together.

- `tool`: the tool (links to `tools/tools.tsv`).
- `entry_point`: the entry point (links to `inventory/entry-points.tsv`).
- `claim`: `named`, `class` or `unclear` (see Definitions).
- `gives`: `content` or `pointer`, for this entry point.
- `basis`: what the tool’s pages say, with the page.
- `leaves_out`: what the tool’s own pages say it does not offer for this entry point, if anything.
- `leaves_out_page`: the page that says so.
- `unclear_reason`: for an `unclear` claim, why the pages do not settle it; empty otherwise.

## License, citation and corrections

The data and documents are under the Creative Commons Attribution 4.0 International license ([`LICENSE`](LICENSE)).

Suggested citation:

> Zhang, R. (2026). Local news source data [Data set]. https://github.com/jdzhrch/local-news-source-data

To report an error, open an issue in this repository. Name the file, the row and what is wrong. A tool maker who wants a row about their tool corrected does the same. An outlet or an award organizer can do the same for its rows.

## Author statement

OpenCivicQuery, one of the 118 tools, is built by the author of this repository. Its rows follow the same rule as every other tool: they record what its own pages say, which here means its public repository and documentation.
