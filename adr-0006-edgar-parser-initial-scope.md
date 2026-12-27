# ADR-0006: edgar-parser Initial Scope
 
## Status
Accepted.
 
## Context
A Form 4 holds more than one kind of data:
- the issuer
- one or more reporting owners and their relationship to the issuer
- a non-derivative table, with transactions and holdings
- a derivative table (options, warrants, convertibles)
- footnotes, which often explain or replace values such as price
 
Amendments arrive as form type 4/A. Parsing all of this at once would
slow down getting the pipeline working end to end, so the parser starts
with a narrow slice. The design still has to leave room to add the rest
without restructuring.
 
`edgar-fetcher` matches form type `"4"` exactly, so 4/A filings don't
reach the parser today.
 
## Decision
**In scope:**
- Form type `"4"` only.
- Issuer: CIK, name, trading symbol.
- All reporting owners, as a list: CIK, name, and relationship flags
  (director, officer with title, 10% owner, other).
- Period of report.
- Non-derivative transactions: security title, transaction date,
  transaction code, shares, price per share, acquired/disposed code,
  shares owned after the transaction, and direct/indirect ownership.
 
**Out of scope for now:**
- Non-derivative holdings (positions reported without a transaction).
- The derivative table.
- Footnotes. Footnote references are ignored.
- Any special handling for 4/A, and all other form types.
 
**Data handling:**
- Shares and prices are `Decimal`, never float. Price is optional,
  because filers often leave it blank and explain it in a footnote.
- Issuer and owner CIKs come from the XML. The envelope's `cik` is
  whichever daily index row the fetcher matched, which may be the issuer
  or a reporting owner, so it is kept only as source metadata.
- A Form 4 with no non-derivative transactions (for example, one that
  only reports derivatives) is still a valid result: the filing is stored
  with an empty transaction list.
- Unsupported form types and XML the parser can't handle return 422
  (ADR-0004).
- XML is parsed with the standard library's `xml.etree.ElementTree`. Form
  4 XML is small and has no namespaces, so lxml isn't needed.
 
**Extension points:**
- A `FilingParser` protocol with one method, `parse(envelope)`, returning
  a parsed filing.
- A registry that maps form type to parser, starting as `{"4":
  Form4Parser()}`. Supporting 4/A or a new form type means adding a
  registry entry.
- `Form4Parser` is built from one function per section (issuer, owners,
  non-derivative transactions). Derivatives and footnotes are added as new
  section functions plus new fields on the output model.
- A plain `process_filing()` function picks the parser and hands the
  result to the store, with no knowledge of HTTP (ADR-0001).
 
## Consequences
- Parsed data is incomplete. Filings that only report derivatives, such
  as option grants, produce no transactions yet.
- Price explanations in footnotes are lost until footnotes are parsed.
- Raw XML is retained (ADR-0005), so widening the scope means re-parsing
  stored filings, not re-fetching them from SEC.
- When 4/A support is added, amendments will be stored as separate
  filings, not linked to the originals they amend, so totals across
  filings could double-count until linking is designed.
 
## Revisit if
- Derivative transactions or footnotes are needed for the insights the
  project is built to produce.
- `edgar-fetcher` starts sending 4/A or other form types.
