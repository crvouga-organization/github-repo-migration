# Status: `crvouga` → `crvouga-organization`

**2026-12-12:** Ownership transferred; integration review remains open.
The [November rollback](rollback-2026-11.md)
is historical; its checklist and transfer direction no longer apply.

## Scope and preflight

- Moved all 106 personal repositories (95 public, 11 private), including five
  forks, four archives, the personal Pages repo and this migration repo.
  `KEEP=__none__` overrides the scripts' normal exclusions.
- GitHub confirmed that the enterprise (URL slug `crvouga`, display name
  `crvouga-enterprise`) owns `crvouga-organization` and the license is active.
- After the [November incident](history.md), a separate startup failure was
  resolved following payment. A fresh Ubuntu job succeeded, then 65 standard
  hosted jobs ran concurrently for 44 seconds and all succeeded. This proves
  at least 65, not the exact [published limit](lessons.md#actions-concurrency).
- The MacBook Air migration checkout holds the private snapshots, verification
  results and reference scan in `state/crvouga--crvouga-organization/`.
  The main checkout has a private copy of the records without working clones.

## Verification

- The pilot `adonis-todo` passed transfer and verification by repository ID.
- Transfers ran from 10:36 to 10:47 UTC. All 106 IDs, names, visibilities,
  archive flags and fork flags matched the destination inventory. The org now
  has 108 repositories including its existing Pages and test repos. None remain
  under the personal account. All 106 former URLs redirect. Do not recreate
  repositories at the old paths.
- Repointed 53 remote entries: MacBook Air 25, Mac Studio 10, MS-A2 11,
  MS-A2-2 7. Updated the local homelab source setting on all four machines.
  No working branches were reset. A historical Git backup was left untouched.
- Both [gig-log](https://crvouga-organization.github.io/gig-log/) and
  [match-three](https://crvouga-organization.github.io/match-three/) serve
  from the organization. GitHub repository redirects do not cover Pages;
  moving the personal Pages repository means the old site is not a forwarder.

## Integration rollout

- **December 12 checkpoint:** eight of 27 initial PRs merged, including the
  platform changes. A ninth merge fixed a publisher that failed to start on
  the default branch. The private index at
  `state/crvouga--crvouga-organization/published/manifest.tsv` records PR URLs,
  base and head SHAs, final patch checksums and credential gates. Use this
  index instead of the initial patches. Key by PR URL, not just repository:
  the follow-up has its own patch with a PR-number suffix.
- The PRs cover 19 active reusable workflow callers.
  The twentieth is archived. All 13 managed callers match the rendered OpenTofu
  template byte for byte. The platform patch updates deployment guards, inventory,
  fleet configuration and generated guides. Keep archived repositories archived.
- Enterprise defaults changed from write to read on 33 repositories. All 27
  tracked workflows across the 10 affected repositories with workflows declare
  permissions. Six inventory overrides were removed in the platform PR to avoid requesting
  the blocked default. Explicit permissions are not proof of successful CI.
- **Packages:** the profile badge showed 63, but authenticated and public REST
  inventories returned 62 personal containers and no other package types. All 62
  allowed anonymous manifest reads (60 `latest`, two other tags). All 63 private
  organization containers allowed authenticated manifest reads. Of 61 shared
  names, 31 had different `latest` digests. This was a read-only inventory
  before normal publishing resumed. Do not copy tags between namespaces.
- The platform check passed locally, including all 47 build/test tasks. Live
  health: 279 passed, 13 warnings (eight domain checks, four tunnels, one
  cancelled CI run), 11 skipped. All 23 image checks passed. This did not
  exercise future pushes, every tag, or an infrastructure drift plan.

## Remaining integration work

- Five standalone publishers lack `GHCR_PUBLISH_TOKEN` in both repository
  and inherited organization secrets. Before merge, provision a dedicated
  package-write token, not an admin or repository credential. Confirm existing dispatch tokens can publish and
  dispatch to the organization without changing npm scopes or GHCR owners.
- npm authentication returned `E401` on all four machines. Verify trusted
  publisher settings against the organization, workflow and environment before
  releasing. Local claim tests do not verify registry-side configuration.
- Seven drafts depend on one or both registry checks above. The Docker PR tag
  and high-severity test dependency audit failures were fixed. Passing PR
  checks alone does not establish permission to publish on the default branch.
- Twelve other drafts change only the OpenTofu-managed publisher. Verify the
  default branch against each rendered file after foundation sync before
  closing redundant drafts. Avoid triggering duplicate production releases.
- Three post-merge image publishes succeeded and reached deployment dispatch.
  The platform public URL check reported HTTP 502 from Pickflix. Check the
  replacement image, service readiness and recovery of cancelled deployment
  requests before treating the rollout as complete. Review
  redirects and non-executable references separately; do not bulk rewrite.
- The queue audit flagged 132 pre-move CodeQL entries and one older PR run.
  They were not cancelled. The CI audit did not establish green builds for
  every repo. The branch protection endpoint for `jukebox` matched the
  snapshot despite the branch summary reporting `protected: false`.
