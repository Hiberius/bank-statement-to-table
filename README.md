<p><a href="#install"><picture><source media="(prefers-reduced-motion: reduce) and (max-width: 767px)" srcset=".github/cover-still-phone.webp"><source media="(prefers-reduced-motion: reduce)" srcset=".github/cover-still.webp"><source media="(max-width: 767px)" srcset=".github/cover-phone.webp"><img src=".github/cover.webp" width="100%" alt="Bank PDF in, table out. A paper bank statement on the left becomes a spreadsheet on the right, and the final balance matches: 2,103.11."></picture></a></p>

# Bank statement PDF to CSV, checked against the balance

Your AI agent reads the PDF from the bank and writes a table you can open in Excel. Then it adds up every movement and compares the result with the balance on the statement, so you know nothing is missing. The script runs on your computer and sends nothing anywhere.

<p><picture><source media="(max-width: 767px)" srcset=".github/steps-phone.webp"><img src=".github/steps.webp" width="100%" alt="Three steps: Give it the PDF from the bank. Every transaction becomes a table row. The balance proves that nothing is missing."></picture></p>

```bash
npx skills add Hiberius/bank-statement-to-table
```

Works with Claude Code, Claude Desktop, Codex, Cursor and any agent that reads a `SKILL.md`. Python 3.8 or later, no Python packages to install (`pdftotext` reads the PDF), no network calls, 49 tests, MIT.

## How you know the table is right

Every running balance equals the previous balance plus the movement. So a parse either reproduces the chain from the
opening balance to the closing balance, or it is wrong and you know it before you use it.

```
balance[i] == balance[i-1] + amount[i]      every row
opening + sum(amounts) == closing           the whole statement
```

**Never hand over a table that has not passed both.**

## What it does

| Command | What you get |
|---|---|
| `detect` | Date order and decimal separator for this document, and whether there is a text layer at all |
| `parse` | Transactions with date, value date, description, amount and balance, from `pdftotext -layout` output |
| `verify` | The chain row by row and the totals for the file, with the difference explained on the row it names |

## How it works inside

<p><picture><source media="(max-width: 767px)" srcset=".github/how-phone.webp"><img src=".github/how.webp" width="100%" alt="Two decisions per document, then a proof per row: statement pdf, detect, layout text, classify lines, transactions, verify, verified, or the row"></picture></p>

## The proof

```bash
cp templates/statement.example.txt statement.txt   # yours: pdftotext -layout statement.pdf statement.txt
python3 scripts/statement.py parse  statement.txt --out rows.csv
python3 scripts/statement.py verify rows.csv --opening 1240.55 --closing 2103.11
```

```
rows                7 (7 carry a balance)
chain checks        6
chain breaks        0
sum of movements    862.56
opening + movements 2103.11
stated closing      2103.11
difference          0.00

VERIFIED: the parse reproduces the statement exactly.
```

Read -82.40 as -8.24 and:

```
NOT VERIFIED: the parse does not reproduce the statement.

  break at row 1, 2026-06-03  PAGAMENTO POS SUPERMERCATO
    2740.55 -8.24 should give 2732.31, the statement says 2658.15 (off by -74.16)
```

## Two decisions made once, never per row

`01/06` is ambiguous and no cleverness resolves a single row: if any date in the file has
a first component above 12, the whole document is day-first. Deciding per row silently
swaps January and October.

`1.234,56` and `1,234.56` are the same number from two different worlds. Deciding per
value turns `1.234` into 1234 on one row and 1.234 on the next, and the totals then miss
by three orders of magnitude.

```bash
python3 scripts/statement.py detect statement.txt
```
```
date order             day-first (dd/mm)
decimal separator      comma (1.234,56)
```

## It handles what real statements do

- **Multi-line descriptions.** A line with a date and an amount starts a transaction; a
  line with neither continues the previous one. Nothing else is a row.
- **Page breaks, repeated column headers, carried-forward lines, opening and closing
  balance lines.** All skipped, and counted so you can see they were.
- **Every negative convention**: `-82,40`, `82,40-`, `(82,40)`, `82.40 DR`.
- **Value date separate from booking date**, kept, because you cannot recover it later.
- **Scans.** `detect` tells you there is no text layer instead of returning an empty table.

## Where your statement goes

The script makes no network calls and has no telemetry. A statement carries the account
holder, the IBAN, the balance and every shop you pay, so know this too: if you let a cloud
agent read the file, that text goes to the agent's provider, like anything else you show it.
Run the three commands yourself and it goes nowhere.

## Install

One skill:

```bash
npx skills add Hiberius/bank-statement-to-table
```

Or all ten, from inside Claude Code:

```
/plugin marketplace add Hiberius/hiberius-skills
```

## Documentation

- [`SKILL.md`](SKILL.md): the skill itself, what the agent reads
- [`references/extraction.md`](references/extraction.md): text layer against scan, why -layout, column clustering, year boundaries, Italian vocabulary
- [`references/verification.md`](references/verification.md): the two checks, difference signatures, tolerance, what to record, privacy

## Related skills

- **[invisible-text-forensics](https://github.com/Hiberius/invisible-text-forensics)**: the other skill built on proving a document is what it looks like
- **[lead-delivery-reconciliation](https://github.com/Hiberius/lead-delivery-reconciliation)**: the same discipline applied to money owed rather than money moved
- **[always-on-agent](https://github.com/Hiberius/always-on-agent)**: handling private documents on your own machine

## Who makes this

[Generation L](https://generationl.agency/?utm_source=github&utm_campaign=bank-statement-to-table) is a lead generation agency in València, run by Christian Calabrò, in design and marketing since 2009. We draw the ads, build the pages and write the code. We write software for the boring parts of a business too.

**[Get a proposal](https://generationl.agency/get-a-proposal?utm_source=github&utm_campaign=bank-statement-to-table)** or write to [christian@generationl.agency](mailto:christian@generationl.agency). Christian answers.

## Contributing

Issues and pull requests are welcome.

## License

MIT.
