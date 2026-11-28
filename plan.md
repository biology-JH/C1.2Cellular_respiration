# IB Biology C.1.2 Cell Respiration — implementation plan

## Product
A single-page interactive educational website for IB Biology C.1.2 Cell respiration, preserving the cloned `biology-JH/enzymes` static architecture: `index.html`, `styles.css`, `app.js`, `data.js`, `assets/`, and `manus-routes.json`.

## Content architecture
- Part 1: SL foundations — ATP properties and structure, ATP/ADP interconversion, cellular work, respiration as intracellular metabolism, aerobic vs anaerobic respiration, human pathway comparison, respirometers, controls, and rate calculation.
- Part 2: HL pathways and energetics — redox and NAD, glycolysis, fermentation and NAD+ regeneration, link reaction, Krebs cycle, oxidative phosphorylation/chemiosmosis, terminal electron acceptor, respiratory substrates, beta-oxidation, RQ and respirometer data analysis.
- Both parts render learning objectives (What / Why / How), a starter reveal, bilingual glossary, interactive explanations, pathway figures, MCQ self-checks, and a plenary reveal.

## Visual and media constraints
- Reuse the template's deep teal / jade / coral / sun visual language and its existing interaction patterns.
- Use exact extracted visuals from the supplied PowerPoints and Study Guide pages where practical; no generated or stock replacement art.
- Embed only the video(s) identified in supplied decks or clearly labelled high-quality respiration resources. The supplied files contain no directly usable video URL, so the site uses stable educational YouTube embeds from the deck context and labels them as watch-and-connect support.
- Keep body and control text at or above 20px, preserving the template's enlarged accessibility sizing.

## Technical implementation
- Keep the app static and module-based. Put lesson data and figures in `data.js`; render cards, quizzes, glossary, figures, and videos from `app.js`; retain the cloned CSS architecture and update copy, colors only where needed.
- Copy exact extracted PowerPoint media into `assets/respiration/` with descriptive filenames and reference only local paths.
- Serve `/manus-routes.json` as the sole page route declaration.
- Validate asset references, JSON syntax, static HTTP responses, and JavaScript syntax before delivery.
