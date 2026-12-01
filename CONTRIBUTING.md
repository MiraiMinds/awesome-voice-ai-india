# Contribution guidelines

Thanks for helping keep this list accurate. Corrections are as welcome as additions.

## What belongs here

Resources for building voice AI or AI phone calls in India:

- voice agent platforms that serve Indian callers or Indian languages
- speech-to-text and text-to-speech models and APIs with Indian-language support
- Indian speech datasets and benchmarks
- telephony that voice agents in India can use, and provider docs that explain Indian calling rules
- open-source frameworks and building blocks, with notes on Indian-language support where the project documents it
- official regulations (government sources only, such as trai.gov.in, dot.gov.in, meity.gov.in, egazette.gov.in, pib.gov.in)
- price references that cite a source and a date for every figure
- guides and papers that teach something specific to Indian voice AI

Not accepted: listicles, affiliate pages, "top 10" posts, press releases about funding, and pages that only collect leads.

## How to add or change an entry

1. Open the link yourself and read it. Every link must load (HTTP 200 after redirects) and must not be a parked or placeholder page.
2. Write one line in this format, in alphabetical order within its section:

   ```
   - [Name](https://link) - What it is, in plain words, as the linked page states it.
   ```

3. Base the line on the linked page itself, not on what you know about the company. If a fact (a language count, a license) is only on another page, cite that page in VERIFY.md.
4. Keep it neutral. No "best", "leading", "fastest", "#1" or ranking words, and no prices. Prices change often; they belong in a sourced, dated price dataset, which you can link in [Pricing references](README.md#pricing-references).
5. For open-source code, models and datasets, name the license as the project states it. If the license tag and the card text disagree, say so.
6. Add the same entry to [data/entries.json](data/entries.json) with these fields: `name`, `url`, `category`, `one_line`, `languages` (ISO 639 codes the page names), `pricing_page_url` (or `null`), `open_source`, `license`, `see_also`, `verified_on` (YYYY-MM-DD).
7. Add a block to [VERIFY.md](VERIFY.md): the link, its HTTP status, the date you checked it, and the exact words on the page that support your line.

One entry per product. A company can appear in more than one section when it ships different things (for example a voice agent platform and a speech API).

## Affiliation

If you work for, own, or are paid by the company you are adding or editing, say so in the pull request. Vendors are welcome to add or correct their own entry under the same rules as everyone else. The list is maintained by Mirai Minds, which sells one of the listed platforms; its entries follow these rules too.

## Removals

Entries are removed when the link stops working, the page no longer supports the line, or a project stops being maintained (for example, no commits for well over a year). To request a removal or a correction, open an issue or a pull request with the evidence.

## License

By contributing, you agree to release your contribution under [CC0 1.0](LICENSE).
