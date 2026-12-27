# Finding and Vetting Sources (Engineering & Tech)

## Contents
- Where to search
- Search tactics
- Ranking source quality
- Predatory and low-quality outlets
- Preprints and grey literature
- Red flags
- Credibility quick-judgement template

## Where to search

| Need | Go to |
|---|---|
| Broad discovery, "cited by" | Google Scholar, Semantic Scholar, OpenAlex |
| Electrical, electronics, communications, power, controls | IEEE Xplore |
| Computing, HCI, systems, algorithms | ACM Digital Library, DBLP (venue-level browsing) |
| AI/ML, CS, physics, math preprints | arXiv (check for a published version), OpenReview, ACL Anthology (NLP), PMLR / NeurIPS / CVF open-access proceedings |
| Mechanical, civil, chemical, materials, energy | ScienceDirect, SpringerLink, Wiley, ASME, ASCE Library, ACS, RSC, Taylor & Francis |
| Standards and specifications | IEEE SA, ISO, IEC, ASTM, NIST, IETF RFC Editor, 3GPP, W3C |
| Patents | Google Patents, Espacenet, USPTO, WIPO |
| Security | USENIX, IEEE S&P, ACM CCS, NDSS, NIST/NVD, MITRE ATT&CK |
| Theses | Institutional repositories, ProQuest, EThOS, OATD |
| Verify DOIs, metadata, retractions | Crossref, DOI resolver, Retraction Watch database |
| Find a free legal copy | Unpaywall, CORE, author's repository page, arXiv |

Treat paywalled content honestly: if you could only read the abstract, say so.

## Search tactics

- **Concept grid**: list 2-4 concepts, 3-6 synonyms each; combine with AND across concepts, OR within. Add the application domain.
- **Quoted phrases and field operators** help in Google Scholar ("intitle:", date ranges).
- **Survey-first**: search "survey", "review", "systematic literature review", "state of the art", "taxonomy" with the topic to find maps of the field and reference lists to mine.
- **Snowballing**: backward (references of a strong paper) and forward ("cited by" for newer work). Two rounds usually saturate a niche topic.
- **Venue browsing**: for a computing topic, scan recent proceedings of the 2-3 top venues in the sub-area.
- **Counter-evidence queries**: "limitations", "pitfalls", "comparison", "reproducibility", "negative results", "critique".
- **Recency**: use the current date when filtering; fast fields need the last few years visible.
- If nothing relevant turns up, change vocabulary before concluding a gap exists.

## Ranking source quality (strongest to weakest, as a rule of thumb)

1. Standards and codes from recognised bodies (for normative and engineering-practice claims).
2. Systematic reviews / meta-analyses / rigorous surveys in reputable journals.
3. Peer-reviewed journal articles in well-regarded journals (society transactions - IEEE/ACM/ASME/ASCE; major publisher flagship titles; SJR/JCR Q1-Q2 where applicable).
4. Peer-reviewed papers at top conferences. In computer science, flagship conferences often outrank mid-tier journals; use venue rankings such as CORE or CCF as a signal, not a verdict.
5. Peer-reviewed lower-tier journals and workshops (usable with hedging; check methodology).
6. Doctoral theses and technical reports from reputable institutions.
7. Preprints (arXiv, SSRN, TechRxiv) - often the newest work, not yet vetted.
8. Grey literature: company white papers, product documentation, conference talks, industry reports, blogs - acceptable for practice, products and very recent developments, with explicit labelling.

Strong-source signals: clear methodology, reproducible setup, named datasets/benchmarks, realistic baselines, ablations or error analysis, discussion of limitations, released code/data, independent confirmation.

## Predatory and low-quality outlets

Check before citing an unfamiliar journal or publisher:
- Is it indexed in DOAJ (open access), Scopus, Web of Science, DBLP (CS) or listed by a learned society?
- Does it have a transparent editorial board, peer-review policy, and realistic review timelines? (Two-week "peer review" is a flag.)
- Does the publisher aggressively solicit submissions, copy big-journal names, or have broad, incoherent scope?
- Run the Think. Check. Submit. checklist if unsure.
Note: large open-access publishers (e.g., MDPI, Frontiers, IEEE Access, Scientific Reports) publish both strong and weak work; judge the individual journal, special issue and paper, and don't dismiss or accept wholesale.

## Preprints and grey literature

- Check whether a peer-reviewed version has since appeared (Google Scholar "all versions", Semantic Scholar, publisher site) and cite that instead.
- If citing a preprint, say so in the prose and hedge the claim.
- Vendor benchmarks (speed, accuracy, energy, cost) are marketing until independently reproduced; cite them as "the vendor reports ...".
- Use grey literature for what it's best at: current practice, tooling, deployment experience, and standards-in-progress.

## Red flags

- Reference you cannot find in any index, or whose DOI resolves to something different.
- Author list, year or venue that doesn't match across sources.
- Abstract promises that the body doesn't deliver; unrealistically large improvements without ablation.
- Self-citation-heavy evidence for a central claim.
- A statistic with no traceable primary source (the "widely cited number" problem). Trace it to origin or drop it.
- Retracted or corrected paper still being cited.

## Credibility quick-judgement template

When the user asks "is this source good?", answer in this shape:
- **What it is**: type, venue, year, authors' affiliation.
- **Strengths**: 1-2 concrete points.
- **Concerns**: 1-2 concrete points (method, independence, venue, age).
- **Verdict and how to use it**: cite as primary evidence / cite with hedging / use for background only / avoid, and a stronger alternative if you found one.
