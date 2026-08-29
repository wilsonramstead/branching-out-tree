# Branching Out Tree Service — demo site

Single-page demo built by Wilson Innovations as an unsolicited pitch piece.
Not an official site. `noindex, nofollow` is set in the `<head>` — remove it only
if the business takes the site live.

**Live:** https://wilsoninnovations.net/branching-out-tree/

---

## Provenance

| | |
|---|---|
| Wave | 91 (Hernando bench — Brooksville), manifest index 6 |
| Built | 2026-08-30 |
| Tier | 1 — clean slate |
| Business | Branching Out Tree Service, Brooksville, FL |
| Owner | Sal (photo attribution on the Google profile reads *Sal Defranco*) |
| Phone | (352) 232-8361 |
| Rating | 4.9 across 49 Google reviews — displayed in full |
| Existing website | **None.** Re-confirmed at build time: the Places API returned no `websiteUri`. |
| Fonts | Grechen Fuemen (wordmark only) + Karla (all headings and body). Both verified live on `fonts.googleapis.com/css2` at build. |
| Palette | Deep leaf `#0E2318` / `#1D4A2D` on branch-line cream `#F7F3E7`, with an ember-amber accent `#C25A18` / `#E4842F` taken from the company's own orange bucket truck. Deliberately far from the bright canopy-greens already in the tree lane. |
| Motif | One branch-line divider — a hairline rule that forks into a short twig with two leaf nodes. Used between sections and nowhere else. |

### Differentiation from the tree lane (32 sibling sites scanned)

The tree category is the most crowded lane in the portfolio, so this build was
placed deliberately:

- **Hero.** 29 of 32 tree siblings use the identical archetype: full-bleed
  background photo, dark gradient scrim, left-aligned copy stack. This one is a
  **light cream hero with no scrim and no photo overlay** — a lane no tree
  sibling occupies at all — with the photo on the **right**, which only three
  siblings do and none of them on a light ground.
- **Palette.** All five brand hexes were grepped against all 891 sites in the
  portfolio: **zero collisions.** The deep leaf sits well below the crowded
  mid-forest band around `#2E5837` that six template-family siblings share, and
  clear of Billy's chartreuse in the same county.
- **Display font.** Grechen Fuemen is used by no other site in the portfolio.
  Karla as the body face is reused by design, per the manifest.
- **Sections deliberately not used**, because the lane is saturated with them:
  numbered process strip (11 siblings), owner spotlight, stat counters,
  before/after pairs, equipment showcase as its own section. Nothing was invented
  to fill the gap — every section here is carried by evidence.
- Nearest structural overlap is the four-cell facts band under the hero, which
  four siblings also run. Rendered here as plain label/value data cells on deep
  leaf, with no icons, checkmarks or top-borders, so it reads differently from
  Billy's checkmark rail and DD's gold-bordered ribbon.

### Facts on the page and where each came from

Everything asserted on the page traces to the company's own Google Business
Profile — its reviews, its posted hours, or the lettering on its own truck in
its own photographs. Nothing about licensing, insurance, certification, years in
business, crew size or pricing is claimed, because none of it is evidenced.

- Tree removal, trimming, large oaks, stump grinding, cleanup — all named by
  customers in their own reviews.
- **Land clearing** — lettered on the company's truck in its own photos.
- Equipment named in the "one crew" list (bucket truck, knuckleboom, chipper,
  skid steer, dump trailer) — all visible in the company's own fleet photo.
- Hours — the profile posts *open 24 hours*. The page reports that as posted and
  tells the visitor to confirm storm and after-hours response by phone, rather
  than promising round-the-clock response.
- Address — `8372 Stardust Way` is **residential**. The page is locality-only:
  no street address, no map embed, service-area framing only.

---

## Images

**All seven photographs are the business's own**, pulled from its Google
Business Profile via the Places API (`places.googleapis.com`, photo media
endpoint) and self-hosted in `img/`. **Zero stock images were used**, so there
is no Unsplash ID collision surface for this build at all.

| File | Source | What it shows |
|---|---|---|
| `hero-canopy.jpg` | GBP, own | Bucket lifted into the pale spreading limbs of a large hardwood |
| `rig-truck.jpg` | GBP, own | The lettered orange bucket truck, phone number legible |
| `fleet-lineup.jpg` | GBP, own | Chipper, mini excavator, boom truck, pickup, grapple loader, dump trailer |
| `crane-lower.jpg` | GBP, own | Strapped log section lowered in the gap between a building and the truck |
| `oak-canopy.jpg` | GBP, own | Canopy work on a big shade tree along an open fence line |
| `bucket-pines.jpg` | GBP, own | Boom raised into tall pines draped with Spanish moss |
| `over-house.jpg` | GBP, own | Boom over a residential roofline, topping a tree beside the house |
| `og.jpg` | GBP, own (from `rig-truck` source) | 1200×630 share card |

Processing: Pillow, cropped to fixed aspect ratios, progressive JPEG, every file
enforced under 350 KB.

### Photo screen — all ten checks, all seven photos eyeballed

- **Own vs. stock:** all seven attributed to *Branching Out Tree Service* or
  *Sal Defranco* on the profile. Every one was opened and looked at, not
  inferred from the API's attribution field.
- **GPS / timestamp / address overlays:** none present on any photo.
- **Foreign brand marks:** none. No third-party logos, no wraps, no stock
  watermarks, nothing visible through windows. Equipment carries only its own
  lettering.
- **Foreign business:** none. Two separate photos carry this company's own
  lettering and phone number, which corroborates identity rather than
  contradicting it.
- **House numbers:** no street numbers legible in any frame, so no blurring was
  required.
- **Painted URLs:** none — the truck carries a phone number, no web address.

---

## Call items for Wilson

1. **LEAD WITH THE FENCE.** Joey M. wrote that the crew did "an excellent job
   with everything turning my fence down and putting it back up." That is the
   whole pitch in one line — a crew that moves what is in the way and then puts
   it back. It is the H1 and the first section of the site. Open the call with
   it; it will land because Sal will remember the job.

2. **TREE + STUMP, ONE CREW — the differentiator.** Two separate reviews
   describe the tree and the stump going together (Brandon D.: "our dead tree
   and a few stumps"; Joey M.: "removed my tree and ground my stump"). Most tree
   outfits hand the stump to somebody else. The fleet photo proves he owns both
   ends of the job. This is the section that separates him from every other tree
   company in Hernando County, and it is invisible on his Google profile today.

3. **PAINTED PHONE MATCHES — no mismatch.** The number lettered on the bucket
   truck *and* on the green dump trailer is `352-232-8361`, identical to the GBP
   number. Nothing to fix, nothing to explain. Worth saying out loud on the call
   as proof the site was built from his real material.

4. **"LICENSED & INSURED" IS PAINTED ON HIS BOOM TRUCK** — visible in the fleet
   photo — but it is **deliberately not on the site**, because a painted claim
   is not evidence. Ask Sal to confirm it, then add it. It is the single
   highest-value line still missing from the page.

5. **"LAND CLEARING" IS A HIDDEN SERVICE LINE.** His truck says *TREE SERVICE &
   LAND CLEARING*, but his Google profile reads as a tree service. Anyone
   searching land clearing in Brooksville never sees him. The site names it as
   its own service card. Good angle: *"you're paying for a truck that advertises
   land clearing and Google doesn't know you do it."*

6. **NO WEBSITE — confirmed twice.** Empty at enrichment and empty again at
   build time via the Places API. `branchingouttreeservice.com` is dead/erroring.
   Suggest **branchingouttreefl.com**, which was free at enrichment.

7. **HOURS NEED A DECISION.** The profile posts *open 24 hours*. The page states
   that as posted and adds "confirm storm and after-hours response when you
   call," rather than promising it. Ask Sal what he actually wants shown —
   24-hour storm response is a real selling point in Hernando County if he
   means it, and a liability if he doesn't.

8. **REPEAT BUSINESS + BIG OAKS.** Ron V. has used Sal "many times for many
   different jobs from small to large." Jessica B. had "very large oak trees"
   trimmed. Both are on the page. Repeat clients are the strongest signal a
   small operator has.

9. **REVIEW SELECTION NOTE.** Four of the five API-surfaced reviews are quoted.
   The fifth, by *Amber Defranco*, was left off: it is very long, and the
   surname matches the owner's photo attribution (*Sal Defranco*), so it is
   likely a relative. Not worth putting a family review at the top of a pitch
   piece. Mention it only if Sal brings it up.

10. **ADDRESS PRIVACY.** `8372 Stardust Way` is his house. The page never prints
    it and carries no map. If he asks why there's no address, that's the answer,
    and it is a point in the site's favor on the call.

---

## Build notes

- Self-contained single file plus `img/`. No build step, no dependencies beyond
  the Google Fonts stylesheet.
- Mobile-first. H1 holds two lines at 390 px and 360 px; zero horizontal
  overflow at 360/390/1440; every tap target ≥ 44 px.
- Reveal animations are JS-gated (`.js` class set inline) and honour
  `prefers-reduced-motion` (honored, not overridden). With JavaScript off, all
  content renders visible.
- Reviews sit in a two-column grid on desktop and one column on mobile. The
  aggregate rating line is not quote-styled.
- No contact form — phone and SMS links only. No bottom call bar.
- Base `img` rule includes `height:auto`.
- `LocalBusiness` JSON-LD carries the posted 24-hour opening spec, the 4.9/49
  aggregate rating, locality-only address and the service-area cities.
- Exactly one visible credit, in the footer, linking to
  https://wilsoninnovations.net
