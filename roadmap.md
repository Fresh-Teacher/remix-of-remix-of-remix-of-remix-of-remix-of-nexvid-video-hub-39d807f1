# Quick access navigation
- [x] Add and verify the side drawer with Home, Search, VJs, and translated genres only.

Verification: 11 targeted tests passed and preview compilation passed. Phone and
desktop checks confirmed VJ Junior and translated Action navigation, active links,
scrolling, dismissal by link/close/Escape/backdrop, and no overflow or runtime errors.

# Vidstack playback
- [x] Prevent embedded YouTube input and startup overlays from competing with custom controls; verify trailer play/pause on phone and desktop.

Trailer overlap verification: 25 playback tests passed and preview compilation passed.
Fight Club's real trailer renders on 360×575 touch and desktop screens; canvas taps/clicks
pause and resume with one custom layout, native controls disabled, iframe pointer input
blocked, and no browser runtime errors. The cover remains during initial loading.
- [x] Share custom movie controls with YouTube trailers and verify touch canvas pause/resume.

Current verification: all 81 tests pass and preview compilation passes. Real movie
and YouTube trailer playback, canvas pause/resume, and a single custom control layout
are verified on 360px touch and desktop viewports with no runtime errors.
- [x] Remove overlapping trailer controls and retain the cover through movie startup; verify tests and phone/desktop playback.

Display verification: all 81 tests pass. Real movie startup and pause/resume work
on 360px phone and desktop screens, with no runtime errors. The original cover
is retained, no player poster images are mounted, and blocked autoplay leaves
the cover and play control visible. YouTube uses its own controls without a
second layout; its iframe remains blank in this test environment, so actual
external trailer playback and physical iOS/budget-phone testing remain unverified.
- [x] Replace movie and YouTube playback with a shared, lazily loaded Vidstack player without download controls.
- [x] Preserve translator switching and unavailable-media requests; run tests and desktop/phone playback checks.

# Mobile playback optimization
- [x] Wait for a play tap on deep links and reduce preloading.
- [x] Add explicit retry for movie/trailer failures and larger phone action targets.
- [x] Verify regression tests, desktop/phone playback, and throttled playback.
- [ ] Adaptive lower-resolution streaming requires playable HLS sources or permission and access to transcode the original media.

Verification: 78 tests pass. Dr. Dolittle 2 plays on desktop and 320/360px phones;
4x CPU and 1.6 Mbps simulated playback supports pause/resume and seeking after page hydration.
A simulated browser media-error event exposes Retry and successfully restarts the real movie;
blocked autoplay retains the player without a fatal alert. Full cold-page throttling delayed
hydration and the initial tap; real budget-device/iOS testing and external YouTube playback
remain unverified. No adaptive media sources were supplied or transcoding performed.

# Publishing audit
- [x] Diagnose two failing regression checks without changing catalog matching or accessibility behavior.
- [x] Run the complete test suite and verify desktop/phone user journeys.
- [x] Report publishing readiness, external playback limitations, and performance recommendations.

Audit: 72/72 tests pass across 14 files; preview compilation passes; basic security
scan found no issues. Desktop and phone search, TV details, VJ paging (11 to 23
movies), theme persistence, scroll-to-top, and Dr. Dolittle 2 play/pause verified.
Pacific Rim's external stream returns HTTP 500 and correctly shows Request Movie.
Trailer frame loads but actual trailer playback remains unverified. Saved-list
storage passes its hook test, but no save controls or navigation exist in the UI;
this reflects the earlier theme-toggle replacement, not a verified saving journey.
Performance recommendations: defer offscreen shelves (about 630 image elements),
use appropriately sized card images, split the bundled catalog, and reduce cold
homepage upstream work. No performance refactor or publication performed.

# Light and dark themes
- [ ] Replace favorite controls with a theme toggle.
- [ ] Apply readable light/dark palettes throughout the app.
- [ ] Verify switching, saved preference, and phone/desktop pages.

# SEO and AdSense
- [x] Add VJ-aware movie metadata, schemas, canonical links, and category introductions.
- [x] Add shareable VJ selection and verify deep links.
- [x] Add publisher script, ads.txt, and catalog/content placements; verify tests and preview.
- [ ] Connect freshflix.live and obtain Google site approval (requires user purchase/connection and AdSense review).

Verification: 45 targeted tests passed and preview compilation passed. Phone and desktop
checks confirmed Evil Dead Rise's two translators in metadata and schema, one canonical,
VJ Emmy deep-link selection, switching URL updates, no horizontal overflow, and no runtime
errors. ads.txt returns HTTP 200 with the supplied exact line. Ads load only on freshflix.live
and www.freshflix.live; live inventory and Google approval are not verified. Full suite had
two unrelated existing failures (Lion King thumbnail expectation and hidden scroll-button
test). Earlier broken external playback links still require replacement URLs from the user.

# Thumbnail enrichment
- [x] Add a thumbnail field to every catalog entry using the uploaded title-and-year matches.
- [x] Share TMDB-first fallback handling across movie cards and detail covers.
- [x] Verify image failures and catalog regression tests.

All 1,099 records now have a thumbnail field: 1,029 matched supplied HTTPS links
and 70 null values where no unambiguous match was available. Original playback
links and metadata are unchanged. All 53 tests passed and preview compilation
passed. With TMDB images blocked, Pacific Rim's supplied poster loaded in search
and on its movie page at the phone viewport, with no browser runtime errors.

# Translated playback investigation
- [x] Reproduce xXx and Pacific Rim failures and check stored links.
- [x] Keep Play Movie accessible during trailer playback and test requests.
- [ ] Replace broken external movie links (waiting for working links from the user).

Both named links return HTTP 500 with no video bytes from the external host;
the Pacific Rim (2013) entry points to a filename naming Uprising instead.
Matching succeeds for both titles, and working Dr. Dolittle 2 returns video bytes.
Verification: 30 relevant tests passed and preview compilation passed. On desktop
and phone, Pacific Rim: Uprising's trailer view retains Play Movie; clicking it
reveals a title-specific WhatsApp movie request with no browser runtime errors.
The trailer frame itself remains blank in the test browser; external trailer
playback is not claimed as verified.

# FRESHFLIX import

- [x] Inspect source and confirm permission.
- [x] Configure original TMDB service securely.
- [x] Import all source pages, catalog, tests, and branding.
- [x] Verify browsing, search, categories, watchlist, and media on desktop and phone.
- [x] Record any external media limitations.

External limitation: YouTube trailer playback is preserved but remains unverified; the embedded provider did not load in the test browser.

# Playback requests and performance
- [x] Add configurable WhatsApp requests for unavailable movies and trailers.
- [x] Cache repeated movie-data and catalog work without changing visuals.
- [x] Isolate carousel updates, memoize shelves/cards, and accelerate image loading.
- [x] Remove homepage blocking from detail pages and verify regressions and live flows.

Verification: all 42 tests passed; preview compilation passed. Real Ariel movie
and trailer requests opened the expected WhatsApp destination with its title
and configured contact (external destination intercepted, no message sent).
Dr. Dolittle 2 still opens its catalog video player. Desktop and phone layouts
and slideshow navigation passed with no browser runtime errors. Observed detail
controls ready in 1.35s, home in 1.42s and warm reload in 1.16s in the local preview;
these are not production benchmarks or a measured before/after comparison.
Caches are instance-local and cannot eliminate cold-instance upstream latency.
Trailer failure handling listens for verified YouTube error events; actual
external trailer playback remains subject to the provider limitation above.
