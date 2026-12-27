# APA 7 for Engineering & Technology Sources

Italics are shown with *asterisks*. Replace placeholders with data from the real record - never from memory. Pull metadata from the publisher page, Crossref, DBLP or the arXiv listing.

## Contents
- General rules
- Reference formats
- In-text citation rules
- Common mistakes
- Pre-delivery checklist

## General rules

- Reference list: titled **References**, alphabetical by first author's surname, hanging indent, double-spaced in formal documents.
- Authors: `Surname, A. A.` List up to 20 authors. For 21 or more: first 19, then `. . .`, then the final author.
- Date: `(Year).` Use `(n.d.)` if none. Web pages and news: `(Year, Month Day).`
- **Article/paper titles**: sentence case (capitalise first word, first word after a colon, proper nouns, acronyms). No italics, no quotes.
- **Journal and proceedings names**: Title Case, in italics. Volume number in italics; issue in parentheses, not italic.
- **DOI**: format as `https://doi.org/10.xxxx/xxxxx`. No "doi:" prefix, no "Retrieved from". Prefer the DOI over a URL when both exist.
- Article numbers (common in MDPI, Elsevier, IEEE Access): write the article number where page range would be, e.g. `Article 123456.` or just `123456.` after the volume/issue.
- Do not include the publisher location. Do not include the database name for journal articles.
- Use an en dash for page ranges (e.g., 112–125) in the final output.

## Reference formats

**Journal article**
Author, A. A., Author, B. B., & Author, C. C. (Year). Title of article in sentence case. *Journal Title in Title Case*, *volume*(issue), pages. https://doi.org/xxxx

**Conference paper (published proceedings)**
Author, A. A., & Author, B. B. (Year). Title of paper in sentence case. In *Proceedings of the Full Name of the Conference* (pp. xx-xx). Publisher. https://doi.org/xxxx

With editors: ... In E. E. Editor (Ed.), *Title of proceedings* (pp. xx-xx). Publisher. https://doi.org/xxxx
Conference papers without page numbers (common for ML venues): omit `(pp. ...)`.

**Preprint (arXiv, SSRN, TechRxiv, etc.)**
Author, A. A., & Author, B. B. (Year). *Title of preprint in sentence case* [Preprint]. arXiv. https://arxiv.org/abs/xxxx.xxxxx
If a peer-reviewed version exists, cite the published version instead. Flag preprints in the prose ("in a preprint, ...").

**Book**
Author, A. A. (Year). *Title of book in sentence case* (Edition number ed.). Publisher. https://doi.org/xxxx
Edited chapter: Author, A. A. (Year). Chapter title. In E. Editor (Ed.), *Book title* (pp. xx-xx). Publisher.

**Standard (IEEE, ISO, IEC, ASTM, NIST)**
Organisation Name. (Year). *Title of standard in sentence case* (Standard No. Number). Publisher (omit if same as author). URL or DOI
Example pattern: International Organization for Standardization. (Year). *Title* (ISO Standard No. 00000:Year). URL
NIST special publications: Author/NIST. (Year). *Title* (NIST Special Publication 800-xx). U.S. Department of Commerce. https://doi.org/xxxx

**RFC / IETF documents**
Author, A. A., & Author, B. B. (Year). *Title of RFC* (RFC 0000). Internet Engineering Task Force. https://www.rfc-editor.org/info/rfc0000

**Patent**
Inventor, A. A. (Year). *Title of patent* (U.S. Patent No. 0,000,000). U.S. Patent and Trademark Office. URL

**Technical / government / company report**
Organisation or Author. (Year). *Title of report in sentence case* (Report No. xxx). Publisher. URL
Mark vendor documents honestly in the prose (e.g., "a manufacturer's report").

**Dissertation / thesis**
Author, A. A. (Year). *Title of dissertation in sentence case* [Doctoral dissertation, University Name]. Repository or Database Name. URL

**Software / library / repository**
Author or Organisation. (Year). *Title of software* (Version x.y.z) [Computer software]. Publisher or Host. URL
For a research code repository, cite the release or DOI (e.g., Zenodo) rather than a moving branch.

**Dataset**
Author or Organisation. (Year). *Title of dataset* (Version x) [Data set]. Publisher/Repository. https://doi.org/xxxx

**Web page / documentation**
Author or Organisation. (Year, Month Day). *Title of page*. Site Name. URL
Use only for documentation, official guidance or reports of record - not as evidence for research claims that scholarly work could support. Add a retrieval date only if the page is designed to change over time: `Retrieved Month Day, Year, from URL`.

**Large language model output** (if the user insists on citing it)
OpenAI/Anthropic/etc. (Year). *Model name* (Version) [Large language model]. URL
Never cite an AI model as the source of a factual claim; find and cite the underlying source.

## In-text citation rules

| Situation | Parenthetical | Narrative |
|---|---|---|
| One author | (Smith, 2021) | Smith (2021) |
| Two authors | (Smith & Lee, 2021) | Smith and Lee (2021) |
| Three or more | (Smith et al., 2021) | Smith et al. (2021) |
| Group author, first use | (International Organization for Standardization [ISO], 2018) | International Organization for Standardization (ISO, 2018) |
| Group author, later | (ISO, 2018) | ISO (2018) |
| Multiple sources | (Lee, 2019; Smith et al., 2021) - alphabetical, semicolons | |
| Same author and year | (Smith, 2021a, 2021b) - letters assigned in reference list order | |
| Direct quote | (Smith, 2021, p. 14) or (Smith, 2021, para. 3) | |
| Secondary source (avoid) | (Lee, 2015, as cited in Smith, 2021) - only if original is unobtainable | |
| No date | (Smith, n.d.) | |

- Place the citation before the period of the sentence: "... improves throughput (Smith et al., 2021)."
- Do not write "et al." for two-author works. Do not use "ibid." or "op. cit."
- Do not cite sources in text that are absent from the reference list, or the reverse.

## Common mistakes to avoid

1. Title Case on article titles (should be sentence case).
2. Italicising the article title instead of the journal name and volume.
3. Missing or malformed DOIs; "doi:" prefix; DOIs for items that don't have one.
4. Listing "et al." in the reference list (list authors, up to 20).
5. Citing the preprint when a published version exists.
6. Wrong year (online-first vs. issue year): use the year of the version you cite, consistent with the record.
7. Mixing citation styles in one document (e.g., numeric [1] with APA).
8. Citing Wikipedia, blog posts or vendor pages for claims scholarly literature can support.
9. Reconstructing a reference from memory. Always confirm against the record.

## Pre-delivery checklist

- [ ] Every reference confirmed against a real record (authors, year, title, venue, volume/issue/pages, DOI).
- [ ] Alphabetical order; hanging indent where the medium allows.
- [ ] In-text citations map one-to-one with the reference list.
- [ ] Preprints, grey literature and vendor material are labelled as such in the prose.
- [ ] Unverified items carry a tag.
