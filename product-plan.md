# What in Where — Product Plan

## Product idea

What in Where is a free, nationwide directory where people and small businesses can post the services they offer and where they offer them. Visitors discover listings by state, location, category, and service, then contact the provider directly.

The product is a practical directory, not a social network: no likes, comments, reposts, or follower counts.

The current screen is a static prototype. Its sample listings and reserved `.example` contact addresses are illustrative, not real providers or working contacts.

## Who it is for

- **Providers:** Local businesses, independent professionals, makers, studios, and community service providers who want a simple way to be discovered.
- **Searchers:** People looking for a service in a particular state, city, or area.

## Core user journeys

### Find a service

1. Choose a state, category, and optionally a service or search term.
2. Browse matching listings and see the provider, service, and location at a glance.
3. Open the provider's listing and contact them using the method they provide.

### Promote a service

1. Create an account and a provider profile.
2. Add a listing with a title, category, service, location, description, and contact method.
3. Publish it for free and update or remove it when details change.

## First release scope

### Include

- Responsive web experience that works on phones and desktops.
- The 50 U.S. states, with city or service-area location on each listing.
- A small, understandable set of top-level categories with relevant subcategories.
- Search and filtering by state, category, and service keywords.
- Provider profiles and free service listings.
- Direct contact details or links supplied by providers.
- Basic listing review, report, and removal workflows.
- Clear listing rules and privacy guidance.

### Leave out initially

- Likes, comments, reposts, ratings, reviews, and follower counts.
- In-app messaging, payments, bookings, and delivery.
- Paid placement or complex advertising tools.
- Automated recommendations and broad social feeds.

## Listing information

Required:

- Provider or business name
- Listing title and short description
- Category and service
- State and city or service area
- At least one public contact method

Optional:

- Website or social profile
- Business hours
- Logo or a small number of photos
- Remote, in-person, or both

The posting flow should warn providers that contact details are public and should not request sensitive personal information.

## Initial category structure

Keep the top-level list short; let providers choose a more specific service within it.

- Food & Dining: restaurant, catering, bakery, food truck
- Automotive: garage, repair, detailing, towing
- Home Services: cleaning, plumbing, electrical, landscaping, interior design
- Health & Beauty: salon, barber, wellness, fitness studio
- Arts & Events: photography, music, venues, event services
- Professional Services: accounting, legal, consulting, tutoring
- Shopping & Retail: local shop, market, handmade goods
- Other: a catch-all category reviewed for fit and abuse

Categories should be tested with providers and searchers before they are treated as final.

## Trust, safety, and quality

- Require an account to publish or edit a listing.
- Make public contact details and location scope explicit before publishing.
- Provide report and removal options; review reports and repeat abuse.
- Prohibit scams, impersonation, illegal services, discriminatory offers, and spam.
- Give listings a last-updated date and ask providers to confirm or refresh stale listings.
- Avoid implying that a listing or provider is verified unless a verification process exists.

## Success measures

For an early launch, measure whether people can find and contact useful providers:

- Search-to-listing-open rate
- Contact-link clicks per listing view
- Searches with no matching listings
- Number of active listings by state and category
- Listing completion and provider return/update rates
- Reports per active listing and time to review reports

Do not optimize for engagement features that conflict with the simple directory experience.

## Suggested build sequence

1. Validate the category and listing fields with a small group of providers and searchers.
2. Build the responsive browse/search screen and listing detail page.
3. Add provider sign-up, profile, create/edit listing, and contact links.
4. Add moderation tools, reporting, and stale-listing management before broad promotion.
5. Launch in a few communities, measure missing categories and searches, then expand nationally.

## Six-week pilot roadmap

This is a focused web-first plan for an invite-only pilot, not a promise of a nationwide launch date. Keep the product free to list, searchable without an account, and direct-contact only. Start in one metro area with a few categories; keep the data model ready for all 50 states.

**Proposed pilot area:** Atlanta, Georgia. Validate the choice by checking provider access and user interest during Week 1.

### Week 1 — Validate the local need

- Validate Atlanta as the pilot area based on provider access and local interest.
- Speak with about 10 potential providers and 10 people who search for services.
- Ask how they currently promote or find services, what feels frustrating, and what contact details they are comfortable publishing.
- Invite interested providers to join a pilot list.
- **Exit check:** choose whether the problem and provider interest justify moving ahead; record the top categories and search needs.

### Week 2 — Lock the pilot scope

- Select the pilot location and initial categories based on conversations.
- Confirm listing fields, contact options, location precision, and posting rules.
- Choose a web-first implementation and managed hosting/database approach.
- Turn the prototype into tested browse, listing-detail, and create-listing flows.
- **Exit check:** agree on the first-release requirements and what is deliberately out of scope.

### Week 3 — Build provider accounts and listings

- Implement sign-up, provider profiles, and create/edit/delete listing flows.
- Store category, service, city/service area, state, description, and contact method.
- Make public contact information clear before a provider publishes.
- **Exit check:** a provider can safely create, edit, and remove a real listing.

### Week 4 — Build discovery

- Implement state, city/area, category, subcategory, and keyword search.
- Add listing detail pages and direct contact links.
- Show when each listing was last updated; never rank by payment in the pilot.
- **Exit check:** a searcher can find an appropriate listing and contact its provider on mobile and desktop.

### Week 5 — Add trust and prepare the pilot

- Add report-listing and basic admin review/removal workflows.
- Add listing rules, privacy copy, error handling, accessibility checks, and backups.
- Test empty searches, stale listings, invalid input, and mobile layouts.
- Invite pilot providers and confirm their listings are accurate.
- **Exit check:** pilot-critical safety and reliability issues are resolved.

### Week 6 — Run the invite-only pilot

- Invite local searchers to try real searches and contact providers.
- Track searches with no results, listing views, contact clicks, stale listings, and reports.
- Interview a few providers and searchers about what worked or blocked them.
- **Exit check:** decide what to improve, whether to add another category/area, or whether to pause and revisit the value proposition.

### Weekly check-in

At each weekly review, cover:

1. What was completed since the last check-in?
2. How many providers/listings and test searchers are active?
3. What did users struggle to find or do?
4. What is blocked or needs a decision?
5. What is the single measurable goal for next week?

## Decisions to make before implementation

- Whether all listings are public immediately or reviewed before publication.
- Whether a provider can maintain multiple listings under one profile.
- What location precision is appropriate (city, ZIP code, or service area).
- Whether providers may list remote services statewide or nationwide.
- The final category tree and what types of services are not allowed.
