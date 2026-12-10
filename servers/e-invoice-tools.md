# Muteware e-invoice tools

Tools for electronic invoices in Europe. read_e_invoice turns the XML of an invoice (UBL or CII, as used by Peppol BIS, XRechnung, ZUGFeRD and Factur-X) into plain fields; check_e_invoice tests its sums and main fields and says in plain words what is wrong. Two more tools check what an invoice claims: validate_iban for the IBAN of the payment and check_vat_number for the VAT number of the seller or buyer (looked up in VIES, the service of the European Commission). Use them instead of reading XML or doing the sums yourself. The check is not a validation against the XML schema or the Schematron rules of EN 16931, Peppol or XRechnung. A valid IBAN or VAT number says nothing about who owns the account or whether a company can be trusted.

- Endpoint (streamable HTTP, no key needed): `https://muteware.com/mcp/e-invoice`
- Name in the official MCP registry: `com.muteware/e-invoice-tools`
- Version: 1.0.0
- More: https://muteware.com/developers/mcp/#e-invoice

## Tools

| Tool | What it does | Details |
|---|---|---|
| `check_e_invoice` | Check an e-invoice | Reads the XML of an electronic invoice (UBL as used by Peppol BIS and XRechnung, or CII as used by XRechnung, ZUGFeRD and Factur-X) and tests it: the main fields are present, the lines add up to the totals, net plus VAT is gross, the VAT per rate adds up and follows from base and percentage, the amount to pay is right and the IBAN of the payment has correct check digits. Every test comes back with a sentence in plain words. It is not a validation against the XML schema or the Schematron rules of EN 16931, Peppol or XRechnung. Give the XML text itself, not a PDF. |
| `read_e_invoice` | Read an e-invoice | Turns the XML of an electronic invoice (UBL or CII: Peppol BIS, XRechnung, ZUGFeRD, Factur-X) into plain fields: number, dates, currency, seller and buyer with VAT numbers and addresses, every line with quantity, price and VAT rate, the VAT per rate, the totals and the payment details. Use it to book or summarise an invoice from its exact values instead of reading the XML by eye. Give the XML text itself, not a PDF. |
| `validate_iban` | Check an IBAN | Checks whether an IBAN is well formed: known country, the right length for that country and correct check digits (ISO 13616, modulo 97). Works for every country in the IBAN registry. Spaces are ignored. It does not tell whether the account exists or who owns it. |
| `check_vat_number` | Check a VAT number in VIES | Looks up an EU VAT number (and XI numbers of Northern Ireland) in VIES, the VAT Information Exchange System of the European Commission, and returns whether it is registered at this moment, with the name and address when the member state shares them. For a GB number, which is not in VIES, the check digits are tested and registry_checked is false unless the UK register could be asked. The answer is what VIES said at the time of asking; it is not the official consultation number that VIES gives a registered requester. At most 30 checks per ten minutes. |

## Things to ask

- Here is the XML of an XRechnung invoice. Do the sums add up, and which required fields are missing?
- Read this Peppol BIS invoice and give me the seller, the buyer, the lines and the totals as a table.

## Connect

See [the examples](../examples/) for Claude, Claude Code, Cursor and VS Code. The short form for Claude Code:

```
claude mcp add --transport http muteware-e-invoice-tools https://muteware.com/mcp/e-invoice
```
