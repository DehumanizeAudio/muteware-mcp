# Muteware Dutch tenders

Tools for public tenders in the Netherlands, from TenderNed, the tendering platform of the Dutch government (open data, CC0). search_dutch_tenders finds calls that are open for bids, award notices and prior notices by words, kind of contract, CPV code, region and dates. new_dutch_tenders lists the calls published in the last days, for a daily or weekly check. get_dutch_tender returns one announcement in full: description, deadline, CPV codes, region, procedure and the links to the announcement and its PDF. The announcements are in Dutch, so search with Dutch words and translate for the user when needed. Always give the link to the announcement: TenderNed itself is leading, and deadlines and documents can change after publication. The tools do not submit bids and do not read the tender documents themselves.

- Endpoint (streamable HTTP, no key needed): `https://muteware.com/mcp/tenders`
- Name in the official MCP registry: `com.muteware/dutch-tenders`
- Version: 1.0.0
- More: https://muteware.com/developers/mcp/#tenders

## Tools

| Tool | What it does | Details |
|---|---|---|
| `search_dutch_tenders` | Search Dutch public tenders | Searches the public tenders of the Netherlands on TenderNed, the tendering platform of the Dutch government. By default it returns calls that are still open for bids; it can also return award notices and prior notices. Filter by words (in Dutch), kind of contract (works, supplies, services), CPV code, region and dates. Returns title, buyer, publication date, deadline with the days left, procedure, a short summary and the link, with the total number found. Open data of TenderNed (CC0); the announcement on TenderNed is leading. |
| `new_dutch_tenders` | List new Dutch tenders | Lists the calls for tenders in the Netherlands that were published in the last days (default: since yesterday) and are still open for bids, newest first, from TenderNed. Made for a daily or weekly check: give words (in Dutch), a kind of contract, a CPV code or a region to follow one market. Returns title, buyer, publication date, deadline with the days left, a short summary and the link. |
| `get_dutch_tender` | Read one Dutch tender | Returns one announcement from TenderNed in full, by its id from the search tools: the description, the buyer, the deadline and the days left, the planned start and end of the contract, the kind of contract, the procedure, national or European, the CPV codes, the region, whether it was awarded or ended early, and the links to the announcement, its PDF and the platform where bids are handed in. The text is in Dutch, as published. |

## Things to ask

- Which Dutch public tenders for software development were published in the last seven days?
- Give me the deadline, the procedure and the link of this TenderNed announcement.

## Connect

See [the examples](../examples/) for Claude, Claude Code, Cursor and VS Code. The short form for Claude Code:

```
claude mcp add --transport http muteware-dutch-tenders https://muteware.com/mcp/tenders
```
