# Design decisions

Running log of implementation decisions and their rationale, referenced to
the RFC. Newest last.

## D1: Python for registry tooling, moodle-plugin-ci for plugin checks

Plugin-quality checks reuse `moodlehq/moodle-plugin-ci`, so registry results match what authors already run. The registry runs its static subset (phplint, phpcs, validate, savepoints; RFC §4.2) against a plugin installed with `--no-init`: the test-suite database moodle-plugin-ci would build serves PHPUnit and Behat, which are the author's CI's job. Site installation is exercised separately as a warn-only check on every release (camp-index#366): a plugin that cannot install on a stock site, for a required core patch or a broken install hook, is reported, not refused, because installability is not what source verification claims.

Registry tooling (validation, deterministic builds, verification, Composer
metadata, later signing) is Python. The deciding factor is RFC §4.3:
`python-tuf` is the TUF reference implementation and `sigstore-python` is
the mature Sigstore client — the exact stack PyPI uses. PHP has no
production repository-side TUF implementation, so PHP registry tooling
would mean reimplementing security infrastructure by hand.

## D2: The canonical artifact is defined by our packer, not `git archive`

`git archive --format=zip` output can vary across git versions, which would
silently break "anyone can rebuild the artifact byte-identically" (RFC §4.2,
Appendix A "reproducible build"). Instead, `camp build`:

1. takes the file set and contents from `git archive --format=tar` at the
   tagged commit (this honours the author's `.gitattributes export-ignore`
   rules), then
2. re-packs into a normalized ZIP: sorted paths, plugin-folder prefix, all
   timestamps = the commit's committer time (UTC), permissions normalized
   to 0644/0755, fixed deflate level, no extra fields.

Symlinks and special files are rejected outright — they have no safe
meaning in a ZIP Moodle will extract.

Consequence: repos without `export-ignore` rules ship dev files
(`.github/`, dotfiles) in their ZIPs, exactly as tagged. That is the
guarantee working as intended ("the artifact is exactly the public
source"); trimming is the author's call via `.gitattributes`, and the
planned author-side release Action will scaffold a sensible default.

## D3: Index entry files are named by full component name

`index/plugins/<plugintype>/<component>.yml`, e.g.
`index/plugins/mod/mod_cmi5launch.yml`. The type directory is technically
redundant with the component prefix, but keeps directory listings browsable
at scale (~2000 plugins); the full component name as filename makes results
of `grep -r mod_cmi5launch` unambiguous. The validator enforces placement.

## D4: Ledger immutability is enforced structurally in CI

RFC §4.2 says releases are never rewritten. Rather than trusting review,
`camp ledger-check` requires the base version's release list to be a
byte-identical prefix of the head version's — existing records cannot be
edited, reordered, or removed in any PR that passes CI. Revocation happens
via signed advisories (RFC §5.3), a separate object, not by editing history.

## D5: Registry CI runs the static check subset only

RFC §4.2 names "code checker, PHPLint, version.php sanity, privacy API
presence, basic security lint" as the trust floor. Full PHPUnit/Behat
matrices belong to the author's own CI (where mod_cmi5launch, for example,
already runs them). Registry PR latency matters: publishing must be minutes,
not the review-queue days the RFC positions itself against (§10, "instant CI
publishing vs. review queues").

## D6: Composer package vendor = first maintainer's GitHub handle

`davidpesce/moodle-mod_cmi5launch`, matching the RFC §6.1 example shape
`<vendor>/moodle-<component>`. Component names are the registry's authority;
Composer names are a projection of them. Plugins that already publish to
Packagist under a different name can add an explicit override field when the
need first arises (deliberately not speculatively designed now).

## D7: The registry targets Moodle 4.5 LTS through the newest release

Confirmed 2026-07-10 (as "4.5 through 5.2+"); upper end restated 2026-10-14.
The CI matrix pins the endpoints of that range: MOODLE_405_STABLE and the
newest released branch (MOODLE_503_STABLE since Moodle 5.3, Oct 2026;
MOODLE_502_STABLE before that). Intermediate branches are assumed covered
by the endpoints for the static trust-floor checks. Each Moodle release
moves the upper pin in camp-index's index-pr workflow, together with the
PHP minimum and the database service that branch requires; the weekly
upstream watch files an issue when the pin lags the branch table. The
range's ends map to the two integration channels: 4.5 sites use the
client plugin (RFC §6.2), 5.2+ Composer-managed sites can use the Composer
channel (RFC §6.1). Note this is the *registry's* tooling target — individual
plugins declare their own `supported-moodle` range in the ledger, which may
extend below 4.5 (mod_cmi5launch supports 4.3+, for example).

## D8: Tier 0 discovery is conservative by construction

The seeding scanner (`camp scan`, RFC §4.4) writes a discovered listing only
when a repository passes all of: not a fork (canonical source only), GPL-
family license detected by GitHub, and a root `version.php` whose
`$plugin->component` (or legacy `$module->component`) parses as valid
frankenstyle. Repo description becomes the entry's `summary`; discovery date
is recorded for provenance. Existing components are never overwritten
(first-registered wins, RFC §8). Consequences accepted: plugins in
subdirectories or monorepos are missed, and missing/unrecognized licenses
exclude some genuine plugins — both err on the side of not listing rather
than mislisting. Schema change: `labels` and `security-contact` are required
only from Tier 1 up, since discovered listings have no author declarations
yet.

## D9: TUF learnings from the Phase 2 spike

`tools/experiments/tuf_prototype.py` runs the full lifecycle over real camp
artifacts with python-tuf 7 / securesystemslib 1.4 (needs the
`securesystemslib[crypto]` extra): per-role ed25519 keys, targets covering
every dist file (ZIPs, packages.json, the website), sign → serialize →
verify-from-root → tamper-reject. Takeaways for the real design: the
metadata layer is genuinely small (the prototype is ~130 lines), the hashes
TUF signs are the same sha256 values the index ledger already records (no
double bookkeeping), and the hard parts are exactly where the RFC says they
are — key ceremonies, thresholds, expiry/re-signing cadence — not the code.
The production layout should sign `targets` over the artifact tree and let
snapshot/timestamp automate freshness, with root held offline at 2-of-N.

## D10: Heuristics and security lint are warn-only in CI

`camp lint-labels` and `camp audit` run on every index PR but never block
it. Rationale: the RFC frames heuristics as flagging "likely misdeclarations
for human attention" (§4.7), and legitimate plugins do everything the audit
looks for (VPL shells out to run student code; AI plugins store API keys).
Real-world calibration on the _MoodleDEV corpus: `local_ai_manager`
correctly suggests `external-account, paid-service` (API keys + Google
endpoints), simple blocks come back clean, and the three seeded Tier 1
plugins produce zero audit findings. Blocking on these signals would train
authors to game the patterns; surfacing them trains reviewers to read them.

## D11: Trusted publishing (OIDC) — implemented July 2026 as a token exchange

The bootstrap release flow authenticated with a personal-access token,
exactly the long-lived credential RFC §4.3 says to eliminate. The
implemented replacement (decided and recorded on camp-index#66; service
code public at camp-registry/camp-publisher; endpoint
publish.camp-registry.org):

1. The author's release workflow builds the release record with camp
   tools at the tag, requests an OIDC identity token from its CI host
   with audience `camp-publish`, and POSTs both to the publish service.
   `id-token: write` grants only the ability to request that identity
   statement; the author's workflow holds no credential at any point.
2. The service — a stateless function holding the flow's only
   credential, a GitHub App that can open release PRs on camp-index and
   nothing else — verifies the token against the provider's published
   keys and checks the authorization fact recorded at claim time: the
   repository the token was minted in is the entry's listed source (see
   D26 for the identity rules). It appends exactly one release record to
   the entry on a rolling `release-request/<component>` branch based on
   current main (a second release appends to the open PR — the fix
   promised on camp-index#13; when that PR's verification has failed,
   the branch is reset to main first and the PR carries the new record
   alone, camp-publisher#4), carries the tier 1 → 2 transition on a
   first release, and opens or updates the PR. The maintainer is the git
   author of the release commit; the App is the committer, so the
   release act stays attributed to its author.
3. Unchanged from every other path: index CI independently rebuilds the
   artifact from the public tag and verifies the recorded hashes, and a
   human merges. The record is untrusted input regardless of transport.
4. The token flow is a supported alternative, not deprecated: the path
   for hosts without CI identity tokens, the outage answer, and a valid
   preference (templates/author-release-pat.yml).

The original sketch here bound the artifact hash to the workflow
identity via Sigstore keyless signing (Fulcio certificate, Rekor log).
That attestation layer is deferred, not rejected: it composes on top of
the shipped flow and belongs with the TUF implementation work, not with
transport authorization. First release through the shipped flow:
mod_tincanlaunch v1.64 (camp-index#138).

Trade-off accepted, unchanged: full automation is available on forges
with OIDC issuers (github.com and gitlab.com adapters shipped;
self-hosted instances excluded because an instance operator controls
what its tokens claim). Authors elsewhere keep the token flow.

## D12: Client plugin trusts TLS + published hash until the TUF client lands

tool_camp v0 verifies artifacts against the SHA-256 in fetched
packages.json — integrity against mirror/CDN tampering, but the metadata
itself is only TLS-protected. The Phase 2 client adds TUF metadata
verification (root pinned at plugin install time, rotation via the TUF
root-update flow) so a compromised origin server can't serve altered
metadata either. The repository side (`camp tuf sign`) already produces
what that client will consume.

## D13: Every scan evaluation is recorded, including rejections

`index/discovery/scan-ledger.yml` records each repository the discovery
scan has ever evaluated: outcome, human-readable reason (e.g. "license:
MIT", "no parseable version.php at root of branch main"), first-seen and
last-checked dates. Committed in the index repo, so rejection decisions
are as auditable as listings. Uses: re-scans skip recently-checked repos
(default 30-day recheck window, `--recheck-days`) instead of re-fetching
them; "why isn't X listed?" has a recorded answer; and the bad-license
bucket is an outreach list — those authors are one LICENSE file away from
eligibility. The ledger never affects installed artifacts; it only gates
what discovery re-evaluates. `camp scan-report` summarizes it.

## D14: Advisories are index objects; revocation is metadata-side, not history-side

Advisories live flat at `index/advisories/<CAMP-YYYY-NNNN>.yml`
(schema/advisory.schema.json): severity, Composer-syntax affected-version
constraint, optional fix version, optional `revoke: true`, and the
coordinated-disclosure timeline. The id is registry-global — it is the
public permalink (`/advisories/<id>.html`) and the Packagist `remoteId` —
so the filename IS the id, assigned sequentially per year by the registry
at publication time from current main (a numbering-authority model, like
CVE). The flat directory makes two concurrently assigned ids collide as a
git add/add conflict on the same path rather than coexisting in
per-component subdirectories. Effects are mechanical and tested:
`camp composer` omits revoked versions from packages.json and publishes all
advisories in Packagist-compatible shape (security-advisories.json) so
`composer audit` warns; `camp site` replaces the "no published advisories"
card, and generates a standalone permalink page per advisory plus an
`/advisories/` index. The release ledger is never edited — revocation removes a version
from installation *channels* while the archive keeps the artifact for
forensics, exactly as RFC §5.3 specifies. The client plugin consuming
packages.json inherits revocations automatically; per-site warnings for
already-installed versions remain on the D12 roadmap. No real advisories
are committed pre-launch: test fixtures only, because a plausible-looking
advisory against a real plugin would be misinformation.

## D15: GPL-compatible permissive licenses are listed, with the license surfaced

Decision (David, 2026-07-11): repos under GPL-compatible permissive
licenses (MIT, Apache-2.0, BSD family, ISC, Unlicense, CC0, Zlib, WTFPL)
are accepted at Tier 0 rather than rejected, with the detected SPDX id
recorded in the entry and shown as a badge ("Apache-2.0 · GPL-compatible");
GPL-family remains the unmarked norm. Still rejected: no detectable
license, NOASSERTION (unclassifiable — a future content-based re-check
could recover GPL texts GitHub can't fingerprint), and CC-BY-SA (one-way
compatibility only). Empirical note: of ~150 MIT/Apache repos in the sweep,
only ~10 were actual Moodle plugins (e.g. matrix-org/moodle-mod_matrix);
the rest were downloaders, scrapers, and tooling correctly rejected for
having no version.php. Scanner hardening from the same session: transient
fetch errors (rate limits, 5xx) are never recorded as rejections, and
version.php fetches use the authenticated contents API when a token is
present — an anonymous raw-host burst previously mislabeled ~150 repos.

## D16: GitLab discovery, and licensing from the version.php header

`camp scan-gitlab` mirrors the GitHub scanner against gitlab.com's project
API (unauthenticated works; GITLAB_TOKEN for headroom), searching the
frankenstyle prefixes and applying the same acceptance gates, name-match
guard, and ledger. Two GitLab-specific findings:

- GitLab's license detector returns null for almost all Moodle plugins,
  because the convention is to carry the GPL grant as a per-file header
  comment, not a LICENSE file. So license classification reads the Moodle
  header in the version.php we already fetch (the same text classifier used
  for GitHub NOASSERTION recovery). This is legitimate — the in-source GPL
  header is the authoritative license statement for Moodle code.
- GitLab's nested groups mean namespace.path is the immediate subgroup
  (e.g. "moodle"); the maintainer handle uses namespace.full_path
  ("academic-moodle-cooperation/moodle") instead. The schema's gitlab
  maintainer field permits "/".

First sweep: 110 plugins added (index 389 → 499), heavy on the Academic
Moodle Cooperation and dne-elearning/magistere groups that mirror to
GitLab. Ledger keys are namespaced "gitlab.com/<path>" to avoid collision
with GitHub "owner/repo" keys.

## D17: License is read from the version.php header on both platforms

Both scanners now fetch version.php *before* the license gate and classify
the license from its Moodle GPL header when the platform's own detector
finds none. Root cause: the majority of Moodle plugins ship no LICENSE file
— the GPL grant is a per-file header comment — so GitHub reports
`license: null` and GitLab reports none. The old license-first gate wrongly
rejected all of them as "none detected" (danmarsden/moodle-local_recompletion
was the reported example: no LICENSE file, default branch MOODLE_405_STABLE,
GPL-3.0 clearly in the header). Re-running GitHub discovery with the fix
recovered 256 real plugins (index 499 → 755) and dropped bad-license from
502 to 56 — the remainder being genuine non-GPL or the no-LICENSE-no-header
long tail. The "none detected" repos that were actually non-plugins
(downloaders, scrapers) now correctly land in no-version-php instead.

## D18: Discovery recall — frankenstyle-prefix queries sorted by recency

adamjenkins/moodle-mod_aiescape (0 stars, no topics, pushed the same day)
was never even seen by the scanner: the GitHub queries were topic-based
plus a broad "moodle in:name" that matches 27k+ repos, and GitHub hard-caps
search at 1000 results — sorted by stars, a 0-star plugin is unreachable.
Fix: the default query set now includes one targeted "moodle-<type>_ in:name"
search per frankenstyle prefix (mod, local, block, …), each sorted by
`updated` rather than `stars`. Prefix corpora are far smaller (most <1000,
fully paginable) and recency-sorting surfaces exactly the new/low-star tail
that star-sorting buries. GitLab discovery already used prefix queries, so
it was unaffected. See D19 for the >1000 prefixes.

## D19: Date-window sharding for prefixes past the 1000-result cap

The prefixes over the cap turned out to have very different tails, measured
by the pushed-date at rank ~1000 (sorted by recent activity): mod_ cut off
at 2018-09 and block_ at 2020-06 — their unreachable tail is genuinely
abandoned (only ~565 of each pushed since 2024, well within reach). local_
was the real gap: the catch-all type has 1,187 repos pushed since 2024
alone — more than the entire reachable window — so plugins active within
the last ~18 months were being missed.

Fix: when a name query's total_count exceeds 1000, `_date_windows` bisects
its pushed-date range (2010→today) until each window matches < 900, and the
scanner paginates every window. Adaptive, so it self-adjusts as any prefix
grows past the cap rather than hardcoding which types need it. Overlap at
window boundaries is deduped by the seen-repos set. Cost is a handful of
count requests per oversized prefix; the search API's 30/min limit is
handled by the existing backoff.

Correction to the D18 "abandoned tail" note: that analysis measured the
cutoff at the 1000-result boundary, but the comprehensive sweep actually ran
with `--limit 300`, so mod_/block_ were capped at rank ~300 — far shallower
than 1000. block_integrityadvocate (a real, maintained proctoring block)
sat at rank 331, just past that. The reported gap was the --limit, not the
API cap. Applying date-sharding to block_ and mod_ (previously only local_
had it) recovered the full reachable set: block_ 385→1054, plus mod_.

Robustness fix from the same run: a socket-read TimeoutError during a sweep
was uncaught (the network helpers caught URLError/HTTPError but not a bare
TimeoutError/OSError from resp.read()), crashing the whole scan mid-mod_.
_request, _fetch_component, and _gitlab_request now retry network blips a
few times with backoff and degrade to a transient/status-0 result instead
of raising. Regression-tested.

## D20: Four trust tiers — "claimed" split out, security audits are badges

The original three-tier ladder (0 discovered / 1 source-verified / 2
reviewed) conflated two events in old Tier 1: the author claiming the
listing and the first release passing verification. A claimed listing with
no verified release yet had nowhere to sit, and the claim funnel that
drives outreach (RFC §4.4 Tier 0) was invisible in the data. The ladder is
now 0 discovered / 1 claimed / 2 source-verified / 3 human-reviewed. Each
tier answers one question: does it exist, is someone accountable, does the
artifact match its source, have humans read the code.

Consequences: the installation floor moves from tier ≥ 1 to tier ≥ 2
(claiming alone must not make a plugin installable) — enforced in
composer.py's package gate and defensively in the client's
`get_installable()` via `max(2, mintier)`, which also transparently
migrates stored mintier=1 settings from the old numbering (old 1 and new 2
both mean source-verified). Schema: releases are forbidden below tier 2 (a
release enters the ledger only by passing verification, which is what makes
the plugin tier 2); labels + security-contact stay required from tier 1 up
— that boundary was always really the claim boundary (D8).

Rejected: a "security validated" tier. A volunteer review board cannot
honestly certify security, and audits are per-version while tiers are
plugin-level. Version-specific or third-party attestations (e.g. a
professional security audit of one release) will be per-release badges,
not tiers.

## D21: Client multi-repository support — merge in PHP, bind at install

RFC §6.3 (the RPM model) is implemented client-side only: the registry
needs no changes, because "a repository" is just the static file format,
and the merge rules are site policy. tool_camp's repos setting is an
ordered textarea (`name|url|token=…|mintier=N`) rather than a repeated
form: Stage 1 is an alpha admin tool, and a parseable one-line-per-repo
format is easier to audit, copy between sites, and migrate than a custom
UI. The old single repourl is migrated to `default|<url>` in upgrade.php.

Selection is component-keyed, not package-name-keyed: different
repositories may wrap the same component under different Composer vendor
names, so collisions are detected via extra.camp.component. Source
bindings (component → repo, recorded at install) live in plugin config as
JSON; a bound component whose repository disappears from the list is
offered from nowhere — silence, not fallback, because falling back to
another repository is exactly the dependency-confusion move the binding
exists to prevent. Advisory feeds union across repositories with per-repo
failure isolation (one storefront being down must not suppress another's
warnings). Verified with a stubbed-Moodle PHP harness covering parsing,
priority, shadowing, binding, per-repo mintier and bearer tokens.

## D22: Artifacts are a derived cache today; the archive needs real storage

Where the ZIPs live, as of the Pages-era pipeline: nowhere permanent.
`camp artifacts` rebuilds every ledger release from its tagged source on
each publish, hash-gates against the ledger, and ships the tree in the
Pages deployment, which the next deploy replaces. This is coherent
because builds are deterministic (D2): source tag + ledger hash fully
determine the bytes, so artifacts are cache, not canon. Two consequences
accepted for now: CI rebuilds everything every publish (the materializer's
keep-if-hash-matches optimization needs a persistent output dir), and
there is no hosted copy of any artifact beyond the current deployment.

The soft spot this leaves: the permanent-archive promise (RFC §2.2) is
not yet backed by permanent storage. "Rebuildable from upstream" fails
exactly when archival matters — deleted repos, suspended accounts, moved
tags. At that point the ledger proves what the artifact *was* but nothing
can produce it.

Decision: the artifact-era hosting move is two components, not one.

1. **Archive** (the commitment): append-only object storage. Each ZIP is
   written once at verification time — as part of the release merge, not
   the publish — and never deleted. Revoked versions stay (withdrawn from
   distribution, preserved for forensics, RFC §5.3). This must exist by
   (or shortly after) the first Tier 2 release: the first verified ZIP is
   the first thing the registry has promised to keep forever.
2. **Serving origin** (the convenience): rsync-capable host or bucket+CDN
   that the publish step populates from the archive instead of rebuilding,
   and that mirrors sync from (MIRRORING.md). Replaceable at any time;
   mirrors and the archive make it non-critical.

Until the archive exists, the registry's continuity rests on upstream
availability plus reproducibility — acceptable pre-launch with an empty
ledger, and flagged here so the hosting decision is made with the
archival requirement in view rather than as a serving-cost question only.

**Implemented (July 2026): Backblaze B2 with compliance-mode object
lock, served through a Cloudflare proxy.** Immutability holds at three
layers: deposited objects are platform-locked (default retention,
compliance mode — nobody, the account owner included, can delete or
overwrite during retention); the CI key is scoped to the bucket; and
`camp deposit` never writes over an existing key, hard-failing loudly
if an archived hash ever disagrees with the ledger. Deposits ride the
merge-triggered publish (a release merge is the deposit moment) and
re-verify the deterministic build against the ledger hash before
writing; revoked releases are deposited and retained like everything
else. The daily publish runs `camp archive-audit` — one HEAD per
ledger release comparing stored sha256 to the ledger — so a hole in
the archive turns the publish red within a day. Serving:
`artifacts.camp-registry.org` proxies the bucket via Cloudflare
(Bandwidth Alliance egress), the Composer channel and site link there,
and the Pages deployment no longer carries ZIPs. Mirrors sync the
bucket with any S3-capable tool (MIRRORING.md).

## D23: The code checker is warn-only — style is quality, not trust

Decided when the registry's first real release PR (mod_cmi5launch 1.1.0)
was blocked by ~58 auto-fixable phpcs findings in code whose artifact had
just been rebuilt and hash-verified perfectly. camp's promise is
"source-verified, not human-reviewed" (RFC §4.4): style violations do not
weaken the artifact-matches-source guarantee, and blocking on them would
keep a large share of legitimate, widely-used community plugins out —
the friction landing on exactly the authors the registry courts. The old
directory's prechecker reported findings; humans decided.

The floor therefore splits on what a failure *means*:

- **Hard-blocking (trust):** deterministic rebuild + hash verification,
  moved-tag detection, append-only ledger, schema validation, malware
  scan, PHP lint (parse errors), moodle-plugin-ci validate + savepoints.
- **Warn-only (quality):** moodle-plugin-ci phpcs, the disclosure-label
  heuristics and security lint (already warn-only per D10).

Same philosophy as D10: surfacing findings trains reviewers; blocking on
them trains authors to game the patterns. Code-quality judgment is what
Tier 3 human review is *for*. Findings stay visible in every release
PR's checks, so the information is public even though it doesn't gate.

## D24: Third-party review display is registry-level, not author-declared

Decided when MDL Shield shipped a published-reviews feed (July 2026).
Author-declared endpoint badges have survivorship bias: an author
declares the badge after a good report and quietly doesn't after a bad
one, so an opt-in badge can never be evidence. The registry therefore
fetches the reviewer's published-reviews feed once per publish and
renders the result itself on every plugin page: a trust-strip shield
when the review covers the release camp currently offers (an
unqualified signal or none), a grade pill per reviewed release in the
versions table, and a Project row carrying the full detail.

The display honours two boundaries that are not camp's to move:

- **The reviewer's privacy model.** Publication is opt-in on their
  side, so absence from the feed is genuinely ambiguous — unreviewed,
  reviewed-but-private, and unknown are indistinguishable by design.
  Absence renders as nothing; the registry never shows "not reviewed".
- **The reviewer's subject.** Reviews cover the moodle.org
  distribution of a version, which is not byte-identical to camp's
  tag-built artifact (and occasionally differs meaningfully). Every
  rendered review says so.

Matching keys on frankenstyle component plus the `$plugin->version`
integer — the identifier Moodle itself trusts; release strings drift.
Consistent with D-series precedent (RFC §4.6), visitors load nothing
from the reviewer's servers: the feed is fetched and sanitized at
publish time, and camp draws its own chips. Author-declared badges for
the same reviewer are suppressed as redundant; the declared-badge
mechanism remains for future allowlisted hosts.

- Where advisories live in the index tree and their Composer projection
  (`composer audit` format) — RFC §5.3/§6.1.
- Listing ingestion pipeline (sanitized markdown, image re-encoding) and
  where rendered listing content is published — RFC §4.1.
- Advisory signing: advisories are validated objects but not yet
  individually signed; they gain signatures with the TUF rollout (they are
  covered by `camp tuf sign` today as part of the published tree).
- The BRANCHES table in moodleversions.py: confirm 5.1/5.2 first-release
  version codes against upstream before they become load-bearing.

## D25: Discovery is not reservation — names are earned by publication

The seeding scans list thousands of plugins whose authors have never
heard of camp (Tier 0). A listing created by discovery asserts only
"this code exists at this source"; it reserves nothing for anyone. Name
ownership in the registry sense is earned by the acts NAMESPACE.md
enumerates: claiming, publishing verified releases, and answering for
the entry. Consequences the registry lives by:

- A Tier 0 listing yields to a claim from the code's actual maintainer,
  wherever the scanner happened to find a copy first (the repoint
  pattern; the first-come language of RFC §8 applies to *claimed*
  names, not scanner arrivals).
- Two honest plugins colliding on one component name is a namespace
  dispute (NAMESPACE.md, PEP-541-style: public issue, board decides),
  not a race won at scan time.
- Removal at a maintainer's request releases the *name* while the
  opt-out marker sticks to the *repository* — the same name remains
  seedable from a different repo, and the same repo is never re-listed.

Operative policy: NAMESPACE.md (public since July 22, 2026; first
exercised the same week). This entry records the principle so the RFC §8
summary is read through it.

## D26: Publishing identity is the immutable repo id; renames stop softly

The publish service (D11) must answer "is this CI job the listed
source?" The token's repository *name* claim cannot be that answer
alone: names are reusable — rename or delete a repository and anyone
can re-register the old name, whose workflows then mint valid tokens
carrying exactly the name the entry lists. The rules shipped:

- Entries record `source-repo-id`, the platform's permanent numeric id
  (GitHub repository id / GitLab project id), captured at claim time
  and re-resolved on every source repoint (`camp fill-repo-ids`;
  refresh-metrics keeps it current). The id survives renames, owner
  renames, and transfers, so resurrection of a freed name fails
  mechanically against it.
- Id match with a name mismatch means the repository was renamed or
  transferred: the service refuses with a soft stop pointing at a
  listing repoint. A repoint is a reviewed change, so every ownership
  change passes exactly one human checkpoint, then publishing resumes.
  Consensual handovers keep working; silent ones become visible.
- A handover without a transfer (fork, fresh repository) has a new id
  and is refused outright — mechanically indistinguishable from a copy,
  and routed to the claim/repoint process where the board judges
  successor versus copy (D25, NAMESPACE.md).
- Provider binding: the token verifier is selected by issuer, and the
  issuer's host must equal the entry's source host — a token from one
  provider can never publish an entry sourced on another, which also
  scopes ids so they cannot collide across platforms.
- Entries claimed before the field existed fall back to the name match
  until backfilled (the July 2026 backfill covered all claimed entries,
  so the fallback is vestigial).

The window this closes was real: GitHub reuses names immediately, and
the registry's rename detection runs on a rolling cadence, not at
publish time. PyPI's trusted publishing hardened against the same
resurrection class.

## D27: Merges are earned by verification; humans merge only judgment

The registry's original merge rule keyed on authorship: machine-
authored release PRs needed one admin, human-authored PRs a
non-author admin. That line was always a proxy. What the click
actually certified was never who wrote the change but whether its
assertion had been established — and for a release PR, everything
the merge could check, the checks had already checked: the OIDC
token proved the release came from CI of the listed repository
(D26), verification rebuilt the tag and compared hashes, and the
record itself was machine-written with allowlisted keys. The admin
click verified nothing; it was custody ritual plus latency. The
rules shipped (camp-index#210):

- Pull requests whose assertions the verification checks fully
  establish merge automatically as a registry act, by the automation
  app, pinned to the exact verified head SHA. A commit landing after
  verification fails the merge harmlessly; the next verification run
  retries. Two classes qualify:
- Releases: opened by the publisher service with every commit
  committed by it (commit authors remain the maintainers, per the
  attribution rule), diff proven a pure release append on one
  existing entry, with the tier 1 to 2 carry on a first release.
- Claims: one existing entry raised from tier 0 to 1, adding
  maintainers and contact and label data and nothing else, where
  proof of repository control is public and mechanical — the PR
  author owns the user-owned source repository or is a public member
  of the owning organization — and the component carries no
  name-collision record. Repository control is the substance of a
  claim (it is the same fact the publish flow trusts, D26), so a
  public authorship match establishes it without judgment.
- Everything else falls through untouched to a human: source changes
  (a repoint is the identity checkpoint, D26), summary edits,
  organizations with private membership, collisions (NAMESPACE.md),
  non-GitHub sources until the OIDC claim proof composes in. The
  automation never blocks a merge and never closes a PR; it only
  performs eligible ones.
- The admin brake is mechanical and total: a `hold` label or draft
  state stops the automation for that PR, and any admin may close or
  revert anything. Auto-merged PRs carry an audit label. New
  eligibility classes are admitted only through the public design
  record, never by a quiet workflow edit — and the automation's
  token cannot modify workflow files, so it cannot widen its own
  rules.
- Eligibility is re-derived by the merge workflow from the git data
  and platform APIs, independently of the services that authored the
  PR. The publisher writing an honest diff is expected; the merge
  not trusting it keeps the two failure domains separate.

Every major registry publishes releases with no registry-side human
per release; camp's per-release verification is stronger than most,
and the human click was our addition, not our safeguard. What
remains human is exactly what should be: the judgment residue the
runbooks exist for, where two eyes see what no check can.

## D28: Utilities are pointers; monitorability is the fence

**Decision.** Ecosystem tools that are not plugins (camp-docs#4) are listed pointer-only: no tiers, no release ledger, no artifacts, no verification claims. They render as first-class rows in browse/search via a sibling `utilities` key in index.json (the `plugins` array is unchanged for consumers), with tier and Moodle-version filters excluding them by semantics. Admission's operative test is machine-monitorability: the tool's canonical distribution channel must be a source host enrich already monitors or a scheme implemented in camp-tools' release-channel adapter table (first adapter: Open VSX). The table is the fence; widening it is a reviewed code change, not a per-vendor judgment.

**Why monitorability rather than open source.** Pointer-only listings need observability, not source access: if the registry displays a release, a machine must notice when it goes stale. Open source was a proxy for that; the adapter table is the thing itself. It also disposes of adjacent questions mechanically: hosted services distribute nothing and fail; closed-source tools with a monitorable channel pass, carrying full disclosure rendering. The claims anchor (source-repo-id) still requires a public repository.

**Costs accepted.** Every future browse facet or sort owes utilities an explicit answer (the kind flag makes the default exclusion cheap), and the closed-source case's release row depends on the adapter existing before the listing does.

## D29: Composer requirements are a translation of the author's declaration

**Decision.** packages.json links each package to the other camp packages it needs (camp-tools#51): the parent package for a subplugin of a third-party parent, and every `$plugin->dependencies` entry that names a plugin camp serves. The constraint is the exact list of the dependency's served versions whose recorded `$plugin->version` meets the declared minimum, regenerated on every publish. Dependencies Moodle bundles on a supported branch are omitted; ones camp does not serve, or serves only below the declared minimum, are omitted and noted in the publish log. The declared dependencies also ride in `extra.camp.dependencies`. A `--no-requirements` switch turns the linking pass off without a code change.

**Why translation, not policy.** The dependency data is the author's own declaration, which Moodle already enforces at upgrade; camp rewrites it into Composer's grammar the same way it rewrites versions, licences and branch support (D6, D7). The author changes the outcome by editing version.php. The parent requirement is the one inference camp adds: Moodle derives a subplugin's parent from its type, and camp states that derivation as a requirement. Composer installs in dependency order (moodle/composer-installer v1.2.2) and refuses early what Moodle would refuse later. HQ has not defined a mapping from version.php dependencies to Composer; this is camp's translation, offered on moodle/composer-installer#4, and it yields to an HQ-defined convention if one appears. That is what the switch is for.

**Costs accepted.** On a Composer-managed site, Composer becomes the manager of a dependency it did not previously know about, replacing a hand-installed copy in place. A dependency's package rename (D6, first-maintainer change) propagates to every dependent's next `composer update`, which removes and reinstalls the plugin directory. A declared minimum no served version meets produces no requirement, so the install succeeds and Moodle's upgrade refuses, as today.

## D30: Phase-2 signing covers what installs, with windows sized to the operator

Decided 2026-09-25, after asking the community (Matrix) and checking what apt,
dnf, Packagist and Notary do. Every publish signs the tree with the online keys
the steward root lists (camp-tools#47 phase 2):

- **Targets are what a client installs, not the website.** The site's
  machine-readable files (`packages.json`, `security-advisories.json`,
  `index.json`), hashed at publish, plus every ledger release installation
  metadata serves — exactly the set `camp composer` emits (tier 2 or higher,
  not delisted, not revoked) — named by its path under the artifact host.
  The hash is the ledger's, the value verification produced by rebuilding
  the tag; the byte length comes from the archive audit's HEAD of the stored
  object. The 6,000 browse pages are not targets: nothing installs them.
- **Windows: timestamp 14 days, snapshot 30, targets 90, root as set at the
  ceremony.** The timestamp is both the freeze-attack bound and the
  availability budget. Publish runs twice daily, so the window is ~28 missed
  runs of slack; the dead-man's switch fires ~30 h after a missed run, which
  leaves ~12 days to repair before verifying clients go dark. Debian's rolling
  suites use 7 days, Notary shipped 14, dnf and Packagist enforce nothing; a
  shorter window buys little while the pipeline is young and costs a weekend
  outage. The windows are parameters of `camp tuf sign` set from the publish
  workflow, so tightening is one commit in camp-index; shortening takes full
  effect only after the last long-window timestamp expires. Constraint
  enforced: timestamp <= snapshot <= targets.
- **Layout follows the root's `consistent_snapshot`.** Targets and snapshot are
  served as `<version>.<role>.json` beside unversioned copies, root as
  `<version>.root.json`, timestamp unversioned. ZIPs on the artifact host are
  not hash-prefixed (they are immutable, compliance-locked objects), so the
  phase-3 client disables target hash prefixes. Version numbers continue
  across runs: publish fetches the live metadata before signing.
- **Expired metadata on the client (phase 3, recorded here so it is not
  re-decided):** follow apt. Keep working from the last verified metadata, say
  loudly that it is stale, refuse only new metadata that fails verification.
  Mirrors carry the metadata unchanged; a client may be pointed at several
  and take the freshest valid copy.

## D31: Composer libraries are built by the registry, from the lock file, on request

**Decision.** A release whose `.camp/listing.yml` says `build: composer` is built as the tagged tree plus `vendor/`, which the registry installs from the tag's `composer.lock` (camp-tools#93). The install is from the lock only, with no dependency resolution, with Composer scripts and plugins disabled and dev packages left out, at one Composer version that camp-tools pins by checksum. Every locked runtime package must be of type `library`, from a public github.com repository at a full commit SHA. Moodle itself and `moodle/composer-installer` are never bundled. After the install, each library's files are compared with `git archive` of its repository at the locked commit, and anything else under `vendor/` must be a file Composer generates. The release record stores the Composer version (`build: {composer: ...}`), and every later rebuild uses the recorded build. Without the key, D2 applies unchanged.

**Why build, not accept an upload.** A plugin with runtime Composer libraries cannot serve one tag to both Packagist, which wants no `vendor/` in the tag, and camp, which builds from the tag alone. The Moodle Marketplace takes the author's ZIP. camp states that an artifact is public source that anyone can rebuild, and an uploaded ZIP would turn "verified" into "as received". A lock file pins each library to a commit in a public repository, the same footing the plugin's own tag stands on, so the registry can do the install itself and keep the statement true: every file in the ZIP is the tagged source, a library file equal to its public repository at a pinned commit, or autoloader output that the pinned Composer derives from the lock.

**Why opt-in.** A `composer.lock` does not say that its contents are meant to ship. When this was decided, three published plugins had a lock file and no `vendor/`. Their locks listed no runtime library, or Moodle's installer, or Moodle itself. Committing `vendor/` stays supported; four published plugins did so.

**Costs accepted.** These builds need getcomposer.org and the libraries' repositories to be reachable from the author's release run until the ZIP is archived. After that the archive holds the artifact and it is not rebuilt (camp-tools#92). The files Composer generates differ between Composer versions, so a version change in camp-tools changes what new releases hash to; each record names the version it was built with. The install runs on the PHP of the machine that builds, 8.3 on the GitHub runner image today, and Composer refuses a lock whose libraries need a newer PHP or an extension that machine does not have. The test build in camp-tools gives the same files on PHP 8.3 and on PHP 8.5. Libraries hosted outside github.com, private packages, Composer plugins and scripts, and other build steps (npm, author scripts) are refused.

## D32: An advisory says what it is, carries what a Moodle site needs, and may name a plugin the registry does not list

**Decision.** An advisory record has a `kind`, `security` or `withdrawal` (camp-tools#98). A record without it is `security`, and a withdrawal always revokes. The kind changes how an advisory is worded on the site and in a client, never who is told: a client warns every site that has an affected version installed, wherever the site got the plugin. In `security-advisories.json` and the `/p2/` files each record keeps Packagist's keys unchanged and gains a `camp` object (camp-tools#97): the kind, the range and the fixed version as the record wrote them, the `$plugin->version` of every ledger release inside the range and of the fixed release, and whether the advisory revokes. An advisory may name a component that has no index entry (camp-tools#100). Its record says `unlisted: true`, names its sources in `references`, cannot revoke, and is published under `camp/moodle-<component>`.

**Why the range as written, and numbers.** The feed's `affectedVersions` is rewritten for Composer (`=v5.2-r1` goes out as `=v5.2-patch1`), and a Moodle site has the release string the plugin declares. A client matching the rewritten range missed two of the twelve advisories published when this was decided. A release string is whatever the author typed and may be absent. `$plugin->version` is what Moodle itself compares, and the ledger has it for every release the registry published.

**Why a list of numbers, not bounds.** Every number in the list is a release the registry published and found inside the range, so a match on it is never wrong. A pair of bounds taken from the ledger cannot reach releases from before a plugin joined, which is where the ledger is incomplete. An open bound below the fixed release's number is wrong for a plugin with two release lines: mod_questionnaire 4.4.2 has a lower number than 5.3.1 and is not affected by the advisory that 5.3.1 fixes. A client that does not find its number in the list falls back to the range as written. The Python matcher and tool_camp's PHP matcher are tested against one shared file of cases, `tests/fixtures/advisory-matcher-vectors.json` in camp-tools.

**Why plugins the registry does not list.** Sites run them, and the client matches the feed against everything installed. When this was decided, 649 of the 3,676 components on the Moodle Marketplace had no index entry. Such an advisory has no ledger, no source verification and no plugin page behind it, so the bar is in the procedure (runbooks/advisories.md): it rests on the maintainer's or vendor's own publication, or on the security team's reading of the code, never on a report alone. The marker exists because a mistyped component looks exactly like an unlisted plugin, and its advisory would warn no one.

**Costs accepted.** `composer audit` knows nothing of kinds and reports a withdrawal under the heading "security vulnerability advisory", so the title has to say what it is. It reports only for packages in `packages.json`: an advisory for a plugin below Tier 2, or for one the registry does not list, reaches a Composer-managed site only through tool_camp. An advisory with no ledger releases behind it is matched by release string alone. When an unlisted plugin is later listed, its advisories move to the maintainer's package name.
