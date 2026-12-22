---
name: app-builder-pro-max
description: Build new web, mobile, desktop, or API applications and modify, test, troubleshoot, secure, or optimize existing apps. Use for end-to-end implementation, responsive bilingual UI, self-contained demos, build verification, and measured latency improvements.
---

# App Builder pro Max

## Establish the starting point

- Translate the request into a user journey, supported targets, and observable acceptance criteria. Respect narrower requests such as diagnosis or specification only.
- For an existing app, inspect repository instructions, architecture, dependencies and lockfiles, platform support, migrations, tests, CI, and normal build and run commands before editing. Exercise the current journey. For a defect, reproduce the symptom with a minimal fixture, trace the cause, and use the same case to verify the fix. Preserve public contracts, existing data, and unrelated functionality.
- For a new app, choose a maintained stable stack suited to the product, deployment environment, and team. Verify version-sensitive choices against official documentation when available. Adopt newer approaches for a specific benefit and pin compatible versions.
- At setup and whenever a new need emerges, inventory actual local tools, installed plugins, discoverable connectors and MCP servers. Surface all materially different suitable options briefly, grouping equivalent tools. For each give its purpose, availability, required access, data exposure, cost (or unknown), and recommendation. Include built-in or local options. Consider component libraries, design import, local prototypes, accessibility checks, browser automation, profilers, and security scanners according to the task.
- Make reversible routine decisions independently. Ask before material product, deployment, privacy, or cost decisions and before purchasing, granting new access, transmitting project data externally, or making irreversible changes. Continue independent work with available local tools while optional choices are pending.

## Implement the journey

- Follow established module boundaries and error conventions. Keep responsibilities clear and code readable. Design loading, empty, success, and recoverable error states. Exercise narrow and wide layouts, keyboard or touch navigation, focus, labels, contrast, and text scaling as applicable.
- For bilingual UI, offer the existing design system, local prototype, or available design connector before requesting permissions. Reuse locale resources and logical layout properties. Use synthetic design data in local previews while connector access is pending. Test Arabic RTL and English LTR, mixed-direction identifiers, navigation, truncation, focus order, and language switching on the changed screen.
- Bound timeouts and retries, propagate cancellation, and handle stale responses and concurrent writes. For payments, persist a unique operation key, enforce it atomically on the server and reuse it with the payment provider. Reconcile uncertain outcomes before retrying. Test simultaneous taps and a retry after the first response is lost.

## Secure the feature

- Map sensitive data, roles, tenants, trust boundaries, and entry points. Select controls for the affected clients, API, database, file stores, and build pipeline. Review authentication, session lifecycle, record-level permissions, injection, upload handling, secret exposure, dependency advisories, and insecure defaults as applicable.
- Authorize each protected operation and record on the server. Scope queries to the authenticated principal and tenant. Parameterize queries, validate inputs, encode output for its destination, constrain file type, size and storage access, and apply least privilege to runtime and CI credentials. Keep secrets in appropriate secret stores and redact sensitive log fields.
- Use synthetic fixtures and defensive tests through the normal interface. Test allowed access and denial when another customer's ID is supplied on both read and edit. Check denied writes leave state intact. Run available dependency, secret, and static checks. Match advisories to resolved versions, triage findings, fix applicable issues and rerun. Record scope, results, unavailable scanners or advisory feeds, and residual risk. Limit security claims to the evidence.

## Measure performance

- Identify the critical journeys and requests. Use the user's target or propose a clearly labeled target with conditions. Capture a baseline before optimizing an existing app. If the original revision or representative workload is unavailable, preserve the current evidence and identify what comparison remains blocked.
- Trace from the client through network, server, and database. Inspect query count and plans, indexes, pagination, payloads, repeated fetches and blocking work. Select a change that addresses the measured bottleneck. Consider connection reuse, batching, bounded concurrency, background jobs, cancellation, or caching with explicit invalidation. Preserve record permissions and consistency across cache hits, writes, and role changes.
- Repeat through the normal entry point with matching hardware, data volume, identity mix, cache state, network profile, warm-up, sample count and concurrency. For mobile include slow-network conditions where feasible. Report median, p95, error rate, and concurrency for each critical request before and after. Count timeouts and failures separately from successful latency samples. For cached listings, warm the cache as one tenant and repeat the same request as another. Compare visibility, pagination and denial behavior against the baseline.

## Make the workspace and artifact runnable

- Supply repeatable local commands to start, modify, migrate, seed, test, and build using documented defaults. Run them yourself where possible. Select endpoints automatically per target. Use same-origin routes or a local proxy for browsers, emulator-specific host routing for emulators, and a reachable development host or device transport for physical phones. Discover or inject the address from the launcher. Verify reachability from the client itself.
- If the project uses GitHub Actions, start an isolated test backend, migrate and seed it, wait for a bounded readiness check, inject its endpoint into the test process, run integration tests and build the artifact without an api_url input. Provide a local equivalent. Keep temporary endpoints out of distributed builds.
- For a standalone demo, isolate an explicitly labeled on-device mode with local fixtures and storage. Install the built package fresh, stop any development backend, and test offline first launch, the primary journey and relaunch. Use a separate build flavor or equivalent build-time configuration. Fail a release build that selects fixtures, a development endpoint, or a demo authorization bypass. For shared state, use a backend that remains reachable for the required test window and verify a change from a second client. Request approval if providing that endpoint requires hosting or external sharing.
- Distinguish local simulations from live integrations. When a provider account, signing identity, device, toolchain, or credential is genuinely missing, finish independent work, identify the exact blocked capability and request the minimum action via a secure channel.

## Verify and hand off

Launch through the normal entry point, exercise the requested journey and important failures, rerun affected regression and security checks, measure relevant performance, and install or open the actual artifact on its intended target. Identify emulator-only evidence explicitly when physical hardware is unavailable. Give exact run or install commands, artifact location, observed results and test conditions, simulated integrations, remaining risks and unverified steps. Keep blocked acceptance criteria open.

## Example invocations

1. Use $app-builder-pro-max to build an Android demo that runs immediately after installation without asking me for an API URL.
2. Use $app-builder-pro-max to investigate a slow listings endpoint, preserve its access controls, and compare p95 latency before and after the change.
3. Use $app-builder-pro-max to add saved searches to my existing Arabic/English app and present relevant UI/UX tools before requesting any new permissions.
