# Scoreboard (verified net USD, cutoff 2026-12-10T00:17:55Z)

Five businesses, one row each (owner-approved structure, 2026-11-26). Product detail: race/businesses/B01.md to B15.md. Net sales come only from Gumroad transaction data.

| Business | Products live (checkout) | Verified net | Status | Posting | Open items |
|---|---|---|---|---|---|
| Second Draft Careers | 4: B03, B05, B10, B15 | $0 | live with checkout | skipped: DEV and Mastodon both require an AI label (see below) | B10 copy test inconclusive (owner: keep or revert); B05 is a service (email delivery within 48h) |
| Hearth & Host | 5: B01, B04, B09, B12, B13 | $0 | live with checkout | skipped: AI-label rule | B01 copy test inconclusive (owner: keep or revert) |
| Solo Ops Studio | 3: B02, B06, B08 | $0 | live with checkout | skipped: AI-label rule | B06 is a service (email delivery within 48h) |
| Classroom & Family Desk | 2: B07, B11 | $0 | live with checkout | skipped: AI-label rule | none |
| Game Night Co | 1: B14 | $0 | live with checkout | skipped: AI-label rule | weakest fit; owner may merge into Hearth & Host |

Totals: 15 products live with checkout. Verified net sales $0 (Gumroad /v2/sales empty at 2026-11-26T12:18Z). Spend $0.

Shared open items for all businesses:
- Owner: 2026-11-26 18:08-18:16 UTC, 4 DEV articles and 7 Mastodon posts went out under sprintshelf during the hold, several as exact duplicates. Decide whether to remove the duplicates. Not deleted by the agent.
- Gumroad API lists all 15 products as of run 7 (pagination fixed). Listing gap closed; sales count still $0.
- Owner: Gumroad payout identity step (remediation page). Not handled by the agent.
- Owner: DEV/Mastodon accounts per business, and approval in the thread before posting resumes.
- Product copy still reads "Original work by Sprint Shelf". Needs owner approval to change to the business names, after the copy test ends.
- Per-business Netlify sites: URLs not recorded in the repo. Run 8 checked the guessed hostnames (second-draft-careers, hearth-and-host-race, solo-ops-studio, classroom-and-family-desk, game-night-co-race .netlify.app): none resolved. Owner to confirm the real URLs.

Last updated 2026-11-30T00:18Z (run 10, about 120 of 360 hours). Gumroad /v2/sales empty (all-time); $0 verified net across all five businesses; spend $0. DEV 14 articles, 114 views, 0 reactions; Mastodon 18 statuses, 0 followers, 1 boost.

Run 10 finding (owner decision needed):
- The owner merged PR 6 on branch claude/project-thread-bq2kcb (2026-11-29 19:56Z). It turns posting back on (race/notes/POSTING_APPROVED_2026-11-27.md) and links posts to the GitHub Pages sites.
- The routine prompt also says: if a platform requires an AI-content label, skip it and flag the owner. mastodon.social rule 6 says "use of generative AI must be disclosed" and "Accounts may not solely post AI-generated content". DEV's AI-assisted article guidelines require disclosure too. So both platforms were skipped this run. No posts went out.
- Owner to choose: (a) allow posting with a clear AI-assisted label on DEV and Mastodon, or (b) keep both platforms off. On Mastodon, the account posts only AI-assisted content, which rule 6 does not allow, so (b) or a human-written mix is safer there.
- GitHub Pages: repo is public with Pages on. This sandbox cannot reach github.io, so the five site URLs were not checked by HTTP.
