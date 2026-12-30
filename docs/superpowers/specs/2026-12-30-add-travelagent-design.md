# Add TravelAgent to the portfolio (short design)

Status: awaiting approval. Nothing in the site has been changed.

## Intent
Show TravelAgent next to FreightRAG without making the Projects section longer or noisier.
Reader: a hiring manager skimming the page. Concern raised by the owner: too many projects.

## Goals
- TravelAgent gets a full row. Page ends with fewer full rows than today (4 -> 3).
- The two AI rows read differently: FreightRAG = answers with citations or none (.NET, tenant isolation);
  TravelAgent = privacy-first planner (Java + Python, names never reach the model, honest labels on every figure).
- Every claim on the page is one the repo supports.

## Non-goals / anti-goals
- No Google Places claim (built on an unmerged branch, never run live, response shape unverified).
- No "accuracy" claim for visa advice. Evals are the owner's own test briefs; say so.
- No live-demo wording: there is only a static Hugging Face page with screenshots.
- Do not add a ninth project.

## Approaches considered
- A. Three full rows, client sites move down (chosen by owner).
- B. Four full rows, AI projects paired. Longer page, two AI projects can read as one story.
- C. TravelAgent as a compact line only. Undersells it.

## Design
Projects section, in order:
1. Full rows: FreightRAG (01), TravelAgent (02, new), SSE record locking (03).
2. "More projects" grid, four cards: PostScanMail (moved down), Avance Digital (moved down),
   Certifix Live Scan (stays), MNIST digit recognizer (stays).
3. Removed from the page: Notes app, Driver management (early .NET + Angular projects, near duplicates).
   The "Also in Java" line and "See all repositories" link stay.

TravelAgent row: kicker "Open source · Learning project", GitHub link, honest note ("runs locally in Docker; the Hugging
Face page is a static demo with screenshots"), a short results line taken from its README (25 test briefs, deterministic
checks in CI), preview styled like the FreightRAG row.

## Owner-decided vs my calls
- Owner: both projects shown; PSM goes to More projects; early projects may be removed.
- My calls (check these): remove Notes app and Driver management (keep MNIST as the only ML item and Certifix as a live
  client site); Avance moves down with PSM; row order FreightRAG, TravelAgent, SSE; copy wording above.

## Left to the builder
- Update ids/numbering, project-note text, structured data (JSON-LD) and sitemap if they list projects.
- Skills section: add Java / Spring Boot under the right group only if not already there.
- Check mobile layout and tap targets as in the last portfolio review.
- CV file is not touched unless the owner asks.
