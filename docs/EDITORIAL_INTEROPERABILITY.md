# Consonance editorial interoperability — proposed implementation contract

Status: design specification; not evidence of runtime integration or authorization. Preserve legacy source records, original article masters, attribution, URLs, RSS and service intake.

## Ownership
- Book of Knowledge: source discovery, search, knowledge relationships and question context. Do not duplicate the acquisition engine in the Review.
- Radient Review: public editorial investigation, evidence-backed synthesis, article revisions and reader discovery. No automatic publication of generated text.
- Consonance Intelligence: professional engagements, scope, commerce, delivery and consented feedback. Editorial conclusions remain independent of sales and paid placement.

## Shared contract
Pass references, not private datasets, between services: versioned subject_id, report_id, evidence_id, public canonical_url, source lineage, retrieval time, source license/access classification, claim status, uncertainty and revision. Separate verified source material, analysis and hypotheses. All privileged calls use authenticated service identity, least privilege, replay protection, bounded budgets and audit receipts; no credentials or raw private prompts in public URLs. Use allowlisted, short-lived opaque handoff IDs only when needed. Public links must be verified and remain useful without authentication. No fabricated activity or invisible tracking.

## Reader journeys
1. Knowledge search -> related qualified Review articles -> original public source records and opposing evidence -> new related search. Carry only public topic or report identifiers by default.
2. Review article -> explore the evidence -> timeline, claim-level sources, contradiction register, revision history and related reports. Where material is not available, state the limitation.
3. Review article -> relevant corporate service or commissioned research intake -> user explicitly supplies scope. No private reader profile transferred. Corporate case studies -> relevant published article, with client authorization and redaction.
4. Knowledge discovery and service outcomes -> editorial candidate queue, only consented and publishable evidence. No paid rankings or sponsored conclusions.

## Editorial pipeline
Candidate intake -> Rowan coordination -> Knowledge Router source retrieval -> ICE standard/combination/adaptive passes -> Catalyst research-gap discovery -> Refract alternative perspectives and bidirectional relationships -> Memory/Predictive Recall and Temporal Intelligence -> Jocord authenticity checks where supported -> Dissonance counterarguments -> LEME readability -> Infinite Guardian qualification -> authorized human editorial release -> revision/retraction tracking.

Require receipts for each actual tool execution; an unavailable capability is explicitly marked not run. Keep unsupported claims on HOLD, preserve dissent, source provenance, uncertainty, and correction history. Public publication cannot rely on tool names alone as evidence.

## Routing and rollout
Corporate public host: https://www.consonanceintelligence.com/ (host observed). Review canonical route from existing HTML: https://www.consonanceintelligence.com/radient-review/ (public retrieval unverified in this session); existing Pages deployment is radient-review-next.pages.dev. Knowledge Worker name the-book-of-knowledge, subdomain enabled per Cloudflare; https://the-book-of-knowledge.ericjfinkley.workers.dev/ is a candidate endpoint only, public access unverified. Do not ship a public link until route and access qualification. Preserve historical .info reference role; do not redirect it without dependency verification.

## Release gates
- Confirm three canonical public URLs, redirects, deep links, mobile layouts and accessible navigation.
- Verify archive count against source and preserve existing article links.
- Verify all service endpoints and contracts against actual infrastructure; no duplicate engine deployment.
- Run positive, missing evidence, contradictory evidence, injection, private source, expired handoff, unauthorized publication, source license and correction tests.
- Verify each public cross-site link, no private data transferred, and no broken service intake or payment routes.
- Publish only after build, route, Guardian and authorized editorial qualification; retain rollback.
