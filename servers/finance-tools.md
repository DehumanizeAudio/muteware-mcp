# Muteware finance tools

Tools for checking and calculating bank and tax numbers: IBAN (check, calculate from a national bank code and account number, split into parts), EU VAT numbers (looked up in VIES, the service of the European Commission), VAT amounts, Spanish NIF, DNI and NIE numbers, and made up IBANs and Dutch BSNs for testing software. Two tools read electronic invoices given as XML (UBL or CII: Peppol BIS, XRechnung, ZUGFeRD, Factur-X): one tests the sums and the main fields, the other returns the content as plain fields. Use them instead of working out check digits or reading XML yourself. The invoice check is not a validation against the XML schema or the Schematron rules. A valid IBAN or VAT number says nothing about who owns the account or whether a company can be trusted. Generated numbers are test data only.

- Endpoint (streamable HTTP, no key needed): `https://muteware.com/mcp`
- Name in the official MCP registry: `com.muteware/finance-tools`
- Version: 1.1.0
- More: https://muteware.com/developers/mcp/

## Tools

| Tool | What it does | Details |
|---|---|---|
| `validate_iban` | Check an IBAN | Checks whether an IBAN is well formed: known country, the right length for that country and correct check digits (ISO 13616, modulo 97). Works for every country in the IBAN registry. Spaces are ignored. It does not tell whether the account exists or who owns it. |
| `calculate_iban` | Calculate an IBAN | Builds the IBAN from a national bank code and account number and calculates the check digits, including the national ones (Spain, France, Italy) and a test of the national ones where the account number carries them (Belgium, Portugal, Norway). Countries: DE, AT, CH, NL, BE, ES, FR, IT, GB, IE, PT, LU, GR, DK, PL, NO, SE, FI, CZ, SK, SI, HU, RO, BG, HR, EE, LV, LT, MT, CY, IS, LI. For GB and IE the bank code is the four letter bank code followed by the six digit sort code; for ES, FR, IT, PT, GR and PL it is bank code and branch code together. The result is arithmetic only: it does not prove that the account exists. |
| `iban_parts` | Split an IBAN into its parts | Splits one IBAN into its parts: country, check digits, the national number (BBAN) and, for DE, AT, CH, NL, BE, ES, FR, IT, GB, IE, PT, LU, GR, DK, PL, NO, SE, FI, CZ, SK, SI, HU, RO, BG, HR, EE, LV, LT, MT, CY, IS, LI, the bank code, branch code, account number and national check digits. For other countries only the country, check digits and BBAN are returned (known_layout is false). Use it when you need the bank code or account number out of an IBAN you already have, for example to match a bank statement or fill a national form. Use validate_iban when the only question is whether the IBAN is correct, and calculate_iban for the opposite direction, building an IBAN from a bank code and account number. An IBAN that fails the check is not split: the answer is valid false with a reason and a message, and no parts. Read only, nothing is stored, and it does not tell whether the account exists or who owns it. |
| `check_vat_number` | Check a VAT number in VIES | Looks up an EU VAT number (and XI numbers of Northern Ireland) in VIES, the VAT Information Exchange System of the European Commission, and returns whether it is registered at this moment, with the name and address when the member state shares them. For a GB number, which is not in VIES, the check digits are tested and registry_checked is false unless the UK register could be asked. The answer is what VIES said at the time of asking; it is not the official consultation number that VIES gives a registered requester. At most 30 checks per ten minutes. |
| `calculate_vat` | Calculate VAT | Adds VAT to a net amount or takes it out of a gross amount, in whole cents with a half rounded up, without floating point errors. Give the rate yourself (for example 21, 19 or 5.5); the tool does not look up the rate of a country. |
| `check_spanish_nif` | Check a Spanish NIF, DNI or NIE | Tests the control character of a Spanish DNI (eight digits and a letter), an NIE (X, Y or Z, seven digits and a letter) or the NIF of an entity (a letter, seven digits and a control digit or letter). When the control character is left out it is worked out. ES in front is accepted. For numbers that start with K, L or M only the form is recognised. It does not tell whether the number was ever issued. |
| `generate_test_iban` | Make test IBANs | Makes random IBANs that pass every check (length, national check digits, IBAN check digits) for testing forms and software. Countries: DE, AT, CH, NL, BE, ES, FR, IT, GB, IE, PT, LU, GR, DK, PL, NO, SE, FI, CZ, SK, SI, HU, RO, BG, HR, EE, LV, LT, MT, CY, IS, LI. Give a two letter country to get IBANs of that country, or leave it out for a random country per IBAN, and ask for 1 to 20 at a time. Use it when you need sample data; use validate_iban to check an IBAN you were given and calculate_iban to build the IBAN of a real bank code and account number. A country outside the list returns ok false with a reason and a message and no numbers. Nothing is stored and no real account is looked up. These are made up numbers: by chance one can equal an existing account, so never send money to them and never present them as a real account. |
| `generate_test_bsn` | Make Dutch test BSNs | Makes random nine digit numbers that pass the 11 test of the Dutch citizen service number (BSN), for testing forms and software. These are made up numbers: by chance one can equal the BSN of a real person, so use them only as test data. |
| `check_e_invoice` | Check an e-invoice | Reads the XML of an electronic invoice (UBL as used by Peppol BIS and XRechnung, or CII as used by XRechnung, ZUGFeRD and Factur-X) and tests it: the main fields are present, the lines add up to the totals, net plus VAT is gross, the VAT per rate adds up and follows from base and percentage, the amount to pay is right and the IBAN of the payment has correct check digits. Every test comes back with a sentence in plain words. It is not a validation against the XML schema or the Schematron rules of EN 16931, Peppol or XRechnung. Give the XML text itself, not a PDF. |
| `read_e_invoice` | Read an e-invoice | Turns the XML of an electronic invoice (UBL or CII: Peppol BIS, XRechnung, ZUGFeRD, Factur-X) into plain fields: number, dates, currency, seller and buyer with VAT numbers and addresses, every line with quantity, price and VAT rate, the VAT per rate, the totals and the payment details. Use it to book or summarise an invoice from its exact values instead of reading the XML by eye. Give the XML text itself, not a PDF. |

## Things to ask

- Is DE89 3704 0044 0532 0130 00 a valid IBAN?
- Calculate the IBAN for German bank code 37040044 and account 532013000.
- Is the VAT number on this invoice registered in VIES right now?
- What is 21 percent VAT on 1,250 euro, and the amount without VAT if 1,250 includes it?

## Connect

See [the examples](../examples/) for Claude, Claude Code, Cursor and VS Code. The short form for Claude Code:

```
claude mcp add --transport http muteware-finance-tools https://muteware.com/mcp
```
