# Sources and entry points

This document defines the units of the source inventory. It covers what counts as a government source, what an entry point is, how source uses are counted, the five layers of access, the classes of other sources, and the line between a source and a tool.

## Government source

A government source is a record or a statement from a public body. Public bodies are cities, counties, school districts, special districts, state and federal agencies, legislatures and courts.

These are outside the definition:

- An elected official whom the reporter interviewed, in person or in writing. That official is an interviewee. An elected official’s public statements stay inside: press conferences, speeches, press releases, social media posts, and statements from the office’s spokespeople to the reporter.
- Leaked records.
- Records of foreign governments.
- Anything that does not come from government: other news outlets, nonprofits, companies, researchers, and the reporter’s own data.

A filing that an individual or a company must make with a public body counts as a government source. The public body is its holder.

A source is recorded only when the story names it or links to it. Nothing is inferred. How the reporter got a source (for example from a press office or through a records request) is recorded only when the story itself says so.

## Entry point

An entry point is one place where a kind of government information can be obtained. There are six kinds.

| Kind | One entry point is | Example |
|---|---|---|
| system | one database or search system with its own way to query or download | an open data portal, a legislation system, a court docket system |
| agency website | one agency’s or official’s website and publications (an official’s account on a social media platform counts here) | the transportation agency’s pages and reports |
| records request | one agency’s channel for public records requests (retrieval from an archive counts here) | a request to the health department |
| press office | one agency’s replies to reporters | a statement from the police department’s spokesperson |
| meetings | one body’s meetings: agendas, minutes, video and votes | the Board of Supervisors’ meetings |
| court | one court’s case records | the county superior court |

Some sources cannot be tied to an entry point, because the story does not say where the information came from. Such a source gets an entry point named `unidentifiable: <holder>` and the kind `unidentifiable`.

## Source use

One source use is one use of one entry point by one story. Several documents from one entry point in one story are one use. For example, a story that quotes three pages of the transportation agency’s website has one use of that website.

The inventory therefore has two counts for government sources. The 478 government sources are documents and statements, one row each. The 295 government source uses are pairs of a story and an entry point.

## Five layers

Each entry point has a layer. The layer says how a reporter can get the records.

| Layer | Definition |
|---|---|
| 1 | A ready interface exists and is free. It can be official or run by someone else. |
| 2 | A ready interface exists and is paid. |
| 3 | The records are public, and no ready interface exists. |
| 4 | The records are public by request. An agency’s replies to reporters are in this layer. |
| 5 | No ready record exists. The information is not public, or it was never recorded. |

A ready interface is one of two things. It can be an official API or bulk download that returns current records. It can also be a free or paid service run by someone else that serves the records through an interface. A service that is built for AI assistants does not count when an entry point gets its layer. Such services are listed in the tool data.

An entry point goes to the layer with the smallest number that has a path that works. Records requests and press offices are layer 4 by definition, with one exception. A records request channel is in layer 5 when the records that the stories used from it are closed to the public by law. Unidentifiable entry points have no layer.

The same kind of system can be open in one city and closed in another. Each city’s own entry points therefore get their own layers. A federal entry point has the same layer for every city.

## Other sources

Government sources are one class among everything a story used. Every other source in a story is recorded too, with these units.

| Kind | One use is |
|---|---|
| interview | one person who speaks for themselves, or one organization however many of its people speak. An elected official whom the reporter interviewed belongs here. |
| observation | the story (one use) |
| own analysis | the story (one use) |
| own earlier coverage | the story (one use) |
| news report | one other outlet |
| non-government record (a study, a report or document, a web page, a dataset, a social media post) | one person or organization that published it |
| private material (material that someone gave the reporter privately, or leaked material) | one person or organization it came from |

The inventory publishes only the class, kind and sector of these uses. It does not publish the names of the people or organizations behind them.

Entry points and layers apply to government sources only.

Some classes cannot be found as a record. The reporter has to ask, watch or work them out: interviews, observation, own analysis, private material, and government sources by request. Other classes are records that exist and can be found: government records, non-government records, other outlets’ reports, and the outlet’s own earlier coverage.

## Sources and tools

The line between a source and a tool depends on who holds the records.

- A source is the place where a government publishes its records. This includes its own website, portal, dataset or interface. It also includes any platform the government publishes through, such as a legislation system, a meeting video host or a code library, even when a vendor hosts it. A reporter who uses such a platform directly is at the source. These places are entry points.
- A dataset that someone other than the government compiled is a non-government source.
- A tool is a third party. It takes records from those places and offers them in another way. Examples are an aggregator, a search or alert service, a commercial records product, an AI connector, and maintained code that collects records from a platform or from many bodies.
- General web infrastructure (scraping, web search, page monitoring, web archives) works on any page and holds no records. It is neither a source nor a tool.

A search for tools returns many sources as well. Each entry on the list of candidates therefore got a role, and only entries with the role tool appear in `tools/tools.tsv`. A city’s list of entry points comes from its stories. A source that turned up in a search for tools and that no story used is not added to it.
