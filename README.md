# NamShub: A Personal Audiobook Gateway

<table>
  <tr>
    <th>Home</th>
    <th>Favorites</th>
    <th>Player</th>
  </tr>
  <tr>
    <td><img src="assets/screenshots/namshub-home.jpg" alt="NamShub Home screen with last-listened multipart audiobook and saved position" width="240"></td>
    <td><img src="assets/screenshots/namshub-favorites.jpg" alt="NamShub Favorites screen showing audiobook covers and saved listening positions" width="240"></td>
    <td><img src="assets/screenshots/namshub-player.jpg" alt="NamShub Player screen showing audiobook artwork, part selection, playback controls and browser-local resume" width="240"></td>
  </tr>
</table>

*Owner-supplied screenshots of the NamShub interface. The Player screen explicitly shows browser-local resume; these images illustrate the UI, not proof that the staged cross-device synchronization candidate is deployed or that playback tests passed. Book cover artwork belongs to its respective rights holders.*

> Personal homelab project · Existing Windows implementation · Synchronization candidate under review · Raspberry Pi migration on hold

## Overview

NamShub is a personal audiobook project centered on a NAS-hosted library and playback-state synchronization. The project has an existing Windows-hosted application and a separately staged synchronization candidate. A proposed move to an always-on Raspberry Pi gateway is currently **on hold**. Public internet access is a future possibility, not a completed feature.

This case study documents the implementation and validation described in the owner-supplied project handoff. It distinguishes recorded results from independently reproduced results and proposed infrastructure from deployed infrastructure.

## The Problem

An audiobook player needs to preserve more than a title and timestamp. Multipart books, playback-rate changes, offline activity and multiple browser sessions complicate reliable resume behavior.

The project also has a data-protection requirement: the original audiobook library should remain a protected source, not a destination for application databases, generated covers, logs or synchronization state.

The engineering objectives are therefore to:

- Provide convenient access to a personal audiobook catalog.
- Preserve useful listening state across browser sessions and devices.
- Define which state is shared and which remains local.
- Separate mutable application state from original media.
- Establish meaningful release gates before changing the hosting platform or exposure model.

## Project Status

| Area | Recorded status |
| --- | --- |
| Existing application | Windows-hosted; current runtime availability was not rechecked for this report |
| Catalog | Last recorded verification: 188 entries |
| Access arrangement | Historically a loopback backend and a separate WireGuard-facing frontend |
| Synchronization candidate | Staged independently of the live application |
| Candidate validation | Automated and browser checks passed at the recorded checkpoint |
| Raspberry Pi migration | Assessed, not deployed; on hold |
| Authenticated public access | Not implemented or approved for exposure |

## Existing Implementation

The project handoff identifies an existing Windows application, historically accessed through a loopback backend and a separate WireGuard-facing frontend. The catalog was last recorded as containing 188 entries.

These facts establish an existing implementation, not a current uptime or performance claim. The available handoff does not establish the complete application framework, database technology or current network topology, so those details are intentionally omitted.

### Playback-state synchronization

The staged candidate uses one shared user profile for:

- Favorites.
- Listening history.
- Exact multipart resume state.
- Playback-rate-aware resume.

Bookmarks remain browser-local. Offline history is **receipt-ordered**, not a globally exact wall-clock chronology across disconnected clients.

This is an explicit synchronization contract rather than a claim that every kind of state behaves identically. The distinction matters when a client reconnects after offline listening or when several browser sessions interact with the same profile.

### Isolation between stage and live

Synchronization changes were kept in an isolated staging location rather than applied directly to the live installation. At the checkpoint described in the handoff, original-stage and recorded live-baseline hashes remained unchanged.

Those recorded checks support separation between the reviewed candidate and protected baselines. They do not establish that the candidate has been deployed.

## Recorded Validation

At the checkpoint summarized in the project handoff, the synchronization candidate passed:

- **29 Python tests.**
- **15 Node scripts.**
- **3 frontend syntax checks.**
- Chrome MP3 playback and resume checks using independent browser profiles.
- Same-origin, multi-tab queue and reload checks.

These results are reported from the supplied handoff; they were not independently rerun for this portfolio publication. No test-coverage percentage, throughput benchmark or uptime metric is claimed.

Automated checks and desktop-browser scenarios are separate acceptance gates from physical-device behavior, prolonged-session testing and ARM/Raspberry Pi compatibility.

## Engineering Challenges

### Resume behavior across parts, rates and sessions

Multipart audio and variable playback rates make resume behavior more involved than saving a single position. The candidate explicitly addresses multipart and rate-aware resume, with recorded browser checks covering independent profiles and multi-tab queue/reload behavior.

Physical-device suspension, autoplay behavior and prolonged listening sessions remain open acceptance work. Desktop-browser success is not being substituted for those tests.

### Bounded synchronization storage

The candidate's immutable browser operation journal has no safe compaction mechanism at the last recorded review. Prolonged use can increase stored data and replay cost.

Safe compaction is therefore a **release gate**, not a completed optimization. Future work must define the compaction behavior and verify that it preserves the required synchronization semantics.

### Protecting the source library

The deployment proposal separates read-only media access from writable application state. Generated metadata, databases, covers, logs and backups are intended to remain off the NAS media source.

The supplied evidence also records unresolved historical NAS storage concerns. Neither destination storage health nor source integrity should be inferred from available capacity alone. They require assessment before migration, without performing unapproved source-side writes or repairs.

### Access transport versus application security

The existing application is described as VPN-trusted, not public-authentication-ready. A domain or tunnel is not being treated as a substitute for authentication and authorization.

Future public access requires protection of every media and state endpoint, a reviewed HTTPS/exposure design, and explicit deployment approval. NAS administration, file sharing and SSH are not intended to become publicly exposed alongside the audiobook application.

## Proposed Always-on Deployment — On Hold

The assessed destination is a Raspberry Pi 5. The proposed boundary is:

```text
Approved listening client
          |
          v
Isolated audiobook gateway
          |
          +---- Read-only audiobook access ----> NAS library
          |
          +---- Writable application state ----> Separate local storage
```

This is a proposed design, not a verified map of the running Windows application or a selected public-access architecture.

The proposal includes:

- A dedicated NAS identity restricted to reading the audiobook share.
- A restricted application account or container.
- Separate, verified persistent storage for mutable state.
- Bounded logs and writes.
- No transcoding intended.
- Managed startup/recovery and actual destination-platform playback acceptance.

No completed Raspberry Pi deployment or public-access launch is claimed. The migration remains on hold by the project owner's decision.

## Contribution and Development Approach

This is a personal homelab project using AI-assisted implementation, review and infrastructure planning. The supplied handoff documents staged synchronization work, recorded validation and deployment assessment; it does not establish a line-by-line authorship breakdown.

The portfolio scope is the project's requirements, integration work, validation evidence and operational decisions. It does not claim sole authorship of every implementation detail or present deferred infrastructure as shipped work.

## Outcomes and Lessons

The project record supports:

- An existing Windows-hosted audiobook application, with a catalog last verified at 188 entries.
- A separately staged synchronization candidate with recorded automated and browser-test passes.
- Explicit boundaries between shared listening state and browser-local bookmarks.
- Documented offline-history ordering limitations.
- Identified release blockers rather than an unsupported claim of completion.
- A proposed least-privilege boundary between read-only media and writable state.

The main lessons are to specify synchronization behavior precisely, keep candidates separate from live installations, and treat automated, browser, physical-device and platform acceptance as different gates. Source protection and public-access security belong in the architecture rather than being postponed until after deployment.

## Next Steps

When development resumes:

1. Resolve safe browser operation-journal compaction.
2. Complete physical-device suspension/autoplay and prolonged-session acceptance.
3. Verify healthy persistent storage and the approved NAS access path.
4. Reassess destination-platform readiness before any migration decision.
5. Review authentication, authorization and HTTPS separately if public access is pursued.

Migration and public exposure remain separate, unapplied decisions.

## Evidence and Limitations

Source: the owner-supplied **NamShub project handoff**, which distinguishes user-provided terminal evidence, recorded candidate validation, existing implementation details and unapplied proposals.

Application source, current review artifacts and original test outputs were not independently inspected for this publication. Runtime availability was not freshly tested. Unestablished implementation details have been omitted rather than inferred.

This repository publishes a **documentation case study**, not the application source or a deployable release. It contains no audiobook files. Private addresses, internal hostnames, local usernames, filesystem paths and credentials are excluded.
