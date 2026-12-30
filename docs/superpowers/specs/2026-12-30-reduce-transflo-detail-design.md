# Reduce Transflo detail, and refresh the summary for TravelAgent (short design)

Status: awaiting approval. Nothing in the site or CV has been changed.

## Intent
The owner is not comfortable publishing internal details of the Transflo platform (feels like it may breach
confidentiality). Keep the career story and the measured outcomes; remove internal architecture, customer and
infrastructure counts, and feature-level mechanics. Also refresh the summary now that TravelAgent is on the page.
Not legal advice: the owner should check their employment agreement if unsure.

## Rule used to decide what stays
Stays: employer name, role, dates, the public product category ("SaaS for trucking logistics"), the tech stack as a
list of skills, "multi-tenant AWS platform" as a generic phrase, years of experience, and outcome numbers that
describe the owner's own result (10x faster, 5 s to 500 ms).
Goes: the architecture diagram, customer and infrastructure counts, team size, volume of
migrated documents, names of internal features, how internal mechanisms work, incident details.

## Approaches considered
- A. Remove only the diagram and counts. Feature-level detail stays. Rejected: still exposes how internals work.
- B. Also rewrite cards and bullets as outcomes, and decouple the public SSE project from Transflo. Chosen by owner.
- C. Role, stack and a general summary only. Safest, but loses the strongest evidence.

## Changes (B)
Website (`index.html`):
1. Delete the "How the Transflo platform fits together" fold and its now-unused CSS/JS.
2. Experience note: "The Transflo code is private. I am happy to talk about my work there at a high level in an interview."
3. The impact card that showed customer and infrastructure counts becomes "94% / fields extracted from clean
   PDFs (FreightRAG)". "10x" note becomes "A key query, 5 s to 500 ms".
4. Transflo summary: "Core engineer on a multi-tenant AWS platform for trucking-logistics SaaS; owned real-time edit
   protection, a shared Angular component library and tenant-safe caching; mentors new developers."
5. Transflo bullets rewritten as outcomes: legacy document-store migration (no volumes, no storage design);
   real-time edit protection (no internal mechanics); shared Angular grid components; load-testing found a slow
   path before customers did, fixed 10x; delivery with automated test-gated pipelines. Remove the incident item,
   messaging and queue detail, and team-size and seniority details.
6. Selected work: rewrite the three Transflo cards (editing safety, a key query, caching) as general
   problem, approach, result with no internal naming. The PostScanMail and FreightRAG cards stay.
7. SSE record locking row and the Projects note: describe it as my own take on stopping two people editing the same
   record; drop "the pattern I own at Transflo" and "rebuild of its pattern".
8. About paragraph, meta description, og:description, JSON-LD: remove the customer count and "I own ... end to end"
   specifics; keep "multi-tenant AWS platform".
9. TravelAgent refresh: one About sentence for TravelAgent (Java and Python, names never reach the model); move
   Spring Boot out of "Also worked with" into the "built with" skills; keep Applied AI group as is.

CV (`cv/Michel_Abdelmalek_CV.tex`): same removals and rewrites in Summary and Transflo bullets; add a TravelAgent
entry next to FreightRAG; SSE project line loses "Public rebuild".

## Constraints and limits
- Already-published versions stay in git history, any public copy of the repo, search caches and archives.
  Editing the site stops new exposure; it does not erase the past. Rewriting git history is a separate, destructive
  step and is not part of this change.
- The downloadable PDF (`assets/Michel_Abdelmalek_CV_public.pdf`) is built from the .tex. It must be rebuilt, or it
  keeps the old text. Needs a LaTeX toolchain; if none is installed I will say so and leave the PDF for the owner.

## Left to the builder
Exact wording within the rules above (mark it as a draft for the owner to read), removing orphaned CSS/JS, checking
desktop and mobile, grep for leftover counts and infrastructure terms.
