# VIARUM privacy reconciliation website candidate

**Implementation date: November 24, 2026**

**Status: approved for implementation; unpublished review candidate**

## Scope and approval

The owner approved inputting the reviewed privacy reconciliation changes. This
branch applies the reviewed replacement website policy and companion support
copy for inspection. That implementation approval does not authorize publication,
merging into the website's publishing branch, an App Store privacy declaration,
or an app release. The publication gates below remain open.

The website baseline is `viarumapp/viarum` at
`526ae494252ef2f3b6f462b70efaf6be4404370f`. The reviewed app source is
`viarumapp/rork-viarum` at `f39fff57a8a4629b99fcc31d92e7b9d529dd2b84`.
Its tree is identical to the audited parent `aedf88c2456e41016e337295b775f185829fbe07`.
The latest commit records a build 127 upload; its message does not independently
establish the contents of that build or any submitted archive.

The starting reference is the
[November 22 privacy proposal](https://github.com/viarumapp/rork-viarum/blob/f39fff57a8a4629b99fcc31d92e7b9d529dd2b84/docs/privacy-policy-update-proposal-2026-11-22.md),
reconciled against the November 24 source and the reviewed approval packet.

## Changes included

- `privacy.html`: the reviewed replacement copy covering All Access, Workshop
  still images and local speech transcription, local documents, online trip and
  memory data, location, providers, retention, exports and deletion limits.
  The unpublished-review banner, draft title and `noindex,nofollow` metadata
  are intentionally retained. There is no new policy effective date.
- `support.html`: the existing subscription section now covers VIARUM+ and All
  Access, restoration, Apple subscription management, the distinction between
  account deletion and billing cancellation, and separate Stripe rally-payment
  support. The existing Apple refund link and section anchor remain available.
- This record documents implementation scope and outstanding publication gates.

The black-and-gold design, repaired mark, existing responsive stylesheet,
navigation, footer, worldwide positioning, slogan and destination links are
preserved. No changes are made to `legal.css`, Terms of Service or brand assets.

## Publication gates retained

| Gate | Evidence still required before publication |
| --- | --- |
| B1. Runtime AI/provider handling | Identify the production endpoints, recipients, intermediaries/fallbacks and governing end-user processing terms. Verify the upstream AI product/tier, permitted inputs, training/human access, logging/caching, retention, deletion, regions and safeguards, including relevant age/region restrictions. Public provider documentation alone does not verify VIARUM's settings. |
| B2. Complete account deletion | Verify an approved implementation for ordinary, paid-rally and organizer accounts, relevant authentication/session revocation, processor erasure, lawful retained records and partial-failure recovery. The reviewed `rally_orders` profile restriction and missing Rork identity-deletion path are source risks, not observed production failures. |
| B3. Chat/media retention and deployment | Verify deployed Worker/handler versions, legacy-chat cleanup inventory and flag, media-object cleanup, erasure-marker purpose/retention and provider/CDN/backup behavior. Hiding an item is not proof of physical erasure. |
| B4. Retention and privacy-rights operation | Approve and implement category-specific durations or objective criteria, deletion ownership/jobs, backup expiry, lawful exceptions and access/erasure response and completion procedures. Incorporate verified outcomes into the public wording. |
| B5. Candidate archive and App Store baseline | Obtain the actual candidate build/source mapping, resolved SDK dependencies, aggregated privacy manifests and existing App Store Connect answers. Resolve conditional audio, search-history, hosted payment/contact, crash/performance and tracking disclosures for all distributed platforms and versions. |
| B6. Native notices and policy alignment | Verify companion app text and translations, device-scoped AI controls and relevant notices. Establish consent coverage for other participants whose names or rally details may enter an AI request, or remove/minimize that information. The requester's approval alone does not establish permission from everyone represented. |
| B7. Operator and business attestations | Confirm the responsible operator's public identity/contact details, applicable regional rights/transfer notices and contractual safeguards. Verify business/provider practices before restoring any categorical no-sale or no-cross-company-ad-tracking claim. |

This website change does not close any gate merely by describing a limitation.
Once evidence is available, update the copy to match the verified behavior and
obtain approval of the exact publication version. Keep this candidate out of the
publishing branch until publication is expressly authorized.

## App Store boundary

The reconciliation packet contains proposed App Store classifications, not a
record of existing App Store Connect answers and not final certified
declarations. This branch does not enter, publish or approve any App Store
privacy response. It does not alter the app's bundled privacy manifest.

## Validation and operational boundary

Local review checks the complete diff, HTML structure, duplicate IDs, local
fragment targets, relative page/style links, retained legacy privacy anchors,
draft metadata, exact parity with the reviewed privacy candidate, and unchanged
brand/style/Terms files. External destinations retain their existing URLs; no
network link test or provider operation is needed for these edits.

No deployment, build, paid AI request, paid service change, production data
operation, provider message or App Store edit is part of this implementation.
Commits, pushes and pull requests, if later authorized and performed by the
coordinating workflow, do not themselves clear the publication gates.


## December 30 release evidence reconciliation — still unpublished

Reviewed exact app main `4b744019b5c03081eee0f9262930fe72cb9fdf34` and the two open app drafts below. This updates evidence and one obsolete provider description in the review copy only. No new policy effective date, actual App Store response, deployment or publication is authorized. All seven gates remain open.

### Confirmed weather correction

- Main [PlaceWeatherService.swift](https://github.com/viarumapp/rork-viarum/blob/4b744019b5c03081eee0f9262930fe72cb9fdf34/ios/VIARUM/Services/PlaceWeatherService.swift#L608-L670), blob `a0970a607ee73f5d36d1fce62c78520c20f5efba`: Apple is primary; the iPhone fallback requests a dedicated service with latitude/longitude rounded to a 0.05-degree cell (about 5.6 km north/south at the equator). Ephemeral session, no cookies or credential storage, no incoming account token or account ID in the weather request; the receiving infrastructure still sees ordinary network traffic.
- Main [map-weather-backup.mjs](https://github.com/viarumapp/rork-viarum/blob/4b744019b5c03081eee0f9262930fe72cb9fdf34/functions/map-weather-backup.mjs) and [weather-worker/index.mjs](https://github.com/viarumapp/rork-viarum/blob/4b744019b5c03081eee0f9262930fe72cb9fdf34/weather-worker/index.mjs) route coarse cell to WeatherAPI.com and use shared cached forecasts and bounded requests. The [release record](https://github.com/viarumapp/rork-viarum/blob/4b744019b5c03081eee0f9262930fe72cb9fdf34/docs/map-weather-backup-release.md) records authorized Dec 20 weather-only deployment and synthetic checks; owner confirmed the temperature working Dec 23. Cold launch and Map Area remain independently unverified. The old November Open-Meteo fallback statement is obsolete; replace it in the review copy with the actual WeatherAPI.com provider and rounded-cell description. Do not claim network metadata is absent, that provider logging/retention is verified, or that every weather feature has identical fallback behavior. No weather code/deployment changed.
- Reconcile coarse location/approximate area disclosure with the actual candidate archive, relay infrastructure and provider configuration under Apple's [App Privacy Details](https://developer.apple.com/app-store/app-privacy-details/). No final tracking/linkability/retention determination from source alone.

### B2/B3/B4/B5: proposed owned-authentication and deletion migration, NOT live

Exact [draft app PR #361](https://github.com/viarumapp/rork-viarum/pull/361), head `1578716550e797efe3a4a9af270b617a4ef5a78d`, 347 isolated tests (184 Node, 144 SQL, 10 prior Worker, 9 Deno). This is an offline candidate, not a signed build, production deployment, or completed data erasure. Current main still uses legacy Rork sign-in. Rork support confirmed the shared Apple authorization cannot be revoked through its service and recommended VIARUM-owned authentication; upstream Rork identity deletion remains unverified. Do not remove Rork from the published provider list or claim independence from its other services.

Candidate design: native Apple sign-in and browser PKCE Google authentication through Supabase Auth; stable protected legacy canonical IDs/roles preserved, verified provider session and exact one-time migration proof; provider-issued identities and sessions distinct from profile data. Apple refresh token can be encrypted server-side to support revocation on explicit account deletion. A separate durable erasure job fences access, attempts Apple revocation, chat cleanup, account-scoped media/data and native Auth deletion, and issues a private receipt for pending/confirmed states. A confirmed absent Apple token can result in a distinct manual-revocation status; provider outage is not a successful deletion. Legitimately required payment, fraud, dispute and provider records may remain; no processor deletion guarantee. Apple consent revocation/Apple Account deletion events fence older sessions and suppress old exact relay authorization, not permission to erase independent linked Google or entire VIARUM profiles. The provider-event service is only packaged offline; no registered endpoint, scheduler, real token revocation, actual user deletion or public registration.

After provider configuration, verified hosted endpoints/schedulers, signed iPhone/legacy migration and disposable ordinary/paid/organizer account acceptance, reconcile the public provider list and account deletion section to actual implementation. For review, possible replacement concepts **only if demonstrated**: identify Supabase Auth and Apple/Google for sign-in; distinguish app account identifier, necessary provider session and encrypted Apple authorization token; explain deletion initiation, pending status/receipt, verified completion, manual revocation when needed, lawful retention and separate billing cancellation. Do not promise automatic removal of historic Rork, Stripe, RevenueCat, Cloudflare, backups, independent copies or Apple/Google account data until each boundary is confirmed. See [Apple review guidelines, 5.1.1(v)](https://developer.apple.com/app-store/review/guidelines/#data-collection-and-storage), [Apple TN3194](https://developer.apple.com/documentation/technotes/tn3194-handling-account-deletions-and-revoking-tokens-for-sign-in-with-apple), and the draft [secure operator readiness](https://github.com/viarumapp/rork-viarum/blob/1578716550e797efe3a4a9af270b617a4ef5a78d/scripts/auth-independence/OPERATOR-READINESS.md).

Verified live schema metadata in the Dec 30 account-deletion review showed nullable SET NULL rally-order profile foreign keys, rather than the November source restriction. That metadata does not prove paid account erasure, nor does it remove legal retention responsibilities. Update the earlier gate B2 risk accordingly without marking it resolved. Chat Worker remains staged/non-production, storage object and native Auth deletion acceptance pending, and actual retention/backup/support operations remain owner/provider gates.

### Additional staged road-authority service; do not describe as live

Exact [draft app PR #358](https://github.com/viarumapp/rork-viarum/pull/358), head `a4b5b118a4a918b746d60ec2ab523f32d3e27aca`: 270 registered regional data areas (259 road/traffic and 11 weather warning), 35 country/territory codes, not live in production. The draft [RoadAuthorityConditions.swift](https://github.com/viarumapp/rork-viarum/blob/a4b5b118a4a918b746d60ec2ab523f32d3e27aca/ios/VIARUM/Views/Shared/RoadAuthorityConditions.swift#L169-L201) converts map/route coordinates locally into 0.5-degree tile row/column indices and requests tile/page from the VIARUM Supabase endpoint using its public project key, not a user's access token. It does not send the exact GPS point, road name, route, trip ID or destination in that request. Multiple requested tiles may still reveal a broad area or travel corridor; network metadata, shared URLSession behavior and infrastructure logs need verification. Public authority polling is a separate server-side data retrieval operation, not a live proof of all roads or user location sharing with every authority. Before activation, reconcile the location section, data retention/logging, provider network disclosures and App Privacy Details with exact deployed service, real signed client and source terms. No assertion of complete worldwide coverage or continuously current road data.

**Status:** weather draft provider correction complete; B1–B7 publication holds otherwise unchanged. The existing November AI, chat, payment, rights/retention and App Store disclosure questions remain open pending exact production/provider and signed evidence, rather than being closed by candidate implementation. No account or data operation, paid call, build, website publishing or App Store submission performed.

### B5 follow-up: bundled app privacy manifest is incomplete at source

Verified exact current app main `4b744019b5c03081eee0f9262930fe72cb9fdf34`, [PrivacyInfo.xcprivacy](https://github.com/viarumapp/rork-viarum/blob/4b744019b5c03081eee0f9262930fe72cb9fdf34/ios/VIARUM/PrivacyInfo.xcprivacy), blob `c7192c96faa3856ba529115e1207f5b39fe5d3d1`. It declares only three required-reason API categories: User Defaults (CA92.1), System Boot Time (35F9.1), and File Timestamp (3B52.1). There is **no app-owned `NSPrivacyCollectedDataTypes` array** and no explicit tracking entry. This is a concrete source-level gap, not a verified App Store rejection; the archived app's combined manifest and provider SDKs remain unexamined. Apple's [TN3184](https://developer.apple.com/documentation/technotes/tn3184-adding-data-collection-details-to-your-privacy-manifest) and [privacy-manifest guide](https://developer.apple.com/documentation/bundleresources/describing-data-use-in-privacy-manifests) explain the collection entries and distinguish app from SDK manifests.

Minimum positive source evidence for the manifest reconciliation (these records are sent to VIARUM's backend and persist outside the device; not a complete category list):

| App-owned data group for review | Exact evidence, on the main revision above | Linkage and likely purpose to verify |
| --- | --- | --- |
| Account identifier, username/display name, profile interests and region | [CloudSyncService lines 486–497](https://github.com/viarumapp/rork-viarum/blob/4b744019b5c03081eee0f9262930fe72cb9fdf34/ios/VIARUM/Services/CloudSyncService.swift#L486-L497), profile upsert keyed by signed-in account. [AuthManager lines 83–101](https://github.com/viarumapp/rork-viarum/blob/4b744019b5c03081eee0f9262930fe72cb9fdf34/ios/VIARUM/Services/AuthManager.swift#L83-L101) also decodes provider email/name/picture. | Linked; app functionality and personalization; verify email handling at Rork/Supabase and every use before declaring final categories. |
| Photos and user-created post/comment text | [CommunityService lines 420–446](https://github.com/viarumapp/rork-viarum/blob/4b744019b5c03081eee0f9262930fe72cb9fdf34/ios/VIARUM/Services/CommunityService.swift#L420-L446) stores image data and post text with the initiating account; [comment payload lines 135–145](https://github.com/viarumapp/rork-viarum/blob/4b744019b5c03081eee0f9262930fe72cb9fdf34/ios/VIARUM/Services/CommunityService.swift#L135-L145). | Linked; app functionality. Do not infer remote video or audio collection from this photo path. |
| User-selected saved vehicles, trip payloads and AI memory | [CloudSyncService lines 537–582](https://github.com/viarumapp/rork-viarum/blob/4b744019b5c03081eee0f9262930fe72cb9fdf34/ios/VIARUM/Services/CloudSyncService.swift#L537-L582), writes account-scoped preferences, vehicles, trips, memories and saved items. | Linked; personalization/feature continuity. Classify actual payload schema and optional AI sharing, including location and other user-generated content. |
| Road-report/event coordinates | [CloudSyncService lines 775–789](https://github.com/viarumapp/rork-viarum/blob/4b744019b5c03081eee0f9262930fe72cb9fdf34/ios/VIARUM/Services/CloudSyncService.swift#L775-L789), reporter ID and factual road coordinates; [event insert lines 626–638](https://github.com/viarumapp/rork-viarum/blob/4b744019b5c03081eee0f9262930fe72cb9fdf34/ios/VIARUM/Services/CloudSyncService.swift#L626-L638). | Coordinates are linked to a submitter; may represent a road/event rather than the person's own location. Verify precise personal GPS in live sharing, help, trip and AI paths separately, not infer that all coordinates track the driver. |
| Push device token, locale and application metadata | [PushNotificationService lines 155–176](https://github.com/viarumapp/rork-viarum/blob/4b744019b5c03081eee0f9262930fe72cb9fdf34/ios/VIARUM/Services/PushNotificationService.swift#L155-L176), explicit token upsert by user ID. | Linked for app functionality/notifications. Review classification of token as device identifier and related metadata; not evidence of advertising tracking. |

The required-reason codes already present correspond in Apple's [reason references](https://developer.apple.com/documentation/bundleresources/app-privacy-configuration/nsprivacyaccessedapitypes/nsprivacyaccessedapitypereasons) to app-owned preferences, elapsed-time measurement, and metadata of user-selected file access. Review all actual call sites before declaring these exhaustive; no newly invented reason codes. The account/Community/cloud persistence paths above require a genuine data-collection reconciliation even if a third-party SDK supplies its own manifest.

Next action before release: inventory current app-owned data types and purposes, verify actual sharing/retention and tracking decisions with operator/provider evidence, update the app-owned manifest (do not set unsupported nontracking or retention claims), preserve legitimate existing required reasons, resolve the exact native/SDK package selection, and generate the aggregate privacy report from the real signed archive. Compare with App Store Connect answers and the final published policy. Conditional audio, payment history/contact, search, diagnostics and tracking remain open. Do not ship a knowingly partial manifest as final or alter current production disclosures solely from this review. No app or website publication change.

### LiveKit radio transport / inference distinction — December 31 source and provider evidence

Checked the current main revision `4b744019b5c03081eee0f9262930fe72cb9fdf34`: [AI service lines 171–180 and 464–474](https://github.com/viarumapp/rork-viarum/blob/4b744019b5c03081eee0f9262930fe72cb9fdf34/ios/VIARUM/Services/ViarumAIService.swift#L171-L180) explicitly requests Gemini 2.5 Flash through Rork's Toolkit chat gateway, not the LiveKit Inference API. All 28 non-test checked-in backend/Worker TypeScript and JavaScript files were read at the exact source blob revision. LiveKit-related markers appeared only in the radio-token Edge service; no inference, recording/egress creation, agent-dispatch or transcription API call was identified by that scoped scan. [Radio token lines 401–425](https://github.com/viarumapp/rork-viarum/blob/4b744019b5c03081eee0f9262930fe72cb9fdf34/backend/functions/livekit-radio-token/index.ts#L401-L425) grant room join, subscribe, and limited microphone publish, not room administration or recording; [lines 668–688](https://github.com/viarumapp/rork-viarum/blob/4b744019b5c03081eee0f9262930fe72cb9fdf34/backend/functions/livekit-radio-token/index.ts#L668-L688) assign actual canonical account identity/display name, rally/channel/subgroup IDs and role metadata. The existing signed/deployed project, dashboard settings and actual media/log retention remain externally unverified. No claim that a hosted service cannot perform additional actions.

Reviewed the public [November 24, 2026 DPA](https://livekit.com/legal/data-processing-addendum/2026-11-24) in force until January 29, 2027 and the [December 28, 2026 revision](https://livekit.com/legal/data-processing-addendum) effective January 29. Both Schedule 1 versions distinguish delivery of realtime communications from opt-in recording/logging, and specify a general 60-day maximum for default telemetry, subject to exceptions (e.g. billing, service security, fraud/abuse and legal requirements). Their separate application-observability, voice cloning and inference terms do not prove that such features are enabled on this account. [Provider media security discussion](https://livekit.com/security/overview) describes realtime forwarding separately from recording and inference. The January 29 inference retention change is material for LiveKit model use, including eligibility and limitations for its Build plan, not evidence of an interruption to ordinary media transport or a change to VIARUM AI's Gemini-through-Rork source route. Account product, plan, actual project usage and recording/agent configurations must still be verified. Do not accept new terms, contact the provider, enable ZDR/paid plan, or change any account or service solely from this review.

Added one narrow draft-only public privacy paragraph clarifying service telemetry and the uncertainty of provider retention/deletion. The actual media/audio classification remains contingent on enabled recording and the exact signed SDK behavior; evaluate partner-collected performance/other diagnostics and linkage separately in Apple's App Store disclosures and aggregated SDK manifest report. This is not evidence that all radio recordings or logs are retained, nor that account deletion erases provider telemetry instantly. See app [draft #362](https://github.com/viarumapp/rork-viarum/pull/362) for the still-provisional app-owned collection manifest. B1–B7 remain open. No publication, App Store edits, account changes, or live provider calls.
