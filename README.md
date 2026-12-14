# Local news source data

This repository records the government records that award-winning local news stories used, the sources where a reporter can get each kind of record, and the tools that say they cover those sources. San Francisco is the first city.

- 511 journalism award contests and 51,032 award entries.
- 81 San Francisco stories in the inventory. 56 of them use government records.
- 474 government records in those 56 stories.
- 291 uses of 195 sources.
- 118 tools. I described each one from its own pages.

Start with the award data in [`awards/`](awards/), the source inventory in [`inventory/`](inventory/), or the tool data in [`tools/`](tools/). The tables on the [Local news source guide](https://local-news-source-guide-1040721507408.us-west1.run.app), a website for reporters, come from this data. I also built [OpenCivicQuery](https://github.com/jdzhrch/Open-Civic-Query), one of the 118 tools (see the note at the end).

## Words used here

This repository and the guide use the same words. Some file and column names differ from them, and this list maps the two.

- A **government record** is one document or statement from a public body that a story used. `inventory/government-sources.tsv` holds the government records.
- A **source** is one place where a reporter can get one kind of government information. `inventory/entry-points.tsv` holds the sources. The column `entry_point` names a source in every table.
- A **use** is one story using one source.
- Each source has one of seven **types**. The guide’s “type” is the data’s `kind`.
- An **award contest** is one award program. An **edition** is one year’s round of a contest.
- A tool **says it covers** a source when its own pages say so.

## What is in this repository

The data has three parts.

The award data lists U.S. journalism award contests and the entries that won in one recent edition of each. Every entry carries a label for the place it is about. This makes it possible to pick out the award-winning stories about one city.

The source inventory starts from San Francisco’s award-winning stories. It records everything each story drew on: government records, interviews, other outlets’ reports and the rest. For each government record it records the question the record answers and the source where a reporter can get it. For each source it records how a reporter can get the records.

The tool data lists tools that offer government records in another way: services, AI connectors and open-source code. I describe each tool in the words of its own pages. A second table pairs tools with sources. In each pair, the tool’s pages name the source, claim a class that includes it, or leave it unclear.

| Part | File | One row is | Rows | Links to |
|---|---|---|---|---|
| Award data | `awards/programs.tsv` | one award contest, with a link to its latest winners list where I found one and how complete the collected list is | 511 | |
| | `awards/entries.tsv` | one award entry, with the place it is about | 51,032 | contests; inventory stories |
| Source inventory | `inventory/stories.tsv` | one story in the inventory, with its city and link, and a one-sentence summary for each story that used government records | 81 | |
| | `inventory/uses.tsv` | one story’s use of one source, government or not, with its class | 1,058 (291 of them uses of the 195 sources) | stories; sources |
| | `inventory/government-sources.tsv` | one government record in a story, with the question it answers | 474 | stories; sources |
| | `inventory/entry-points.tsv` | one source, with its type, level, layer and how to get it | 195 | |
| Tool data | `tools/tools.tsv` | one tool, with the records, places, price, form and link it states | 118 | |
| | `tools/claims.tsv` | one tool and one source: the tool’s pages name the source, claim its class, or leave it unclear; with the page and what the tool says it leaves out | 174 | tools; sources |

Two documents give the rules. [`docs/award-inclusion-rule.md`](docs/award-inclusion-rule.md) states which contests are in the award table and lists contests that are not included, with the reason for each. [`docs/sources-and-entry-points.md`](docs/sources-and-entry-points.md) defines government records, sources, uses, the five access layers and the line between a source and a tool.

All tables are tab-separated UTF-8 text with one header row. A field that contains a tab, a quote mark or a line break is wrapped in double quotes, so read the files with a CSV library and set the delimiter to a tab. An empty field means the value is missing or does not apply.

An example shows how the tables connect. KQED’s story “Fake Red Curbs Cause Confusion in San Francisco” is story 1 in `inventory/stories.tsv`. In `awards/entries.tsv`, entry 4141 carries `story_id` 1: second place for Feature Story/Light Subject, Radio/Podcast division, in the 2025 Greater Bay Area Journalism Awards (contest R030, San Francisco Press Club). In `inventory/uses.tsv`, story 1 has nine uses. One of them has the class `government record` and the source California Legislative Information. In `inventory/government-sources.tsv`, record s003 is the document behind that use: the California daylighting law. Its holder is the California Legislature. It answers the question “Whether California law bans parking within 20 feet of a crosswalk and when it took effect”. In `inventory/entry-points.tsv`, California Legislative Information is a state source of the type `system`, in layer 1. Its row says the site has an official bulk download with current records, and that a free outside service, the Open States API, says it offers these records. In `tools/claims.tsv`, one tool names this source (OpenCivicQuery), seven tools say they cover every state legislature, and for one tool the pages do not settle it. OpenCivicQuery’s row says the tool leaves out the text of California’s codes. Each tool’s price and form are in `tools/tools.tsv`.

## Definitions

The full definitions are in [`docs/sources-and-entry-points.md`](docs/sources-and-entry-points.md). These are the ones a reader needs first.

- A government record is a document or a statement from a public body: a city, county, school or special district, a state or federal agency, a legislature or a court. An elected official whom the reporter interviewed counts as an interviewee. Leaked records and records of foreign governments are not government records here.
- I recorded a government record when the story links to it, names it, or describes it clearly enough to identify it. I recorded how the reporter got it (for example “told to reporter” or “records request”) only when the story says so.
- A source is one place where a reporter can get one kind of government information. There are seven types: a system (a database or search system), an agency website (an agency’s or an official’s website and publications; an official’s account on a social media platform counts here), a records request channel, a press office, a body’s meetings, a court’s case records, and `unidentifiable`. A record that the story does not tie to any place goes to a source of the type `unidentifiable`. The guide calls this type “not identified”.
- A use is one story’s use of one source. Three pages from one agency website in one story make one use.
- Each source has an access layer:
  - 1: A ready interface exists and is free.
  - 2: A ready interface exists and is paid.
  - 3: The records are public, and no ready interface exists.
  - 4: The records are public by request (records requests and press offices).
  - 5: No ready record exists. The information is not public, or it was never recorded.

  A records request channel is in layer 5 when the records that the stories used from it are closed to the public by law.
- A tool’s claim on a source is `named` when the tool’s own pages name that body or system. It is `class` when the pages claim a whole class that includes it, such as every state legislature or every Legistar site. It is `unclear` when the pages do not settle the question. A tool says it covers a source only in `named` and `class` rows. A claim says only what the tool says about itself.

## How I made the data

The data comes from one chain of seven steps.

1. Award contests. I listed contests under the inclusion rule in [`docs/award-inclusion-rule.md`](docs/award-inclusion-rule.md). A contest is in the table when it judges specific published or broadcast work, or a journalist or an outlet on that year’s body of work. Professional journalists or outlets must be able to enter. The organizer is based in the U.S., or it is an international organization whose base is unclear and U.S. work can compete. The contest announced results at least once between 2023-01-01 and 2026-11-30. This gives 511 contests, 186 in the core tier and 325 in the extended tier. I matched core organizers against official rosters. I also drew five states at random and matched the contests that newsrooms there reported winning against the table.
2. Winners lists. For each of the 438 contests in the sample (`in_sample = yes`), I collected the winners of one recent edition from the organizer’s list or, for some contests, from news reports. The result is 51,032 entries, each with a link to its source. The lists of 376 contests are complete, 24 are partial, 37 come from news reports that name only some winners, and 1 contest has no list found.
3. Place labels. I labeled each outlet once as local (one city, town or county), metro (a metro area, with the city it is named after as its anchor), state, national or unknown. I labeled each entry title with the one city, town or county it points to, if any. A place in the title gives a `sure` label. Without one, a local outlet gives its city as `sure`, and a metro outlet gives its anchor city as `suspected`. All other entries have no place. I made the labels from the award lists alone, before I read any story. The result is 25,405 sure, 12,669 suspected and 12,958 with no place.
4. San Francisco’s entries. San Francisco has 152 sure and 305 suspected entries. I merged entries into stories by title. For the comparison, I put each title in lower case and treated every character other than a letter or a digit as a space between words. I merged entries whose titles match and have four or more words. I merged entries whose titles match and have fewer than four words only when their outlets also match. I compared outlets in the same way as titles. An entry with no title counts as a story of its own. The 457 entries give 421 stories. I numbered the stories in a fixed random order. The order only sets the story numbers: every story went through step 5.
5. Form screen and story text. I kept single reported stories and series with named stories. I left out awards for a whole outlet or a whole career, photo, design and headline awards, opinion and reviews, student divisions, and portfolios with no named story. I merged stories that appear under two titles. I then kept the stories about San Francisco or partly about it. A story about a region or the state that has real San Francisco material counts as partly about the city. I read the full text of 81 of these stories. Story text is not published here.
6. Government records and sources. I read each of the 81 stories for the government records it links to, names or describes. Each record got one row, with a one-sentence question that the record answers in the story. I left out anything outside the definition (for example an elected official whom the reporter interviewed). This gives 474 government records in 56 stories. The other 25 stories use no government record. I tied each record to a source. This gives 291 uses of 195 sources. Then I recorded everything else the 81 stories drew on. This gives 1,058 uses in all.
7. Access and tools. For each of the 102 sources that are systems, agency websites, meetings or courts, I recorded three facts: whether an official API or bulk download exists and returns current records; whether a free or paid service says it offers the records; and whether these cover the records the stories used. The layer follows from those facts under the rule in [`docs/sources-and-entry-points.md`](docs/sources-and-entry-points.md). 34 sources are in layer 1, 5 in layer 2 and 63 in layer 3. Of the 74 records request channels and press offices, 70 are in layer 4. The other four are records request channels in layer 5, because the records that the stories used from them are closed to the public by law: one person’s Social Security records, one person’s tax returns, a county child welfare report, and individual people’s immigration court files. Next, I gathered candidate tools from earlier inventories of such tools, from searches by record type, and from a catalog of newsroom AI tools. I read each candidate’s own pages and documentation. I kept the third parties that offer government records in another way, which gives 118 tools. For each tool, I read its pages against the 195 sources and recorded each match as `named`, `class` or `unclear`. For each unclear match, I looked in the tool’s own coverage list where it has one. I recorded what each tool’s pages say it leaves out. I read the tools’ pages between 2026-12-01 and 2026-12-13.

## Limits

- The inventory covers one city, San Francisco.
- The inventory describes reporting that won awards.
- What a tool covers is what the tool says about itself on its own pages. I read those pages between 2026-12-01 and 2026-12-13. I did not verify any tool’s coverage by using the tool. The tool facts are as of those dates.
- Text written for this dataset (story summaries and record descriptions) names a person only in a public role: an official, a candidate, an agency’s staff member, the head of an organization, or the named subject of a profile. Historic court cases keep their names. Titles and headlines are given as published and can carry other names. I left out any link whose address carries a name that the text leaves out.
- About 3 percent of award entries (1,459) have an empty outlet, because the winners list gives none in a readable form. In some of them the outlet’s name sits in the title. Such an entry gets a place label only from its title.

## Repeating the work in another city

Every award entry has a place label, or `none` when it points to no place. For another city, the labels give a starting list: entries whose title names the city, entries from the city’s own local outlets, and, for the city a metro outlet is named after, that outlet’s entries. Work for another city starts at step 4. Take the city’s `sure` and `suspected` entries from `awards/entries.tsv`, merge them into stories as step 4 describes, then follow steps 5 to 7. The city’s own sources need their own layers, because access to city records differs from city to city. Federal sources and their layers can be reused, and so can state sources for a city in the same state. The tool list in `tools/tools.tsv` is national and can be reused. The tools’ statements about the new city’s sources have to be read anew.

In the tables, the city is a column (`city` in `inventory/stories.tsv`). A new city adds rows, and it needs no new files.

## Columns

The column `kind` means a different thing in each table: the kind of a use, the kind of a record, the type of a source, or the kind of a tool. Each table’s notes say which.

### awards/programs.tsv

One row is one award contest. 511 rows. Key: `program_id`.

- `program_id`: the contest’s id, such as R001 or N014. The letter does not mark a type of contest.
- `program_name`: the contest’s name.
- `organizer`: the organization that runs the contest.
- `organizer_url`: the organizer’s page about the contest.
- `organizer_kind`: `journalism` or `outside` (an organization outside journalism).
- `organizer_country`: `US` when the organizer is based in the U.S., or `unclear` for an international organization whose base is unclear.
- `state`: the two-letter state of a state or local contest; `US` for a national contest; `MULTI` for a contest open to several states.
- `program_type`: the kind of organizer, such as state press association, state broadcasters association, AP state contest, SPJ chapter, press club, regional Emmy, regional Murrow, national or other.
- `level`: `local`, `state`, `multi-state` or `national`, from who may enter by place.
- `geographic_eligibility`: who may enter, by place, in words. When the contest’s pages do not state it, the value describes the work the contest covers or says `not stated`.
- `media_types`: the media the contest accepts.
- `audience`: `professional`, `both` for a professional contest with student divisions, or `unclear`.
- `tier`: `core` or `extended` (see the inclusion rule).
- `basis`: what the contest judges: `work` (specific published or broadcast work), `person` (a journalist or an outlet on the year’s body of work) or `unclear`.
- `in_sample`: `yes` for contests that journalism organizations run, `no` for others. I collected winners only for `yes`.
- `still_running`: whether the contest still runs: `yes`, `no` or `unclear`.
- `winners_url`: the most recent winners list I found. When the organizer’s page is gone, the address is an archived copy on web.archive.org.
- `winners_kind`: what that list is: a full list on a page, a file with a full list, an index of sub-pages, a partial list, a news article, none found, or unclear.
- `latest_winners_year`: the edition label of that list. Organizers label editions by the year of the work or the year of the ceremony.
- `years_public`: the years from 2023 to 2026 with public results.
- `collected_edition`: the edition whose entries are in `awards/entries.tsv`, in the organizer’s own label (it can be a range). For most contests it is the edition in `latest_winners_year`. Where the two differ, either the organizer labels one list in two ways (one page gives the year of the work, another the year of the ceremony), or the collected list is a different edition from the one at `winners_url`.
- `collected_list_url`: the source of the collected entries. When the organizer’s page is gone, the address is an archived copy on web.archive.org.
- `collected_list_type`: `complete list`, `partial list`, `news report only` (a news report that names only some winners) or `not found`. The four `collected` columns are empty for the 73 contests outside the sample. The one sampled contest with no list found has no edition and no address.
- `collected_entries`: the number of entries collected for that edition.

### awards/entries.tsv

One row is one award entry. 51,032 rows. Key: `entry_id`.

- `entry_id`: the entry’s number, from 1 up.
- `program_id`: the contest (links to `awards/programs.tsv`).
- `year`: the edition, in the organizer’s label.
- `category`: the category as the source names it.
- `division`: the division as the source names it, such as a size class or a medium.
- `placement`: the placing as the source names it, such as First Place, Winner or Honorable Mention.
- `outlet`: the outlet as the source names it.
- `work_title`: the title of the work. When the source credits an entry only by person, this field holds the credited names.
- `work_url`: a link to the work when the source gives one. Several links are separated by ` | `.
- `source_url`: the winners list the entry comes from. When the organizer’s page is gone, the address is an archived copy on web.archive.org.
- `place`: the city, town or county the entry is about, or empty.
- `place_state`: the two-letter code of that place’s state. A few entries carry a Canadian province or Bermuda.
- `place_status`: `sure`, `suspected` or `none` (see step 3).
- `place_basis`: what gave the place: `title`, `outlet`, `metro outlet` or `none`.
- `story_id`: the inventory story this entry belongs to (links to `inventory/stories.tsv`), or empty. A story that won several awards has several entries.

In this table, “the source” in a column note means the winners list.

### inventory/stories.tsv

One row is one story in the inventory. 81 rows. Key: `story_id`. A story’s awards are in `awards/entries.tsv` under the same `story_id`.

- `story_id`: the story’s number in San Francisco’s fixed random order (step 4). The numbers have gaps, because the inventory holds only the stories that passed the screens in step 5.
- `city`: the city whose inventory holds the story.
- `outlet`: the outlet that published it.
- `title`: the title of the award entry.
- `headline`: the story’s own headline on its page.
- `url`: the link to the story.
- `about_city`: `yes` (about the city) or `partly` (about a region or the state, with real material about the city).
- `note`: one sentence on what the story reports. Empty for the 25 stories that use no government record.

### inventory/uses.tsv

One row is one story’s use of one source, government or not. 1,058 rows. 291 of them are uses of the 195 sources in `inventory/entry-points.tsv`. There is no key column: a row is a use.

- `story_id`: the story (links to `inventory/stories.tsv`).
- `class`: the class of the use. The government classes are `government record` (a use of a source in layers 1 to 3), `government by request` (a records request or a press office) and `government, unidentifiable` (the story does not say where the information came from). The class value `government record` is narrower than the 474 government records: a record from a press office, for example, has a use of the class `government by request`. The other classes are `interview`, `observation`, `own analysis`, `own earlier coverage`, `news report`, `non-government record`, `private material` and `foreign government record`.
- `kind`: for a government use, the type of the source. For other uses, the kind of material: `interview`, `statement`, `observation`, `own analysis`, `own earlier coverage`, `news report`, `web page`, `report or document`, `study`, `dataset`, `social media post`, `internal record` or `private material`.
- `sector`: who the material comes from: `government: city`, `government: other local`, `government: state`, `government: federal`, `government (not in list)` (a public body outside the city’s list of sources), `public employee`, `individual`, `expert`, `company`, `nonprofit or community group`, `news outlet`, `union or professional association`, `university or research body`, `religious body`, `campaign or party` or `other`. For a foreign government record, the level is the foreign government’s own.
- `entry_point`: the source of a government use (links to `inventory/entry-points.tsv`); empty for other uses. This table carries no names of interviewees or of other non-government sources.

### inventory/government-sources.tsv

One row is one government record in a story. 474 rows. Key: `source_id`.

- `source_id`: the record’s id, such as s003.
- `story_id`: the story (links to `inventory/stories.tsv`).
- `entry_point`: the source where a reporter can get it (links to `inventory/entry-points.tsv`).
- `need`: one sentence on the question this record answers in the story.
- `source`: a short name for the document or statement.
- `holder`: the public body that holds it.
- `kind`: the kind of record: `legislation`, `report or document`, `internal record`, `statement`, `web page`, `court record`, `meeting record` or `dataset`.
- `named_how`: how the story refers to the record. `linked`: the story links to it. `named`: the story names it and gives no link. `described`: the story gives no link or name, and describes the record clearly enough to identify it.
- `story_link`: the link the story gives to it, if any. Several links are separated by ` | `. The cell is empty when the story gives no link, or when the link’s address carries a name that the text leaves out.
- `obtained`: how the reporter got it, only when the story says so, one of `public online`, `told to reporter`, `court filing`, `records request` or `archive visit`; otherwise `not stated`.
- `public_record`: whether anyone can read the record without asking the holder for it: `yes` (the holder published it, or it sits in an open archive or a court file), `no` (a reporter has to ask for it, as with an internal email or a statement to a reporter, or the holder keeps it from the public), or `unknown`. This is a different question from the layer. Layer 4 says that a reporter can ask for the records.
- `official_url`: the holder’s own address for the record, when it is known.

### inventory/entry-points.tsv

One row is one source. 195 rows. Key: `entry_point`.

- `entry_point`: the source’s name.
- `kind`: the source’s type: `system`, `agency website`, `records request`, `press office`, `meetings`, `court` or `unidentifiable`.
- `level`: `city`, `other local`, `state` or `federal`.
- `layer`: 1 to 5 (see Definitions); empty for unidentifiable sources. Four sources are in layer 5. All four are records request channels.
- `url`: the source’s own address.
- `official_interface`: `api`, `bulk` (a bulk download) or `none` (looked for, none exists). This column and the service columns below are empty for records request channels, press offices and unidentifiable sources, where the question does not apply.
- `official_interface_url`: the address of that interface.
- `official_interface_current`: whether the official interface returns current records: `yes`, `no` or `not checked` (the interface exists, and it asks for a key or refused access, so whether it returns current records is unknown); empty when there is no official interface. For the layer, an interface marked `not checked` counts as a ready interface.
- `free_service`: a free outside service that says it offers these records, or `none`.
- `free_service_url`: its address.
- `paid_service`: a paid service that says it offers these records, or `none`. It can be an outside service or the holder’s own fee-based system, such as PACER for federal courts.
- `paid_service_url`: its address.
- `covers_used`: whether the interface and services above cover the records the stories used: `yes`, `partly`, `no` or `unknown`; empty when there is none. For the layer, `yes` and `partly` count; `no` and `unknown` do not.
- `how_to_get`: how a reporter can get the records. For a source in layer 5, it says instead that the holder does not release the records to the public, and what the story says about how the reporter got them.

### tools/tools.tsv

One row is one tool. 118 rows. Key: `tool`. The descriptive columns hold what the tool states on its own pages. `kind`, `price_category` and `status` are labels I assigned from those pages. I read the pages between 2026-12-01 and 2026-12-13. Prices are as of 2026-12-13. “Not stated” means the pages I read do not say.

- `tool`: the tool’s name.
- `kind`: `service`, `ai connector` or `open-source code`. `open-source code` is code that its maker publishes in a public code repository, where anyone can read it.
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
- `status`: `operating`, or `not reachable` when the tool’s pages did not load on the days I read them (no tool has this value).
- `built_on`: the system or interface the tool says it draws its records from, when it names one.
- `url`: the tool’s address.

### tools/claims.tsv

One row is one tool and one source: the tool’s pages name the source, claim a class that includes it, or leave it unclear. 174 rows: 102 `named`, 49 `class` and 23 `unclear`. Key: `tool` and `entry_point` together.

- `tool`: the tool (links to `tools/tools.tsv`).
- `entry_point`: the source (links to `inventory/entry-points.tsv`).
- `claim`: `named`, `class` or `unclear` (see Definitions).
- `gives`: `content` or `pointer`, for this source.
- `basis`: what the tool’s pages say, with the page.
- `leaves_out`: what the tool’s own pages say it does not offer for this source, if anything.
- `leaves_out_page`: the page that says so.
- `unclear_reason`: for an `unclear` row, why the pages do not settle it; empty otherwise.

## License, citation and updates

The data and documents are under the Creative Commons Attribution 4.0 International license ([`LICENSE`](LICENSE)).

Suggested citation:

> Zhang, R. (2026). Local news source data (Version 2026-12-13) [Data set]. https://github.com/jdzhrch/local-news-source-data

The date in the citation is the version date. This version’s date is 2026-12-13. Cite the version date of the data you used.

To add to or update the data, open an issue in this repository and name the file and the row. Tool makers, outlets and award organizers who want to update their own rows can do the same.

## Note on OpenCivicQuery

I built OpenCivicQuery, one of the 118 tools. Its rows follow the same rule as every other tool: they record what its own pages say, which here means its public repository and documentation.
