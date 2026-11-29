# Olam Chesed Cloudflare-only migration — staging checkpoint

**Status: NOT READY FOR FLIP.** This document records the staging-source work and the verified blockers as of 2026-11-29. It does not authorize a production flip, provider change, or Render shutdown.

## Hard boundaries
- Work only in GitHub staging branches `staging/cloudflare-cutover-20261128` in `nM5kg/Lcb` and `nM5kg/Govhh`.
- Do not write either repository's `main` branch.
- Do not deploy a Worker version that changes the existing copy Worker's production Neon binding.
- No provider-side Yemot `UpdateExtension` or SignalWire routing changes from staging.
- No Render or Vercel deployments. Cloudflare is the target hosting platform.
- No Neon schema/data writes until a dedicated, active staging branch and explicit scope exist.
- No production deployments, rollbacks, domain flips, phone flips, or stopping Render.

## Target topology
- Gavhah/Olam Chesed copy Worker: `gavhah-cloudflare-native`, account `123456789gotit`, public copy hostname `gavhah-cloudflare-native.gavhah-copy.workers.dev`.
- API base: `https://gavhah-cloudflare-native.gavhah-copy.workers.dev/api`.
- The existing copy Worker is v117 at 100% of its own Worker traffic. Its current Cloudflare configuration binds the existing Govhh production Neon branch; it is therefore not a safe target for an unreviewed staging deployment.
- The Olam Chesed MCP connector is separate from the website/API Worker and is not part of these staging source commits.
- Campaign Center is a separate application and database. It must not be treated as already hosted by the Gavhah API Worker.

## Nine migration work items

### 1. Campaign Center off Render — BLOCKED
The full application source exists under `nM5kg/Govhh/campaign-center-neon`, but its README and server code describe a Render service and Managed Neon Auth. The source currently has no Cloudflare Worker entry point and no verified Cloudflare-hosted Campaign Center API/bridge endpoint. The separate Neon project `still-haze-11727622` has its `production` branch and known staging branch archived. Do not point the bridge at a guessed Worker hostname. Required before continuing: owner-approved active Campaign Center staging Neon branch, Worker architecture/hostname, and Cloudflare secrets (database URL, Neon Auth base/JWKS URLs, session/bridge secrets). No Render service was changed.

### 2. Three Yemot api_link targets — SOURCE PREPARED, PROVIDER UNCHANGED
Staging source now targets the Gavhah copy hostname for:
- root callback `/api/yemot/ivr`;
- child/next IVR callback `/api/yemot/next-ivr` and the isolated `/4444` Campaign Center callback;
- the Campaign Center bridge callback path.

Provider-side writes remain blocked on Cloudflare runtime unless `CF_YEMOT_PROVIDER_WRITES_ENABLED=true` is explicitly supplied. Do not set this flag as part of this staging build. Existing live Yemot configuration was not inspected or modified by these commits.

### 3. Stale flip endpoint — SOURCE CORRECTED, NOT EXECUTED
The stale `keygovhh.workers.dev` callback target was replaced in the staging source and source-of-truth document with `gavhah-cloudflare-native.gavhah-copy.workers.dev`. The verifier accepts only the known previous callback values and confirms the callback before any write. The Worker-side provider-write guard blocks provider mutation on this copy by default. No flip endpoint was called.

### 4. SignalWire voice URLs — SOURCE TARGET CORRECTED; LIVE PROVIDER UNCHANGED
Staging callback constants now use the copy Worker hostname for `/api/signalwire/next-ivr` and `/api/signalwire/shared-ivr`. The verified existing shared route for number 6056558080 remains unchanged and has not passed a physical telephone test. SignalWire provider configuration was not written.

### 5. hotline-migration.ts — SOURCE UPDATED
The staging callback constants now target the copy Worker. The operator instruction no longer directs anyone to place the signing key in Render; it specifies a Cloudflare Worker secret. The replacement hotline remains draft-only and no provider routing was changed.

### 6. Yiddish Tools API key — BLOCKED ON OWNER SECRET
The code reads `YIDDISH_TOOLS_API_KEY`. The current copy Worker does not expose this secret binding. The key value is not present in Git and must be supplied by the owner as a Cloudflare Worker secret. No key was invented, copied from another provider, or written to source.

### 7. GPS tables — NOT DROPPED OR WIRED
A read-only catalog inspection of the Govhh production database found the `minyans` table, but no table names matching GPS, trip, route, or location. The requested GPS tables were not identified in the inspected catalog. No tables were created, altered, or dropped. Need the exact table names/project/branch from the prior GPS specification before deciding whether to wire or drop anything.

### 8. v116/v117 source in GitHub — INCOMPLETE
The staging branch contains application source, but the v117 Worker bundle and source have documented drift. The repository source-of-truth warns that a blind full rebuild from older source would overwrite Worker-only changes. No decompiled bundle was committed as source. Required: the genuine v116/v117 source or a reviewed source reconciliation from the original build workspace.

### 9. MIGRATION.md — UPDATED
This checkpoint replaces the stale account/Worker assumptions and records current scope, completed staging-source edits, uncompleted work, and release gates.

## Staging-source commits made
All commits below are on `nM5kg/Lcb:staging/cloudflare-cutover-20261128`; no `main` branch was written.

- `artifacts/api-server/src/routes/yemot-central.ts`: target copy hostname; allow known previous callback values for preflight; block provider writes on Cloudflare runtime unless explicitly enabled.
- `artifacts/api-server/src/lib/yemot-campaign-bridge.ts`: remove hardcoded Render destination; require a configured HTTPS Cloudflare Campaign Center bridge URL and fail closed if absent.
- `artifacts/api-server/src/lib/yemot-campaign-4444.ts`: point the isolated child callback to the copy and disable its startup installer on Cloudflare runtime.
- `artifacts/api-server/src/lib/yemot-owner-approved-root.ts` and `yemot-root-voice-repair.ts`: disable provider-write startup jobs on Cloudflare runtime.
- `artifacts/api-server/src/lib/signalwire-next-hotline.ts` and `signalwire-shared-ivr.ts`: use the copy hostname.
- `artifacts/api-server/src/routes/hotline-migration.ts`: use copy callback URLs and Cloudflare-secret instructions.
- `docs/GAVHAH_HOTLINE_CLOUDFLARE_SOURCE_OF_TRUTH.md` and the Yemot cutover contract test: remove the stale hostname.

## Verification and release gates
- GitHub branch/source writes are verified; no CI workflow run has yet been triggered or passed for this branch.
- No Worker deploy was made. No live provider calls, Yemot writes, SignalWire writes, database writes, or table changes were made.
- Before the flip check: restore/provision an approved Campaign Center staging DB branch; supply the required Worker secrets; implement and test a real Campaign Center Worker and signed bridge endpoint; obtain the actual v116/v117 source; identify the exact GPS tables; run typecheck/build and contract tests; verify API and IVR endpoints on isolated staging; confirm no automatic production deployment is enabled.
- A physical telephone test and Yakob's explicit flip authorization remain separate final gates.

**Conclusion: staging source preparation is underway, but this migration is not ready for flip.**
