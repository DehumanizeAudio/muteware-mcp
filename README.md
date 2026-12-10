# Muteware MCP servers

Three remote MCP servers for finance and public sector work in Europe. They run on muteware.com, need no key and no install, and are free to use. This repository holds their descriptions and connection examples. The servers themselves are hosted, so there is nothing to build.

| Server | For | Endpoint | Tools |
|---|---|---|---|
| [Muteware finance tools](servers/finance-tools.md) | Tools for checking and calculating bank and tax numbers: IBAN (check, calculate from a national bank code and account number, split into parts), EU VAT numbers (looked up in VIES, the service of the European Commission), VAT amounts, Spanish NIF, DNI and NIE numbers, and made up IBANs and Dutch BSNs for testing software. | `https://muteware.com/mcp` | 10 |
| [Muteware e-invoice tools](servers/e-invoice-tools.md) | Tools for electronic invoices in Europe. | `https://muteware.com/mcp/e-invoice` | 4 |
| [Muteware Dutch tenders](servers/dutch-tenders.md) | Tools for public tenders in the Netherlands, from TenderNed, the tendering platform of the Dutch government (open data, CC0). | `https://muteware.com/mcp/tenders` | 3 |

Every tool is read only: nothing is written or sent on your behalf.

## Connect in one minute

**Claude (web and desktop):** Settings, Connectors, Add custom connector, and paste an endpoint from the table.

**Claude Code:**

```
claude mcp add --transport http muteware-finance-tools https://muteware.com/mcp
claude mcp add --transport http muteware-e-invoice-tools https://muteware.com/mcp/e-invoice
claude mcp add --transport http muteware-dutch-tenders https://muteware.com/mcp/tenders
```

**Claude Code, all three at once as a plugin:**

```
/plugin install muteware-mcp --marketplace DehumanizeAudio/muteware-mcp
```

**Cursor, VS Code and other clients:** see [examples](examples/). This repository is also a plugin in the Agent Plugins format (`plugin.json` and `mcp.json`), for clients that install plugins from a repository.

## What the answers are and are not

- An IBAN or VAT number that passes a check is well formed or registered. It says nothing about who owns the account or whether a company can be trusted.
- The e-invoice check tests sums and main fields. It is not a validation against the XML schema or the Schematron rules.
- Tender data comes from TenderNed, the tendering platform of the Dutch government (open data, CC0). TenderNed itself is leading: deadlines and documents can change after publication.
- Generated IBANs and BSNs are test data only.

## Privacy

Nothing a tool receives is stored or written to a log. We only count which tool was called and by which kind of program. A VAT number is passed on to VIES of the European Commission, and that answer is kept for at most a day so the same number is not asked twice. Answers from TenderNed are kept for at most an hour. The servers keep no sessions.

Privacy policy: https://muteware.com/privacy/

## Questions

support@muteware.com, or the page for developers: https://muteware.com/developers/mcp/

The texts and examples in this repository are free to reuse (MIT, see LICENSE).
