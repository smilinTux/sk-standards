# Changelog

All notable changes to `sk-standards` are documented here. The format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

## Versioning: read this before looking for a version number

**This repo has no releases, no tags, and no SemVer line.** `git tag` is empty (verified
2026-08-14) and there is no packaging manifest to carry a version string, because there
is nothing to package: `sk-standards` ships documents, reference configs, four scripts,
and two reusable GitHub Actions workflows. See
[SOP.md section 9](SOP.md#9-maturity-tier--version-reference).

Consequently:

- **The identity of a given state of this repo is its commit SHA.** Entries below are
  keyed by **date and SHA**, not by SemVer, because inventing version numbers after the
  fact would be a claim with nothing behind it.
- **A merge to `main` is the release.** Consumers call the reusable gate as
  `uses: smilinTux/sk-standards/.github/workflows/docs-check.yml@main`, and the workflow
  defaults `standards-ref: main`, so a change here reaches every consumer on their next
  CI run with no action on their part.
- **Adding a tag is a fleet decision, not a repo decision**, because consumers would
  start pinning to it. Do not create one casually.

The `0.1` in the seed commit's subject line was a label in prose, never a tag.

---

## [Unreleased]

- 2026-12-02: `AGENT_INSTRUCTIONS_STANDARD`: `AGENTS.md` is the only agent instructions file
  for every agent, host and repo. No `CLAUDE.md` at user level either (`~/.claude/CLAUDE.md`
  and its `@~/AGENTS.md` shim are retired). New section 1.1: every host sets Claude Code's
  built-in `cc-plugin-agents-md` option `instructionFiles` to `claude-md-and-agents-md`
  (the default skips every `AGENTS.md`, the global one included, whenever a `CLAUDE.md`
  exists up the tree), and work roots outside home (`/srv`, `/mnt`, `/tmp`) get an
  `AGENTS.md` link from a systemd-tmpfiles entry, because the plugin walks up from the
  working directory only. Repo `CLAUDE.md` files are folded in when the repo is next
  touched. Host migration table and per-host checklist added.

- 2026-12-02: `BACKUP_AND_RETENTION_STANDARD` section 6, endpoint backups (laptops and
  workstations, Windows with WSL included): one bucket and scoped key per device,
  client-side encryption, the device runs backup and `forget` only while `prune` runs on a
  trusted server, a 30-day bucket version window so a compromised device cannot erase its
  history, catch-up scheduling with a filesystem snapshot, a 36 h server-side staleness
  alert, restricted secrets files, and a hash-compared restore test from another machine.
  Reference implementation: skstacks `v1/ansible/optional/skbackup/clients/windows-wsl/`.
  The compliance checklist moves to section 7 and gains the endpoint items.

- 2026-11-26: README "Public sites" now states the full floor for `<name>-skworld-io` sites
  (house style, docs viewer, required diagram, social card and metadata) and two rules
  learned from skstacks.skworld.io going stale: facts on a site are generated from the
  source repo by a generator that fails loudly on missing inputs, and scheduled site jobs
  are checked for failures and for GitHub's 60-day inactivity disable.

- 2026-11-14: `skworld.module.schema.json` `content_repo` gains `remote_env` and `dest_env` (node env
  vars holding the clone URL and destination). The live skos skbrain pack already used both and failed
  the schema's `additionalProperties: false`. The pack example and the module contract standard now
  show the generic `skbrain-ops-example` canon (`marker: skbrain.yaml`, `syncthing: false`).

- 2026-11-14: new `FRAMEWORK_AND_INSTANCE_STANDARD`: the framework/instance rule that skstacks,
  skrsi and skbrain follow (public tagged framework, one private instance per estate pinning it as
  `framework/`, a generated template, a fail-closed scrub check) and the estate wall on a shared forge
  (per-estate teams, no agent org owners, no cross-estate credentials). The ITIL and module-contract
  standards now name the estate's canon (`skbrain-ops-<estate>`) instead of one `skbrain-ops`.
  SOP standards count 33 -> 34.

- 2026-11-12: new `CALLER_IDENTITY_HEADER_STANDARD`: the attribution headers every `sk*`
  caller adds to its existing skgateway request (`x-app`, `x-sk-card-id`,
  `x-sk-caller-agent`, `x-sk-caller-session`), with value formats, omit-never-guess and
  no-extra-call rules, and skgateway code citations at `762ac1a` showing why
  `x-agent-id`, `x-session-id` and `x-sk-service` are routing headers that must not be
  added for attribution. Headers go to skgateway only (origin of `SKGATEWAY_URL`), the
  session id is minted lowercase hex per session or daemon work cycle, and P3.5 strips the
  two new headers before any caller sends them. The "is this the gateway" check compares parsed scheme,
  host and port, and an inherited non-hex `SKFLEET_SESSION_ID` is hashed by an exact,
  reproducible rule (pseudonymous, not anonymizing). SOP standards count 32 -> 33.

- 2026-11-12: new `SYNCTHING_IGNORE_STANDARD`: the shared sovereign folder's ignore rules
  live in one synced `.stignore-shared` and every node's `.stignore` is a three-line shim
  that `#include`s it, because Syncthing never syncs `.stignore` and per-node copies drift
  (one node lacked a `/secrets` rule another had; per-host daemon outputs produced about ten
  conflict copies a day). Defines what is shared vs node-local, the five rule classes
  (never-replicate secrets, per-host runtime state, derived outputs, locks, caches), the
  worker allowlist variant (secret rules above the first `!`, closed by a catch-all `**`,
  no include), how to add a rule (edit the shared file once), the install order (a missing
  shared file errors the folder, so it is written first and an existing `.stignore` is
  never overwritten), and conformance checks C1 to C5 read from the daemon's effective
  rules (`/rest/db/ignores`) with a file fallback. Reference implementation: skcapstone.
  A "considered, not shared" list records the old-template rules deliberately left out.
  No validator ships here: the checks need a node, so they are specified, not implemented,
  in this repo.

- 2026-11-10: new `APPLICATION_ACCESS_SSO_STANDARD`: application access through the
  estate IdP is granted by group membership only, fail closed. `skadmin` (admin
  everywhere) and `skuser` (an optional baseline bundle, never admin), per-app
  `app-<app>-admins` and `app-<app>-users`, one declared access mode per app
  (`admin-only`, `app-groups` with `in_baseline`, `any-account`, `public`), the IdP's own
  admin group reserved, the domain-wide catch-all bound to `skadmin`, OIDC role maps
  generated from the same declaration, the fixed `sktest-*` test-account set (MFA bypass scoped to
  a marker group, per-stack recipe) with a paired allow and deny release probe, lifecycle rules, and conformance checks C1 to C13. Distilled from a
  live audit where an unbound catch-all provider admitted every authenticated account.
  Cross-linked from `SKWORLD_AUTHORIZATION_STANDARD`, `UNIFIED_INGRESS_STANDARD` and
  `IDENTITY_NAMING_STANDARD`. No validator ships here: the check needs a live IdP, so
  it is specified, not implemented, in this repo.

- 2026-11-07: new `AGENT_INSTRUCTIONS_STANDARD` plus `templates/AGENTS.template.md`:
  every repo has exactly one agent instructions file, `AGENTS.md` at the root, and no
  `CLAUDE.md` (Claude Code reads `AGENTS.md` natively and skips it when a `CLAUDE.md`
  sits next to it) or other tool-specific copy. Eight required sections in a fixed
  order, a migration table, and a compliance checklist. `scripts/docs_check.py` tier 1
  now prints advisory warnings for a missing `AGENTS.md` or a forbidden tool file; they
  never fail the build until the rollout ends, and the self-test proves both. This repo
  gains its own `AGENTS.md`. `SK_REPO_DOC_STANDARD` section 1 points to the new standard.
- 2026-11-06: new `SKMEMORY_NODE_CONFIG_STANDARD` plus
  `reference/skmemory-node-config/diagrams/` (three Archify companions with JSON
  source): one owning file `~/.config/skmemory/pg.env` (700/600) with
  `environment.d/skmemory.conf` as a symlink to it, the acting agent declared in
  `environment.d/10-skagent.conf` (all four selectors, `SK_DEFAULT_AGENT` is the
  real declared default, there is no implicit one), shells deriving both via
  `_sk_derive`, the normative rule "derive, never paste", and runnable
  verification. Distilled from the 2026-11-06 nor-estate finding of skmemory
  serving a template store with keyword-only search while reporting nothing wrong.
- 2026-11-06: `ARCHITECTURE_AND_DATAFLOW_STANDARD`: add a "Required for every
  `-skworld-io` site repo" subsection under "Interactive companion diagrams",
  making `diagrams/<name>.architecture.json` (plus its generated, committed
  `diagrams/<name>.architecture.html`) a required artifact for every site repo,
  with `dataflow`/`workflow` companions optional, linked from the site's nav and
  its docs index, and bound to the rule that the Archify JSON must not
  contradict the service repo's mermaid docs. Adds the new authoring guide
  `standards/archify-diagrams.md` (schema essentials, the exact pinned local
  regeneration command against `tt-a1i/archify` tag `v3.2.0` commit
  `208acba8d412335185b2056fedf54b3405df43fb`, note that this is not the
  unrelated npm package of the same name, the `smilinTux/.github`
  `archify-build` reusable workflow call, and the review checklist row) and the
  template `templates/site/diagrams/example.architecture.json` (placeholder
  values, `example.test` only). Bumps every "27 standards" count in `SOP.md`
  (including the `docs-evidence` self-check) and the README hub table to 28.

- 2026-11-06: `ARCHITECTURE_AND_DATAFLOW_STANDARD`: add an "Interactive companion
  diagrams" subsection right after the mermaid/draw.io tooling table, and an Archify
  column to that table. Mermaid stays canonical and mandatory; an Archify view is an
  optional, derived artifact for an app's `-skworld-io` site and onboarding pages,
  with its JSON source and self-contained HTML both committed (`docs/diagrams/` in
  the code repo, `diagrams/` in the site repo), regenerated in the same PR as the
  mermaid it derives from (Archify's mermaid-input mode), never shipped as a bare
  HTML with no JSON source, and with its update-check network call disabled. Adds
  the matching one-line rule to `SK_REPO_DOC_STANDARD` section 3 and an optional line
  to `templates/SOP.template.md`'s Architecture section.

- Roster reconciliation against measured behaviour (chi card-event census,
  30 days to 2026-09-18): fold the dissolved Tank seat into Operations with a
  record of where every duty went (skcapstone PR 751); add per-writer
  permitted and prohibited verb tables so boundaries are checkable instead of
  prose; add an automation-writers table assigning an owning seat to every
  measured writer identity, including the nonconformant `jarvis` identity the
  fleet rotation still writes under (12,230 events, 4,487 after ADR-0006);
  add a Seraph metric section and re-baseline the Operations section (1,166
  cycles, zero dispatches, freeze store absent on all five hosts); update the
  runtime placement table to the measured unit and timer state; reduce
  `check_lifecycle_seat_alignment.py` to the five canonical seats so the gate
  passes again (it has failed against skcapstone main since the fold landed);
  and stamp the Tank amendment on ADR-0006.

- Card `20a637fe`: require every Jarvis emergency lifecycle operation to enter
  through SKCapstone's signed, exact-action Casey-direction gateway.

- Card `20a637fe`: limit lifecycle roster measurement to SKCapstone,
  SKDashboard, SKWorld, and the supporting sk-standards repository.

### Added

- `standards/OBSERVABILITY_AND_SCHEDULING_STANDARD.md` section 5, worker liveness. A
  long-running worker that buffers its output until completion is indistinguishable from a
  hang, so liveness, progress and disposition become three separate signals: a beat carries a
  monotonic progress token rather than a bare pulse, a wrapper beat may never populate
  progress, and blocking is self-reported from a closed vocabulary instead of inferred from
  silence. The load-bearing rule is that beat absence is a telemetry fault and never actuates:
  any release or reap additionally requires host-local systemd or cgroup negative proof plus an
  exact owner and revision fence, stated as the invariant that no lease state is derived from
  beat evidence alone. Cross-host timeouts must come from measured p95 rather than intuition,
  because measurement on the chi cluster gave a Syncthing p95 of 292.3s with an observed
  skipped window over 40 minutes and generations that vanished in transit, against which a
  120s timeout manufactures false worker deaths as routine behaviour. Evidence and reference
  implementation: `.skcapstone/docs/WORKER-BEAT-PROTOCOL.md`.

- `CODING_LANES_STANDARD` R6 and `SERVICE_UNIT_STANDARD` section 3: a worktree isolates FILES,
  not RUNTIME. The existing worktree-per-task rule prevents file conflicts and nothing else, so
  every failure it does not cover kept happening: on 2026-08-29, with skgateway's user unit
  pointed at the shared checkout, an `npm install` mutated the running service's dependency tree
  with no deploy step, five restarts across three branches each silently redeployed whatever was
  checked out, returning that tree to `main` would have dropped a merged routing fix on the next
  restart, and a second gateway started from a worktree collided with production on port 18781.
  R6 now requires per-worktree dependencies (never a shared or symlinked `node_modules`), a
  distinct port per listener, removal plus prune of a merged worktree, and one editor per file.
  `SERVICE_UNIT_STANDARD` gains the matching rule that a path named in `ExecStart` IS production
  and MUST sit on a release ref, because a `git checkout` in a tree a unit points at is a deploy
  nobody reviewed. The estate is currently non-compliant: 16 user units across 6 shared trees
  run from a checkout agents branch in.

- Card `20a637fe`: accept and activate the six-seat software lifecycle for
  SKCapstone, SKDashboard, and SKWorld. Niobe dispatches, Link integrates,
  Mero oversees, Seraph verifies, Tank releases and installs, and ATLAS handles
  bounded operations. All use `sk-codex-mid`, SKMail startup and polling,
  bounded beats, safe retirement, and notify-only routine gates. Jarvis remains
  Casey's assistant outside recurring lifecycle work with emergency tools.

- Card `2d2a6d4d`: add SKRSI to the ecosystem index using its canonical name,
  SK Recursive SELF Improvement, where SELF means Systematic Evaluation,
  Learning, and Feedback.
- ADR-0006 (Proposed, card 8d5404ca): the dispatcher handoff. Niobe takes
  exactly the existing Fleet Dispatcher authority from Jarvis; Tank owns
  release/install mechanics and behavioral deployment evidence; Seraph is
  verification-only with no merge, dispatch, or actuation; Link holds
  evidence-bound technical arbitration with ambiguity escalation to Chef;
  Jarvis's withdrawal to Casey personal-agent duties is gated on a hashed,
  append-only handoff record (shadow parity, zero BLOCKED findings, no
  Jarvis-cited authority, signed Chef or ITIL acceptance). ATLAS stays frozen
  and last. Acceptance requires architecture review before implementation.
- `INFERENCE_FEDERATION_STANDARD` amended twice from fleet measurement. The restart-versus-SIGHUP
  rule was scoped to "the reference implementation" but verified only against the Node repo, and
  "skgateway" names four different things in the current fleet, one of which is an unversioned
  single-file Python service answering on the same port under the same name in no git repository
  at all. The rule now names the Node implementation and the collision is stated as a hazard.
  Separately, subscription-bound upstreams are now distinguished from API-key ones: both are
  estate-private, but only the subscription-bound half requires a human login inside the new
  estate and therefore blocks bootstrapping it remotely.
- `standards/INFERENCE_FEDERATION_STANDARD.md`: how estates share GPU capacity without
  sharing spend. Separates a private subscription lane from a federated pool lane that holds no
  paid credentials, chooses mesh over a central pool because routing priority is a local policy
  decision, and makes pool membership static so the health/quarantine layer (not a config edit
  plus a gateway restart) answers who is online. Also splits the three unrelated things sold as
  "free": open endpoints and genuine free tiers are allowed, web-session replay is forbidden
  because the credential at risk is a personal account rather than a capped key, and free-tier
  eligibility is governed by data class rather than cost, since free tiers are paid for in
  training data and a cost-ranked router cannot tell a public corpus from a soul file.
- `standards/SITE_AND_HOST_NAMING_STANDARD.md`: how sites and hosts are named, the layer
  below the `IDENTITY_NAMING_STANDARD` fqid grammar. Replaces the geography-plus-increment scheme
  (`nor`/`chi`/`chi2`) with a closed three-character vocabulary claimed in a registry, and names
  **the incrementing site** as the anti-pattern. Its load-bearing rule is that a site's name and
  its addresses change on separate schedules: CMDB CI ids are keys rather than labels, so renaming
  a CI is a delete plus a create that destroys the folded event log, which disqualifies bulk
  renaming and makes alias-first the only adoptable migration.
  Federation is explicit: the site vocabulary is **estate-local by design**, so every estate
  having its own Zion is correct rather than a collision. A site code MUST NOT be respelled on
  federation (that would re-propose the local/federated split `IDENTITY_NAMING_STANDARD` §3
  overruled); cross-estate reference uses the fqid, whose `<operator>.<org-domain>` segment is
  already the estate discriminator. Registries declare an `estate` and resolvers key sites by
  `(estate, code)`.
  Hostnames are bare (`zioap01`) and identical in every estate: the estate lives in the
  resolution suffix and the fqid, never in the host label, since inside an estate a marker
  carries no information. Each estate therefore owns its resolution namespace, which
  Tailscale enforces for free (a shared device resolves only as `<host>.<tailnet>.ts.net`,
  never by short name). `zio` is reserved and automatic per estate;
  Adds the bridge-node topology that makes that namespace rule usable: estates federate
  through a small enumerated set of user-owned bridge nodes rather than a full mesh, carrying
  an application-layer exchange rather than general reachability, listed in the registry as
  the estate's whole federation surface. Cost is N(N-1) one-time shares and does not grow with
  machine count. Keeping bridges user-owned also sidesteps the one behaviour Tailscale's docs
  leave unanswered, whether a tag-owned node can reach a user-shared machine.
  every other code is claimed only when a site exists to claim it.
  Estate identity defaults to an operator segment under a shared org-domain
  (`cakjr.skworld.io`), not a purchased domain: the PGP primary key is the root identity and
  the domain is a bound label, so sovereignty lives in the key, not the suffix. The cost is
  paid explicitly instead of assumed, via a required permanent non-revocable delegation, with
  `IDENTITY_NAMING_STANDARD` section 2.6 dated aliases as the documented exit. Estate tags are
  `[a-z0-9]{2,12}` with no hyphen so the first hyphen in a hostname is always the delimiter.
  Adds the account rule the estates already follow: a shared ops account NAME is fine, shared
  CREDENTIALS are not, since one compromise would otherwise cross every estate at once.
- Card f0c63c2a adds the backward-compatible v1.3 control-plane discovery
  facet, a public synthetic example, negative controls, and a CI contract gate.
- `standards/AUTONOMY_STANDARD.md` plus `reference/autonomy/actuation-surfaces.json` and
  `scripts/check_actuation_registry.py`: the framework placeholder for the autonomy layer,
  created first under the accretion model so its six constituent standards can land as
  individual PRs that each flip their own row. Read as a set, the other eighteen standards
  all govern nouns; none says what must be true before the estate acts. Two live
  consequences of that gap, found by direct read on 2026-08-25: `skoperator decide --approve`
  wrote a record and stopped, with no code anywhere re-reading a resolved decision, so every
  escalated proposal was a dead end; and the freeze covered neither of two actuation surfaces
  that could act with no gate at all. The registry makes kill-switch coverage a checked
  property, and it ships with both ungoverned surfaces honestly listed, because a standard
  that is green on day one by omission is worse than no standard.

- `proposals/APPLICATION_IDENTITY_AND_CAPAUTH_KEY_MANAGEMENT_BLUEPRINT.md`: a
  review-only, non-normative proposal for stable application identities,
  keyless-by-default workload identities, purpose-bound credential slots,
  human-rooted authority provenance, opaque custody references, and a
  boundary-based test for when another durable key is justified. Architecture
  review amendments distinguish the five-class fqid grammar from registration
  metadata and capability-ceiling classes, scope the keyless model to SKLegal
  with SKGateway as a migration target, and derive two current durable
  credentials instead of using a fixed identity count.
- `standards/SKWORLD_AUTHORIZATION_STANDARD.md`: one PDP (`capauth.authz.decide`), many
  thin PEPs, and the load-bearing rule that **route coverage, not shadow soak, is the
  enforce-safety criterion** (shadow mode structurally cannot see an unmapped route, so
  "divergence == 0" is necessary and never sufficient). Authored 2026-08-06 on
  `feat/module-manifest-v1.2-install-knowledge-facets` and never merged, so it was
  invisible to anyone reading this repo while three other standards already cited it.
  Landed here reconciled against what shipped in the meantime, see Changed below.
- `standards/MCP_TOOL_OWNERSHIP_STANDARD.md`: one owning repo per MCP tool name, thin
  delegates that never reimplement (nor re-authorize), drop preferred over delegate, and
  the domain-assignment rule for new tools. Same provenance, same reconciliation.
- `SOP.md`: four new `docs-evidence` checks guarding the claims this change introduces:
  the standards count, the absence of an `authz` facet in the shipped module schema, the
  schema version the authorization standard cites, and a guard that no standard
  reintroduces the deprecated `operator:`-prefixed subject spelling as canonical.
- `SOP.md`: the 9-section operational SOP required by
  [`SK_REPO_DOC_STANDARD` section 2](standards/SK_REPO_DOC_STANDARD.md), with the
  architecture mermaid diagram, a "Start here" index of the five entry-point files, the
  full reference for both reusable workflows and all four scripts, a Symptom-to-Check
  troubleshooting table, and a `docs-evidence` block of hermetic checks (16 as of this
  entry, see the Added bullet above).
- `SECURITY.md`: threat model, reporting channel with a 72 hour acknowledgement SLA,
  in and out of scope, supported-refs table, and safe harbour. Names the supply-chain
  surface honestly: this repo's validators and reusable workflows execute inside other
  repos' CI at `@main`, docs-check tier 3 runs commands authored in the consumer's own
  `SOP.md`, ci-gate-check pip-installs into the consumer's runner, third-party actions
  are tag-pinned rather than SHA-pinned, and the gitleaks binary is fetched without
  checksum verification.
- `CONTRIBUTING.md`: branch model, commit convention including the `Co-Authored-By`
  trailer, what actually gates a merge, and the extra bar for changing the gate (whose
  blast radius is every consumer repo).
- `CODE_OF_CONDUCT.md`: Contributor Covenant 2.1, extended with the conduct rules a
  standards repo needs (a standard is a tool and never a cudgel; never weaken a check to
  make your own work pass; the standard is allowed to be wrong, but not to be ignored
  silently).
- `.github/workflows/docs-check-self.yml` and `.github/workflows/ci-gate-check-self.yml`:
  **the repo that hosts the gates now runs them against itself.** Both
  `docs-check.yml` and `ci-gate-check.yml` declare `on: workflow_call:` and nothing
  else, so neither ever self-triggered; a grep of every YAML file on `main` on
  2026-08-14 found the only `docs-check.yml@` and `ci-gate-check.yml@` references
  anywhere in the repo were comments in those workflows' own headers. Each new file
  calls its gate by the local `uses: ./.github/workflows/<name>.yml` path,
  `docs-check` at `tiers: "1,2"` and `ci-gate-check` at its `soft-fail: false` default.
- `README.md`: a "This repo, held to its own standard" block linking the required doc
  set and stating the T0 tier, so the hub does not orphan its own docs
  (`SK_REPO_DOC_STANDARD` section 1.5).
- `docs-lint.yml` now lints the new root documents too: the five files are added to the
  lychee offline link check, the `check_fences.py` invocation, and the `paths:` filters.

### Changed

- `standards/SKWORLD_AUTHORIZATION_STANDARD.md` was reconciled before landing, because it
  predates three standards that have since been ratified:
  - **Subject spelling now defers to `IDENTITY_NAMING_STANDARD`.** The draft resolved
    subjects as `operator:<device_fp>` and `<agent>@<operator>.<realm>`. The former is
    listed in `IDENTITY_NAMING_STANDARD` section 2.5 as a **deprecated legacy shape**
    aliased to `device:<fingerprint>`; the latter names a segment (`realm`) that grammar
    does not have. Both were corrected, and the constraint that `decide()` stays a pure
    exact matcher (that standard's section 2.4) is now stated where the lifecycle
    resolves the subject.
  - **The guest subject class is now recorded as an OPEN GAP rather than asserted.** The
    draft used `guest:<invite_id>`, which the `IDENTITY_NAMING_STANDARD` section 1 regex
    rejects. Until that standard defines a guest class, a subapp must bind the guest to a
    real enrolled subject or handle the invite as a self-auth route, never invent a local
    spelling and persist it as a decision subject.
  - **The `authz` module facet is now marked PROPOSED, not available.** The draft
    described it as an optional facet of "contract v1.3". The shipped schema is **v1.2**
    with `additionalProperties: false`, so a manifest declaring `authz` fails validation
    today. Landing that text unqualified would have documented a facet nobody can use.
  - Added the `TESTING_AND_CI_STANDARD` section 6 tie (a coverage gate that is skipped or
    soft-failed is not coverage evidence), the MCP-tool-handler-as-PEP case, a Related
    standards section, and the Apache-2.0 footer the other standards carry. The
    out-of-repo design note is now labelled as such instead of reading like a repo path.
- `standards/PROVENANCE_AND_MUTATION_STANDARD.md` and
  `standards/IDENTITY_NAMING_STANDARD.md`: four references to
  `SKWORLD_AUTHORIZATION_STANDARD` were plain code spans rather than links, because the
  target did not exist on `main`. They are now real relative links.
- `README.md` and `ECOSYSTEM.md`: both new standards indexed in the hub table and in the
  "Start here" question list. An unlinked standard is nearly as invisible as an unmerged
  one, and the `docs-evidence` block already fails the build on a standard the README
  does not link.
- `SOP.md`: the standards count corrected from 15 to 18 in all five places it is claimed
  (it was already stale by one before this change), and the troubleshooting row about the
  diverged local checkout rewritten, since the two standards it called unmerged are no
  longer unmerged. That branch holds nothing else `main` lacks: the module-manifest v1.2
  work it is named for reached `main` by another route, and its remaining files are stale
  copies of documents `main` has since rewritten.

### Fixed

- `standards/PROVENANCE_AND_MUTATION_STANDARD.md` section 1: the `actor.id` row permitted
  the `capauth:` wire form as a legal stored value, contradicting
  `IDENTITY_NAMING_STANDARD` section 2.1, which makes that form a DEPRECATED alias that
  "MUST NOT appear in a policy-decision subject or a device record", and contradicting
  that standard's own Related standards cross-reference, which names this exact field:
  "`actor.id` MUST carry the fqid form defined here, never the deprecated `capauth:` wire
  alias". Both documents were ratified 2026-08-14, so the estate has carried two ratified
  rules for one field ever since, and the ambiguity is live in code: SKGateway bakes a
  `capauth:` URI into its builtin agent registry and strips the scheme by regex when
  building a policy-decision subject. The naming standard's rule stands. This row now
  matches it. Found by the read-only estate review under card `b298a763`.
- `standards/SKWORLD_MODULE_CONTRACT_STANDARD.md` section 1: a failed operator observe
  was told to "fail *safe* and report healthy". Reporting healthy when the sensor is
  broken is not failing safe, it is asserting a falsehood, and it masks the outage from
  everything downstream that trusts the condition. The intended property, that a broken
  sensor must not trigger remediation, is preserved by reporting `Unknown`, which the
  estate already has vocabulary for: `operator.conditions` resolve to
  `True` / `False` / `Unknown` in the module schema, and
  `ITIL_AND_RUNBOOK_OPERATING_MODEL_STANDARD` uses the same tri-state. The sentence also
  contradicted the fail-closed rule in `SKWORLD_AUTHORIZATION_STANDARD`. Found by the
  read-only estate review under card `b298a763`.

- The compliance gap the gate was built to catch: `sk-standards` was missing 5 of the 7
  documents its own `SK_REPO_DOC_STANDARD` section 1 requires
  (`SOP.md`, `SECURITY.md`, `CONTRIBUTING.md`, `CODE_OF_CONDUCT.md`, `CHANGELOG.md`).
  Tier 1 of `docs_check.py` would have failed this repo from the day it was written, had
  anything ever run it here.

---

## 2026-08-14

### Added

- **`TESTING_AND_CI_STANDARD` section 6, gate integrity**, plus `scripts/ci_gate_check.py`
  and the reusable `.github/workflows/ci-gate-check.yml`: a red bar on `main` is an
  **incident**, because a gate red for reasons nobody caused stops being read and a real
  failure lands invisibly beside it. Pin your linters, guard every publishing job, tell
  stale red from live red by timestamp, and alert on new breakage only. `audit` is the
  preventive half and `sweep` the detective half. (`d166d42`, PR #15)
- **`DOCS_FRESHNESS_STANDARD`**, plus `scripts/docs_check.py` and the reusable
  `.github/workflows/docs-check.yml` gate: three tiers (presence, changelog-on-code-change,
  and the self-verifying `SOP.md` `docs-evidence` block), with a built-in `--self-test`
  negative control. Companion `docs-evidence` stub added to `templates/SOP.template.md`.
  (`cf2d408`, PR #14)
- **`SERVICE_UNIT_STANDARD`** and its validator `scripts/audit-service-units.sh`: the
  restart-limiter rule `RestartSec x (StartLimitBurst - 1) < StartLimitIntervalSec`, the
  two-tier policy chosen by blast radius, `ExecStart` durability, and the recovery-script
  rules. Distilled from an incident where a `203/EXEC` unit reached 47,187 restarts and
  hung a GPU node twice for 13 hours. Reference drop-ins in `reference/systemd/`.
  (`8fae724`, PR #8)
- **Bounded output** section added to `SERVICE_UNIT_STANDARD`: a service that runs
  forever must not write forever. Cap container logs and journald, and verify the cap on
  the container, because a daemon default only applies to containers created after it.
  (`fb79a6a`, PR #13)
- **`PROVENANCE_AND_MUTATION_STANDARD`**: the Signed Provenance Envelope, the append-only
  mutation log, the reversal rule, and target-validation-before-mutation (grep is
  discovery, never targeting). Added in `91d8190` (PR #6) and ratified in `480b7fb`
  (PR #9).

### Changed

- `secret-scan.yml` now runs the **gitleaks binary** (8.28.0, pinned) instead of
  `gitleaks-action`. The action requires a paid license for organization-owned repos and
  exits before scanning a single byte; a fleet repo carried exactly that gate for
  months, permanently red and therefore ignored, while scanning nothing. Full history
  scanned clean on this date. (`1dfc8eb`, PR #10)

### Fixed

- `audit-service-units.sh` no longer reports clean on a scope it could not see. A
  validator that silently skips a scope produces a green result that certifies nothing.
  (`e462db5`, PR #11)
- Five broken relative links that were failing `docs-lint` on `main`. (`d6d2d71`, PR #7)

## 2026-08-13

### Changed

- `ITIL_AND_RUNBOOK_OPERATING_MODEL_STANDARD` section 5 (change management) gained
  scheduled state and the two-executor model. (`3561d26`)

## 2026-08-02

### Added

- `decisions/ADR-0001-skos-skharness-skcode-layering.md`: one engine, two planes, two
  front doors. Accepted, and written as an assertion of what ships rather than a plan.
  Ecosystem map updated alongside it. (`a66d8f8`, PR #5)

## 2026-07-31

### Added

- **`SKWORLD_MODULE_CONTRACT_STANDARD`** with manifest v1.1 and `skworld_module_api` v0:
  one capauth-signed `skworld.module.json` per subapp, with a UI facet and an operator
  facet, plus the registry and signing rule. (`9c61fe4`, PR #2)
- **`ITIL_AND_RUNBOOK_OPERATING_MODEL_STANDARD`**: the Incident, Problem, Change, and
  KEDB lifecycles drawn as mermaid and grounded in the shipped `itil.py`, with an
  explicit implementation-versus-diagram drift register. (`87c57f7`, PR #3)

### Changed

- Module manifest to **v1.2**: adds the optional install facet and knowledge facet as a
  strict superset of v1.1. JSON Schema and two worked examples in
  `reference/skworld-module/`. (`b797081`, PR #4)

## 2026-07-22

### Changed

- `SK_REPO_DOC_STANDARD` now requires a per-repo `PUBLISHING.md` runbook for any
  third-party app-store or plugin release channel, capturing the account, the signing
  cert, and the store's release API. (`ed073b0`)

## 2026-07-03

### Added

- **`BACKUP_AND_RETENTION_STANDARD`**: Grandfather-Father-Son rotation, the
  irreplaceable-versus-rebuildable split, integrity and free-space guards, off-box 3-2-1,
  and a tested restore path including index rebuild. (`90e6794`)
- **`OBSERVABILITY_AND_SCHEDULING_STANDARD`**: nothing scheduled fails silently and
  nothing inbound is lost. Every job wrapped, external inputs through one `gtd-ingest`
  sink, notify-do-not-nag alerting, and an on-demand status self-report as the evidence.
  (`597bb09`)
- `SK_REPO_DOC_STANDARD` **section 0: AI-first, then human-readable.** Docs are read by
  agents before humans, so optimise for deterministic structure and machine-parseable
  facts first. (`43f4c97`, PR #1)

## 2026-06-30

### Changed

- The repo-docs viewer became a default for every `*-skworld-io` static site.
  (`4353a6d`)

## 2026-06-29

### Changed

- `ECOSYSTEM.md`: added `skvault`, the secrets vault split out of `skingest`.
  (`ac00141`)

## 2026-06-28

### Added

- **`TESTING_AND_CI_STANDARD`** and **`SECURITY_DISCLOSURE_STANDARD`**: the cross-impl
  KAT and parity gate, the green-bar release gate, and honest-claims advisories with the
  mandatory experimental / unaudited posture statement. (`96f1afb`)
- **`CRYPTO_AGILITY_STANDARD`**: the agility thesis, self-describing suite ids and wire
  tags, capability advertisement with downgrade safety, how to roll to the next KEM or
  signature, and the named anti-patterns. (`8437e31`)
- **`UNIFIED_INGRESS_STANDARD`**: the one public `:443` rule, the Tailscale-Funnel and
  Cloudflare-Tunnel adapters, the Caddy-versus-Traefik choice, and the capauth-gate
  middleware. Copy-paste configs in `reference/ingress/`. (`e07be8a`)
- `ECOSYSTEM.md`: a navigable map of the whole `sk-pqc` family, with live edges solid and
  roadmap edges dashed. (`0730cd7`)
- `docs-lint` workflow: lychee relative-link check (offline) and mermaid fence balance.
  (`1d86c18`)

### Changed

- `SK_REPO_DOC_STANDARD`: front-end deployment tiers (Direct, Caddy, SKStacks) and the
  now-required SOP "Front-end / Exposure" subsection. (`b40b9cc`)

## 2026-06-27

### Changed

- Consistent repo naming (`sk-pqc-py` / `sk-pqc-dart` / `sk-pqc-rs`) across every
  repository link and cross-link. (`c3cc26c`)

## 2026-06-25

### Added

- Initial commit: `README.md`, `LICENSE` (Apache-2.0), `CRYPTOGRAPHY_STANDARD`,
  `SK_REPO_DOC_STANDARD`, `ARCHITECTURE_AND_DATAFLOW_STANDARD`, `VERSION_LIFECYCLE`, and
  the README and SOP templates. (`96a43f3`)
