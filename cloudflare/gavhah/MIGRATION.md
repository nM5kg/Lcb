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
The full application source exists under `nM5kg/Govhh/campaign-center-neon`, but its README and server code describe a Render service and Managed Neon Auth. The source currently has no Cloudflare Worker entry point and no verified Cloudflare-hosted Campaign Center API/bridge endpoint. Cloudflare inventory currently shows no Campaign Center Worker or Pages project in either connected account; the existing `gavhah-cloudflare-native` bundle still forwards the bridge to `gavhah-campaign-center.onrender.com`. The separate Neon project `still-haze-11727622` has all listed branches archived, including `staging-max-campaign-calling-20261103`. The existing Gavhah Worker must not be mistaken for a Campaign Center Worker. Required before completing this wire: identify the already-provisioned Campaign Center Cloudflare endpoint or create its staging endpoint from the existing Campaign Center application (without changing the live Render service), and confirm the Campaign Center staging database/auth bindings.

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
The code reads `YIDDISH_TOOLS_API_KEY`. The secret is known to exist in the secure connector; it is not currently listed among the `gavhah-cloudflare-native` Worker bindings. This is a small configuration step: install the existing secret value as a Cloudflare Worker secret (do not ask Yakob to paste it into chat or commit it).

### 7. GPS tables — FOUND ON THE STAGING BRANCH; PRESERVED
The earlier inspection used production by mistake. The correct Neon staging branch is `falling-wildflower-17519958 / staging-gavhah-max-20261014` (`br-patient-mode-b49ljoyr`), currently archived. It contains the GPS/minyan planner schema, including the three core trip tables `gavhah_minyan_trip_plans`, `gavhah_minyan_trip_steps`, and `gavhah_minyan_trip_progress`, plus related tables `gavhah_minyan_directory`, `gavhah_minyan_phone_submissions`, `gavhah_minyan_saved_places`, `gavhah_minyan_service_rules`, `gavhah_minyan_trip_statistics`, and `gavhah_minyan_verified_zmanim`. The core tables are linked by foreign keys and should be preserved, not dropped. The catalog/schema was inspected read-only; no database writes were made.

### 8. v116/v117 source in GitHub — INCOMPLETE
The v117 platform is already deployed at 100% on `gavhah-cloudflare-native` (Cloudflare deployment `11e5ea3f-7c12-4f4f-b959-8bc91712f49b`, version `c8d6e1c2-6737-4863-9c36-66c48c75375e`, created 2026-11-27 09:50 UTC). No platform rebuild is required. The current deployed bundle does, however, still contain the old Render callback constants and stale `keygovhh.workers.dev` host. The staging source commits have the corrected `gavhah-copy.workers.dev` host. A staged Worker version/preview must be tested before the final routing change; do not replace or rebuild the existing platform.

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
- The live Gavhah copy Worker is v117 at 100%; its deployed bundle still contains Render destinations for the Campaign Center bridge, Yemot install callback, SignalWire shared/next callbacks, and hotline-migration callback constants. The Worker account subdomain is verified as `gavhah-copy`; the old `keygovhh.workers.dev` hostname is stale and must not be used.
- Read-only provider status confirms the live Yemot root `api_link` is still `https://gavhah.onrender.com/api/yemot/ivr`; the shared SignalWire route status records `https://gavhah.onrender.com/api/signalwire/shared-ivr`; the hotline migration workspace endpoint is `https://gavhah.onrender.com/api/signalwire/next-ivr`. No live provider settings have been changed.
- Cloudflare inventory has no Campaign Center Worker/Pages project in either connected account. The current Gavhah bundle points the Campaign Center bridge at `https://gavhah-campaign-center.onrender.com/api/yemot/gavhah-bridge`.
- `YIDDISH_TOOLS_API_KEY` is not currently bound to the Gavhah Worker, though the value exists in the secure connector; configure it as a Worker secret without exposing it.
- The Neon staging GPS schema was inspected read-only. No database writes or table changes were made. No live provider calls or routing writes were made. No Worker deployment/version update was made.
- Before the flip: identify/provision the Campaign Center Cloudflare staging endpoint and active staging DB/auth; set `YIDDISH_TOOLS_API_KEY` as a Worker secret; create and test a staging preview of the existing v117 bundle with only callback constants changed to the verified `gavhah-copy` host; verify the actual Yemot root callback and child callbacks; test SignalWire voice URLs and signed callback; test the hotline-migration endpoint; run focused contract checks; confirm no automatic production deployment is enabled.
- A physical telephone test and Yakob's explicit flip authorization remain separate final gates.

## Flip check — 2026-11-29 correction
**Result: NOT READY.** The flip would move only live routing/configuration wires, not rebuild or replace the v117 platform. Specifically: (1) Yemot root `api_link` from Render to the verified `gavhah-copy` Worker URL; (2) SignalWire shared IVR voice URL and next-IVR URL from Render to the same Worker; (3) hotline-migration draft callback constants to the same Worker; and (4) Campaign Center bridge destination off Render to its Cloudflare endpoint. Current Render pointers confirmed in the deployed bundle/provider state: `gavhah.onrender.com/api/yemot/ivr`, `gavhah.onrender.com/api/signalwire/shared-ivr`, `gavhah.onrender.com/api/signalwire/next-ivr`, `gavhah.onrender.com/api/yemot/next-ivr`, and `gavhah-campaign-center.onrender.com/api/yemot/gavhah-bridge`. The Yemot child-install code also contains the old Render callback. The Worker bundle still contains stale `keygovhh.workers.dev` callback constants; the verified account subdomain is `gavhah-copy`. Campaign Center Cloudflare target is not yet identified in the connected account inventory. The Yiddish Tools secret is a small Worker-secret configuration step. GPS tables exist on the archived Neon staging branch and are preserved. No flip was performed.

**Conclusion: the platform itself is already live at 100%; only routing/integration wires remain. The migration is not ready for flip until a Campaign Center Cloudflare endpoint is identified, the staged Worker preview and provider callbacks are verified, and the Yiddish Tools secret is installed.**
