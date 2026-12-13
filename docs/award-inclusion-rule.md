# Award contest inclusion rule

The rule was fixed on 2026-12-01 for the first version of the award table (`awards/programs.tsv`).

Each row of the table is one contest. The contest judges published journalism, U.S. outlets can enter it, and it announced results at least once between 2023-01-01 and 2026-11-30.

## Scope

The first version covers the 50 states and the District of Columbia. Puerto Rico, Guam and the other U.S. territories are not included yet. Their records and their reporting are often in Spanish, and their governments are organized in other ways. The territories are a planned extension.

## What one row is

A contest with its own judging and its own published results is one row. Categories inside a contest do not get their own rows.

Each A-Mark Foundation state prize has its own row. This holds even when a state press association presents the prize at its own ceremony, because the prize has its own entries, judges and prize money.

## Conditions

A contest is included when all of these conditions hold.

1. It judges specific published or broadcast work (stories, series, programs, photos, graphics), or a journalist or outlet on that year’s body of work.
2. Professional journalists or outlets can enter. A professional contest with student divisions is included. A contest for students only is not.
3. The organizer is based in the U.S., or the contest has a competition for U.S. work.
4. It announced results at least once between 2023-01-01 and 2026-11-30.
5. The organizer’s own site confirms that the contest exists. A contest whose site refused access is kept.

## Not included

- Honors for a career, a contribution or a whole organization that judge no specific work. Examples are halls of fame, lifetime achievement awards, and the honors that open government groups give to officials and journalists.
- Scholarships, fellowships and grants.
- Contests for students only.
- Contests whose organizer is based outside the U.S.
- Contests with no results between 2023-01-01 and 2026-11-30.

## Not used as conditions

Medium, subject, size and prestige are not conditions.

Some contests are run by organizations outside journalism, such as bar associations, teachers’ unions, medical societies and trade groups. The ones that turned up are kept with `organizer_kind = outside`. No family of them was searched on purpose. They have `in_sample = no`, so their winners were not collected. These contests pick stories by the sponsor’s subject. Stories from them would tilt the mix of sources toward those subjects. The sample is meant to hold local reporting that journalism peers judged.

## Two tiers

- Core: contests that state press associations, state broadcasters associations, Associated Press state groups, chapters of the Society of Professional Journalists and press clubs run, plus the contests of regional Emmy chapters and regional Murrow regions. National contests are not in this tier. The core tier was listed state by state and organizer type by organizer type, and it was checked against official rosters.
- Extended: every other contest. This includes national prizes, contests for one beat or one craft, and state or local contests that other organizations run. It is a known list, and it makes no claim to be complete.

## How completeness was checked

- Core organizers were matched against the rosters of NATAS chapters, RTDNA Murrow regions, SPJ professional chapters, state press associations and state broadcasters associations. A roster match confirms the organization only.
- Five states were drawn at random from the states that played no part in building the table: Iowa, Idaho, Illinois, Kentucky and Louisiana. In each state, the contests that 10 to 12 newsrooms reported winning were matched against the table. Of 85 contests that met the rule, 79 were in the table (93 percent). The six missing contests were then added. This check cannot find a contest that none of the sampled newsrooms won.

## Excluded contests

Twenty contests were found and then taken out of the table. They are listed here with the reason. The id is the one the contest had before it was taken out. It does not appear in `awards/programs.tsv`.

| Id | Contest | Organizer | Reason |
|---|---|---|---|
| R017 | James Madison Freedom of Information Awards | Society of Professional Journalists, Northern California Chapter | It honors a career, service or contribution and judges no specific work. |
| R038 | Mitchell W. Pearlman Freedom of Information Award | Connecticut Foundation for Open Government | It honors a career, service or contribution and judges no specific work. |
| R039 | Stephen A. Collins Memorial Award | Connecticut Council on Freedom of Information | It honors a career, service or contribution and judges no specific work. |
| R126 | Louisville Metro Journalism Awards | Society of Professional Journalists, Louisville Pro Chapter | The contest was listed twice. The same contest is R082, the SPJ Louisville Metro Journalism Awards. |
| R180 | Sunshine Award in Journalism | North Carolina Open Government Coalition | It honors a career, service or contribution and judges no specific work. |
| R241 | Strengthening Civil Society Journalism Award | South Dakota NewsMedia Association, John T. Vucurevich Foundation and Black Hills Area Community Foundation | It is a category within another contest. |
| R283 | Bayeux Calvados-Normandy Award for War Correspondents | City of Bayeux, Department of Calvados and Normandy Region | The organizer is based outside the U.S. |
| R305 | Digital Media Awards | WAN-IFRA | The organizer is based outside the U.S. |
| R315 | Fetisov Journalism Awards | Fetisov Charitable Foundation | The organizer is based outside the U.S. |
| R317 | FPA Media Awards | Foreign Press Association in London | The organizer is based outside the U.S. |
| R334 | IEEE-USA Award for Distinguished Literary Contributions Furthering Public Understanding and Advancement of the Engineering Profession | IEEE-USA | It honors a career, service or contribution and judges no specific work. |
| R377 | One World Media Awards | One World Media | The organizer is based outside the U.S. |
| R379 | Outstanding Journalism Award | American Correctional Association | No published results were found between 2023-01-01 and 2026-11-30. |
| R389 | Premios Ortega y Gasset de Periodismo | EL PAÍS and PRISA Media | The organizer is based outside the U.S. |
| R393 | Rory Peck Awards | Rory Peck Trust | The organizer is based outside the U.S. |
| R405 | Solo Video Contest | National Press Photographers Association | No published results were found between 2023-01-01 and 2026-11-30. |
| R406 | SOPA Awards for Editorial Excellence | Society of Publishers in Asia | The organizer is based outside the U.S. |
| R420 | World Press Photo Contest | World Press Photo Foundation | The organizer is based outside the U.S. |
| R426 | Open Government Award for Media | Virginia Coalition for Open Government | It honors a career, service or contribution and judges no specific work. |
| R437 | Openness in Government Awards (Opees) | Wisconsin Freedom of Information Council | It honors a career, service or contribution and judges no specific work. |

An organizer who thinks a contest was excluded by mistake can open an issue in this repository.
