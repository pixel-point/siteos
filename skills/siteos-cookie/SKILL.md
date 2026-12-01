---
name: siteos-cookie
description: Use when configuring, styling, installing, publishing or diagnosing a SiteOS Cookie consent banner through chat and the unified CLI, including regional rules, consent-aware integrations and consent analytics for the selected website Project.
---

# SiteOS Cookie

Read the [shared execution contract](../siteos/references/mcp-and-cli.md) once per task before choosing tools or resolving context, including when this skill is invoked directly. Apply the service-specific workflow below after that shared contract.

Hosted reads: `siteos_cookie_get_site` and `siteos_cookie_get_analytics`. When the complete site read returns `RESULT_TOO_LARGE`, read one `section` at a time: `settings` (banner, regional rules, copy and compliance), `services` (selected and custom services, catalog and Trace review), `declaration` (cookie table), `inventory` (scan items; pass `nextOffset` as `offset`) and `publication` (latest revisions, published fields that differ from the draft, delivery and installation). The `draft` objects of `settings`, `services` and `declaration` together form the complete draft. Section `templates` returns the regional rule template catalog for the site, as `cookie templates list` does.

Use the common SiteOS Project and the unified CLI. Cookie owns banner configuration, public delivery, consent observations and receipts; it never owns the user's account or another service's configuration. Complete routine configuration through chat and CLI when the commands support it; do not send the user to the web editor merely to edit a JSON field.

## Establish the website and current capabilities

1. Resolve the target through the shared execution contract, then inspect the Cookie attachment with `npx @siteoshq/cli project status --json`. Manage the website URL through the orchestrator's [Project workflow](../siteos/references/projects-and-environments.md).
2. Before a new Cookie connection, check the Cookie service terms as described below. If Cookie setup is requested and no resource is attached, run `npx @siteoshq/cli project connect cookie --json`. Attach an existing resource explicitly with `--resource <id>` to preserve its key and installation. Project owns name and hostname; preserve them in Cookie draft payloads. Changing the website address requires explicit banner republication.
3. Read `npx @siteoshq/cli cookie --help`, `npx @siteoshq/cli cookie status --json` and `npx @siteoshq/cli cookie draft get --json`. Keep the complete save payload: `name`, `hostname`, `expectedDraftVersion` and `draft`. Preserve fields outside the requested change. New appearance fields require a compatible deployed Cookie service; local source changes do not update the hosted API or installed plugin.
4. For complete setup or service reconciliation, follow [Service discovery](references/service-discovery.md) automatically: inspect the website, available code and GTM evidence, research unknown services and configure confirmed providers in this Project’s catalog.
5. Inspect the site's actual source and, when available, its rendered pages before selecting services or matching its design. Identify existing CMPs, GTM containers, scripts, pixels, embeds, cookies/storage and server-side integrations. Distinguish observed behavior from inferred purpose. Do not invent legal text, controller identity, policies, vendors or consent. Ask for missing business facts while continuing independent work.

## Review service terms before setup or publication

Use a CLI version whose `cookie --help` includes `terms show` and `terms accept`, together with a
compatible application. Run `npx @siteoshq/cli cookie terms show --json` in the selected Organization
and Project; this works before Cookie is attached. Existing connections remain operational.

If the current version has not been accepted, show the returned notice, full document bundle (including Terms, DPA and Privacy notice), version, document digest
and acknowledgement to the user. Obtain their explicit agreement on behalf of the displayed
Organization, including their declaration of authority to act for it.
No typed name or company field is required. The server records the authenticated actor and scope. Only then run:

```sh
npx @siteoshq/cli cookie terms accept --version <reviewed-version> --document-digest <reviewed-digest> --confirm --json
```

Use `cookie terms history --json` and `cookie terms receipt --version <version> --json` to retrieve
stored evidence. Do not present these records as independent identity verification, a qualified
electronic signature or guaranteed enforceability. The Privacy Policy is a notice, not blanket
GDPR consent. Use the server-returned version and documents; the platform DPA is included in the
same acceptance. Never infer DPA acceptance from an older Terms-only record.
A general request to configure or publish a banner is not agreement to service terms. Never accept
terms autonomously, invent an acceptance, or reuse confirmation for a different version or
Organization. Browser acceptance is available to every current member; CLI service grants still
require owner/admin access. Acceptance does not expand service permissions. Read back `cookie terms show` after success.
If the server reports changed terms, show the new version and obtain a new explicit agreement.

Acceptance records service responsibilities; it does not approve a banner configuration or
provide legal advice. Keep `customerResponsibilityReviewed` and publication approval separate.
The website operator still needs to review regional rules, disclosures and scripts with its legal
adviser. Passing technical checks does not certify legal compliance.


## Match the site's design

Use the site's existing background, foreground, accent, border, spacing and radius as the starting point. Inspect light/dark pages and mobile, then suggest a coherent treatment. Keep Accept and Reject equally prominent, text readable and preferences easy to reopen. Glass requires visible content behind the surface and a contrast check over that content; a computed contrast ratio against the solid color alone does not prove glass readability.

Edit these fields inside the returned `draft`; do not replace the entire draft with this field list:

| Area | Supported configuration |
| --- | --- |
| Banner layout | `banner.layout`: `bottom` (bottom left), `bottom-right`, `center` or `bottom-bar` (full-width bottom bar) |
| Banner colors | `banner.theme.accent`, `background`, `foreground`, `muted`: six-digit HEX |
| Banner geometry | `banner.theme.radius`: 0–24; `paddingX`, `paddingTop`, `paddingBottom`, `contentGap`, `buttonGap`: integer pixels 0–48 |
| Banner surface | `banner.theme.surface`: `solid` or `glass`; `backgroundOpacity`: 0–100; `backdropBlur`: 0–40 |
| Banner outline | `banner.theme.border`: `auto`, `custom` or `none`; `borderColor`, `borderOpacity`: 0–100 |
| Persistent button placement | `banner.floatingControls.corner`: `bottom-left` or `bottom-right`; `offsetX`: 8–96, `offsetY`: 8–160, `size`: 40–64 |
| Persistent button appearance | `banner.floatingControls.radius`: 0–32; independent `background`, `foreground`, `surface`, `backgroundOpacity`, `backdropBlur`, `border`, `borderColor`, `borderOpacity` with the same color/material ranges |
| Persistent button icon | `banner.floatingControls.icon`: `cookie`, `shield`, `sliders` or `custom`; `iconSize`: 16–32 |

Bottom right requires runtime 11.8.0 or later. It mirrors the action order on desktop, with Accept on the left and Cookie settings on the right. At widths up to 580px, every position uses the normal order with Accept on the right. Regional `appearance.layout` supports the same values. Existing `bottom` settings keep the bottom-left position.

Bottom bar requires a Cookie service that accepts `bottom-bar` and runtime 11.24.0 or later. It docks the first banner to the bottom edge, places the actions below the message on phones and opens preferences in the centered dialog.

With runtime 11.25.0 and a compatible Cookie service, set `banner.theme.barContentMaxWidth` to the site's inner content width in CSS pixels (integer, minimum 320). Measure between its content edges, excluding its gutters. Omit the field for an unrestricted shared bar. A regional `appearance.theme` inherits an omitted width and can use `null` for full width.

All numeric values above are integers. Widget radius 0 makes a square; radius at least half the button size makes a circle. `stack` (`horizontal`/`vertical`) and `gap` (4–32px) matter when two privacy buttons exist. Keep the existing `zIndex` unless a real widget overlap requires changing it. The button appears after the first choice; accept or reject in a disposable preview to inspect it, then reopen preferences. Do not mistake the initial banner for the persistent button.

Glass defaults to 55% background opacity and 16px blur. Lower opacity reveals more of the page; 100% is opaque. Text and icons remain opaque. Unsupported backdrop filtering, reduced transparency and forced colors use a solid fallback. Widget styling is independent of the banner and applies in every region; only its colors inherit from the resolved banner theme when unset. Shape/material apply to both privacy buttons, while the icon belongs to Cookie settings.

Custom `iconImage` accepts only a normalized centered 128×128 alpha PNG data URI, at most 32768 characters; it is recolored using `foreground`. Never insert SVG markup, arbitrary HTML, a remote URL or a raw unnormalized image into this field. Studio has local SVG/PNG normalization, but the released CLI has no icon-upload/normalization command. In a chat workflow use a verified local image-processing capability to produce the required mask, validate dimensions/size and inspect it before saving; if that capability is unavailable, keep a built-in icon and state the limitation. Preserve an existing custom image when changing other fields. A publisher CSP that blocks data images leaves the built-in SVG fallback visible.

Do not invent font-family, typography, logo-upload or other configuration fields absent from the supported contract. Explain the limitation if the requested design needs them.

## Subdomains and a website-owned settings link

For additional hostnames, shared choices or a footer link instead of the floating button, read
[Domains and privacy links](references/domains-and-privacy-links.md). It covers `draft.domainScope`,
`draft.banner.preferencesAccess`, the supported HTML attributes and separate browser acceptance.
Adding installation hostnames does not enable shared consent automatically. Preserve these fields
when changing the design; never broaden domain access or consent sharing just to match the site.

## Configure regional behavior

Region rules are technical policies chosen for the customer's requirements, not an automatic legal determination. Start from explicit opt-in and keep the unknown-location/default rule strict. Do not silently activate optional tracking to make a region's banner disappear.

To add rules for a regulation or region, start from [Regional rule templates](references/regional-templates.md): `cookie templates list` shows the reviewed templates, this site's coverage and recommendations from banner views, and `cookie templates apply` adds the confirmed ones to the draft. Edit rule JSON by hand only for what templates do not cover.

- `draft.regionalPolicy.rules` supports audiences `default`, `country-group` with `group: "eea-v1"`, `countries` with `countryCodes`, and `subdivisions` with `subdivisionCodes` such as `US-CA`. The EEA group does not include the UK (`GB`) or Switzerland (`CH`); include them explicitly when required.
- Preserve stable rule keys, `defaultRuleKey`, `enabledPurposeKeys`, `template` provenance and existing customer choices. More specific subdivision rules precede country rules, which precede country groups; priority (0–10000) orders rules with equal specificity. Two enabled rules with the same specificity, overlapping audiences and equal priority block publication.
- Every enabled rule must enable the purpose of every selected service. `firstLayerMode` is `detailed` or `compact` for choice profiles (`compact` allows at most one purpose) and `null` for notice-only and essential-only. `optOutAction` applies only to `opt-out-gpc-v1`: `dismiss` makes the right button close the banner (OK), remembered until that rule or its consent policy changes and counted as Closed with OK; `keep-enabled` records accept all.
- `strict-opt-in-v1` blocks optional purposes until an affirmative choice. `opt-out-gpc-v1` activates eligible purposes by default and applies mapped sale/share and targeted-advertising opt-outs. Use the latter only with an explicitly reviewed customer policy; the fact that a visitor is in the US does not establish that policy.
- `notice-only-v1` does not turn a notice action into consent. `essential-only-v1` keeps optional processing blocked and shows no consent banner. These profiles are not shortcuts around consent requirements.
- A rule's `appearance.layout` / `appearance.theme` override selected shared banner fields; omitted fields inherit. Keep global widget settings in `banner.floatingControls`.
- Configure language through `defaultLocale`, complete `translations`, and each rule's `localeStrategy` (`browser` or `fixed`) / `fixedLocale`. Country selects the regional rule. The `browser` strategy follows the website's `<html lang>` (exact locale, then base language, then `defaultLocale`), not `navigator.language` or the country. A `fixed` rule always serves `fixedLocale`. Adding a locale copies starter text; translate it and publish before visitors receive it.
- Preserve GPC handling and the permanent settings/privacy entry. Never set `customerResponsibilityReviewed` merely because the agent finished editing; it records an actual customer acknowledgement.

Geography is estimated from the visitor's direct request to Cookie Edge using trusted Cloudflare country/subdivision metadata. Do not proxy this through an application server, replace it with browser geolocation permission, or spoof production geography with headers/query parameters. Test country/state/unknown-location resolution using an isolated simulator or trusted regional traffic. Preview simulation is not evidence of production geography. Use `npx @siteoshq/cli cookie regions resolve --country GB --source draft --json`, `--country US --subdivision CA`, and omit country for unknown location. Choose `--source published` to simulate the active policy. Every result is explicitly marked `simulation: true`; it never changes production geography.

## Edit text for each experience

Read `cookie schema` first: regional content requires a compatible deployed application. In Studio,
use **Banner → Content & languages**, or **Rules → Edit text**. Scope, language and visitor screen
are separate selections. First-banner fields differ for choice, notice-only and essential-only
profiles. Preferences, privacy choices, reopen controls and service messages have their own groups;
purpose names and vendor disclosures are in Services.

For a draft with `content.version: 1`, edit `content.shared[profile][locale]` for shared text or
`regionalPolicy.rules[].content[profile][locale]` for an individual rule. These are partial copies
using the existing translation field names. A regional field overrides the shared field; deleting
it restores inheritance. Keep variants for other profiles and languages. Every locale must exist
in `translations`. Do not substitute a country-specific language code for a regional override.

For an older draft without `content`, first preserve its current effective text: create
`content: { version: 1, shared: {} }` and copy the complete existing `translations` into each profile
already used by its rules, then apply the requested override. This avoids changing unrelated
wording. With content enabled, editing legacy `translations` alone may be shadowed by shared text.
Behavior suggestions are English and need review/translation; do not overwrite existing authored
translations or imply automatic legal approval. Adding a language also needs its shared and rule
variants copied or translated. Do not remove a default or rule-fixed language.

`title` is an accessible name in a choice banner and a visible notice heading. `preferences` names
both the first settings link and preferences heading. `dismissNotice` closes a notice without
recording consent. `necessaryLabel` has no current runtime consumer. Edit the actual supported
field, and verify the compiled result with `cookie regions resolve` for each affected audience.

## Save, review and publish

Read the supported save schema with `npx @siteoshq/cli cookie schema --json`. Validate the edited payload without saving using `npx @siteoshq/cli cookie validate --input <draft.json> --json`; inspect both `valid` and `draftVersionMatches`. Invalid configuration or a stale version returns a nonzero exit code. Validation does not acknowledge customer responsibility.

Save the full edited payload with `npx @siteoshq/cli cookie draft save --input <draft.json> --json`. Read `cookie status` and `cookie draft get` again, inspect returned compliance issues and compare the saved values with the intended changes. A version conflict requires reconciling the latest draft; never blindly overwrite it. Saving has no public effect.

Before publication, show a concise field/region/service diff against `publishedConfig` from status, outstanding warnings and the affected website/environment. Cosmetic changes preserve consent choices; material policy changes may require visitors to choose again. With runtime 11.7+, unexpired purpose refusals and manual privacy restrictions survive a policy/region change without extending expiry; old positive grants are not copied to the new policy. Verify the deployed runtime before relying on this behavior. Do not equate a publishable configuration with a verified installation.

When publication is authorized, prepare a JSON object with the freshly reviewed `expectedDraftVersion` and a unique stable `idempotencyKey`, then run `npx @siteoshq/cli cookie publish --input <publication.json> --json`. Keep the same key for retries of that exact attempt. Read status and inspect the served public revision after publication; a draft save or build is not successful Edge activation. A changed draft needs a newly reviewed publication attempt.

## Install once and connect tracking

Run `npx @siteoshq/cli cookie installation --json`. Use its exact `delivery` URLs and snippet; do not guess an Edge hostname or use staging endpoints on Production. Missing delivery configuration is a deployment issue. The runtime, configuration and analytics are served by Cookie Edge; receipts/handshakes use the application origin. Production routes share `app.siteos.sh` while remaining independently delivered.

For standard shared-origin delivery the generated direct snippet contains only `src` and `data-siteos-cookie`; the loader resolves the service addresses automatically. Keep any explicit endpoint attributes the server emits for split-origin or analytics-disabled installations. Never shorten a generated advanced or GTM installation by removing its endpoint configuration yourself.

Install one loader through the site's chosen direct/framework/GTM channel. Remove a replaced CMP only as part of the authorized migration and verify that it no longer loads. Published design changes arrive through configuration. Use the server-generated snippet: current direct installs use the stable `cookie-loader.js` address without a customer-managed version. The loader selects the runtime cache generation internally; HTTP headers set the five-minute cache. Older `cookie-loader.js?v=12` installs remain supported. Cookie → Installation → Loading recovery provides an optional complete inline replacement that also handles the first external runtime request failing. Replace the short snippet; never install both. Without inline recovery, a failed external-loader download cannot retry itself. Keep optional scripts inert or explicitly consent-gated in both variants. GTM templates retain their native recovery and consent-default handling. Old runtime installations cached under the previous one-year policy need a one-time upgrade to the generated snippet. Do not claim that deploying a new runtime updates every browser that cached an older URL.

Read the deployed catalog with `npx @siteoshq/cli cookie services list --json`; it includes Google, advertising, analytics and CRM presets plus project custom services. Use `npx @siteoshq/cli cookie discover --json` and the [service discovery workflow](references/service-discovery.md) during setup. Selecting a service describes its policy; it does not provision its tracking IDs, install its vendor code, or block every independently loaded script. Inventory and gate each optional resource before execution. Runtime cleanup covers managed resources and reviewed adapters; runtime 11.11+ also stops Meta Pixel, TikTok Pixel, Microsoft Clarity, Microsoft Ads, HubSpot tracking, PostHog and Mixpanel through their documented consent APIs. Other code that has already run can require a controlled reload on withdrawal. Preserve necessary forms, authentication and explicitly requested support actions separately from optional tracking.

For native **SiteOS Analytics**, set `draft.integrations.siteosAnalytics: true` while preserving `googleConsentMode` and all other draft fields. This is the **Cookie → Services → SiteOS Analytics → Control with Cookie** switch. Publish the reviewed change only when authorized; read back the active revision. Both services must be explicitly attached to the same Project environment. The switch controls detailed pageviews/custom events according to the resolved regional policy and visitor choice, including withdrawal. It does not install Analytics or enable it merely by attaching Cookie. With the switch off (the default), Analytics collects independently. With control enabled, its description is automatically included under each region’s enabled Analytics purpose; no duplicate custom service is needed. Its separately enabled minimal page counter remains independent of consent; detailed Cookie interaction events always require an explicit Analytics grant. Use `$siteos-analytics` for installation, custom events and reports, and verify both script load orders.

Prefer Basic Consent Mode for the initial pilot. Advanced Consent Mode permits cookieless Google requests before consent and needs an explicit decision and verification. Do not use a timeout as permission to run consent-required tags.

For custom code or non-Google GTM tags, read [Service permissions and transitions](references/service-permissions.md).
Use the exact service permission, keep initialization separate from conversions, and verify withdrawal.
Google `adsGranted` is not a general marketing permission. The browser API is not a hosted MCP/CLI command.

For native GA4 withdrawal control in Cookie 11.5+, set `draft.integrations.ga4MeasurementIds` to the verified IDs (maximum 20) in the full draft, select `google-analytics`, and publish when authorized. Keep first-execution consent triggers; this setting does not install GA4. Do not combine competing native and Custom HTML flag owners.

For a GA4 Google tag, follow [GA4 with GTM](references/ga4-gtm.md): grant-triggered initialization, explicit withdrawal disable, and actual network verification. Consent checks alone do not unload an already running Google library. CLI 2.3.1+ distinguishes the GTM container bootstrap from Google collection and recognizes regional GA4 endpoints.

For GTM:

1. Prefer the importable SiteOS custom template from the application origin's `/integrations/gtm/siteos-cookie.tpl`. Copy its public key, runtime, config, analytics and receipts URLs from `cookie installation`. Do not claim a Community Template Gallery listing unless it has been verified.
2. Set **Consent Initialization – All Pages**. The template sets denied defaults synchronously with `setDefaultConsentState` and forwards runtime updates with `updateConsentState`; do not replace those APIs with queued `gtag` consent updates in Custom HTML.
3. Configure consent checks and triggers for each Google and non-Google tag. `cookie installation --json` returns `gtmRecipes` for GTM channels: the custom event and, for non-Google tags, the `siteosServicePermissions.<service>.allowed` Data Layer Variable for each configured service. Follow them instead of inventing trigger names. Blocked tags must be able to fire on the same page after consent; merely changing a consent state does not guarantee every blocked tag is retriggered. Verify actual events and requests in Tag Assistant.
4. Audit optional scripts outside GTM too. The container cannot retroactively prevent an earlier script from executing. Test fresh and returning visits, delayed/blocked CMP loading, GPC, refusal and withdrawal before publishing the container.

A template installation and a container publication are separate actions. This CLI does not inspect or edit GTM containers; use an available authorized GTM tool or provide exact manual instructions. Do not publish a container without user authorization. Gallery distribution is separate from Google CMP certification/IAB TCF support; do not claim either from a working Consent Mode integration.

## Verify and report evidence

Check `SiteOSCookie.getRuntimeStatus()` and `siteos-cookie:lifecycle` as well as the GTM result. The loader retries script failures; the runtime retries transient configuration failures with bounded deadlines. A terminal error exposes Retry privacy controls. Test manual recovery. GTM bootstrap success is not Cookie readiness; a saved choice or essential-only policy can correctly produce readiness without showing a banner.

Verify a representative real route set in a fresh browser: first visit, Reject, Accept, granular settings, reopening, withdrawal, reload/repeat visit, material-policy changes, GPC, locales and every enabled regional rule. Inspect requests and storage before and after choices, including scripts outside GTM. Check keyboard/focus, mobile safe areas, long text, widget collisions and glass over actual content. Include Safari/WebKit for the pilot; Chrome alone is not cross-browser acceptance.

Check the actual published runtime/config endpoints, revision, strict failure behavior and installation observation. A handshake only proves the runtime was seen; it does not establish correct tag classification or legal compliance. Run `npx @siteoshq/cli cookie analytics --range-days 7 --json` only for actual aggregate observations.

Run `npx @siteoshq/cli cookie verify --json` from the selected website repository. Use `--url /pricing` for another same-origin route and `--browser webkit` for WebKit. If the local browser is missing, follow the command's exact Playwright browser-install instruction, then rerun. Verification uses fresh isolated contexts, public runtime consent actions and actual network/storage observations; it does not reuse an authenticated browser or submit forms. It makes real visits, so installation signals and aggregate consent events may increase. It does not navigate between subdomains or click the website's custom privacy links; complete the additional scenarios in [Domains and privacy links](references/domains-and-privacy-links.md) when applicable.

The CLI does not switch a live visitor's policy/region or test repeated-grant deduplication. Verify those
transitions separately using controlled fixtures or an authorized publication; a CLI pass alone does not cover them.

Withdrawal deletes each withdrawn service's catalog storage plus the first-party cookies and web storage that Cookies table rows link to it (runtime 11.14.0, outside the consent hash). When a scan finds a service's storage, confirm the row with its service so withdrawal removes it; third-party cookies and IndexedDB cannot be removed by the page.

Studio's Installation lists manual checks SiteOS cannot verify from the website: GTM order in Tag Assistant, Advanced Consent Mode and custom services after refusal and withdrawal. A confirmation is saved in the draft (`manualChecks`) for the exact settings it covers and is asked for again when they change; it is never a change to publish. Only a person who performed the check confirms it: never add or keep `manualChecks` in a draft you prepare unless the user confirmed that check for the current settings.

Keep the complete JSON report with its publication revision, runtime versions, Edge region, scenarios, unknown origins/storage, timestamps and limitations. Reports stay local; Studio does not store or certify them. Exit 0 means the observed scope passed. `needs-review` and `failed` return exit 1; never hide this with `|| true`. Unknown resources, Advanced Consent Mode, delayed tags, first-party/server-side collection, visual/keyboard checks and GTM Tag Assistant need separate review. A single route or one observed country does not prove all routes or regions. Repeat on representative routes and invalidate evidence after website/configuration changes; reports expire after 24 hours.

To restore a published revision into the draft, prepare `{"revision":1,"expectedDraftVersion":3}` using current values and run `npx @siteoshq/cli cookie restore --input <restore.json> --json`. This changes the draft only; review and explicitly publish it to roll back visitor behavior.

Report separately: draft saved, publication activated, installation observed, scenarios verified, unresolved issues and untested scope. CLI 1.2.0 adds schema, validation, regional resolution, browser verification and draft restoration. There is no standalone diff, receipt-export or server-hosted continuous-scanning command. Discovery runs locally through the CLI; MCP reads catalog and saved evidence only. Do not invent these or the obsolete `cookie:pilot:preflight`.

The public installation key and snippet are browser safe. Auth grants, internal delivery credentials and receipt data are not. Never inspect private CLI state or `.env`, reuse browser sessions for API management, or export individual consent receipts as part of routine analytics. Do not fabricate runtime activity when no observations are available.

For Analytics across related websites, use the Analytics skill's
[linked website workflow](../siteos-analytics/references/linked-websites.md). Each hostname must be
in Cookie's published scope; Analytics registration alone does not publish or authorize Cookie.
Preserve the banner's existing consent-sharing setting. A valid shared choice on its published
subdomains remains valid without an extra Analytics prompt; Analytics does not enable sharing.
Different banners keep independent choices. Anonymous Analytics on both sites needs no Cookie
connection unless a separate published website gate already applies.

## Cloud cookie scans

CLI 2.36.0 and a compatible hosted application expose `cookie scans list`, `run`, `inspect --id`,
`cancel --id`, and `schedule --input`. Use the selected Project/environment. A manager can run/cancel
and save schedules through `cookie:scans:manage`; workspace viewers can read reports.
Read `cookie scans list --json` first: `available=false` means a published banner or hosted executor
is missing. Do not treat an accepted queue response as a completed scan.

For an authorized scan, use `cookie scans run --idempotency-key <uuid> --json`; retain that UUID if
retrying an uncertain response. Read the returned ID with `cookie scans inspect --id <id> --json`
until terminal. Review pages, incomplete scenarios, issues and unclassified observations separately.
Report `classifications` are advisory: use their source, confidence and reference details to
research unknown storage, never as proof of a vendor, purpose or consent outcome.
The browser exercises first visit, rejection, acceptance, withdrawal and GPC; synthetic visits may
appear in analytics/consent records. Values and payloads are excluded. Unknown storage/origins need
review and do not prove a consent violation. Partial evidence cannot establish recovery.

Scheduling is an explicit write. Build its JSON from the returned settings using `expectedRevision`
and these fields: `enabled`, `cadence` (`weekly`/`monthly`), `weekday` (1–7), `time` (HH:mm), `timeZone`
(IANA), `priorityPaths`, `excludedPaths`, `maxPages` (1–50). Monthly means the first day. Remove
read-only `revision`, `origin`, `nextRunAt`, `pausedReason`. Preserve the inspected environment;
never enable another site's schedule or enlarge its scope implicitly. Read back the saved settings.
Notifications use configured Integrations destinations in the Scans UI; CLI has no destination-write
command. A manual pass does not prove scheduled execution, delivery or legal compliance.

## Cookie inventory

CLI 2.38.0 and a compatible hosted application expose `cookie inventory list`, `review --input`
and `apply --expected-draft-version`. The inventory combines finished scans of the selected
Project environment into cookies, storage and third-party service requests with an advisory
`proposal`. Workspace viewers can read it; reviewing and applying need Cookie draft authority.

Review input is `{"items":[{"id":"…","expectedVersion":1,"action":"confirm"}]}` with up to 100
items. `confirm` may set `serviceKey` (a listed option or `null`), `vendor` for a new service,
`privacyUrl` (the vendor's HTTPS privacy policy, which a new service needs when the proposal has
none) and `purposeKey`; `ignore` and `reset` take no extra fields. Take the link from the vendor's
own website, never guess it. Confirm only what the evidence and the website owner support; never
confirm a vendor or purpose from a name alone.

`apply` uses the `draftVersion` from `list` and saves the inventory plan to the draft: missing
catalog presets, new custom services for confirmed vendors with an HTTPS privacy URL, and Cookie
Declaration rows for confirmed cookies and storage. Read `plan` from `list` first to see what will
change. It never publishes; review and publish the draft separately. A conflict means the draft
changed.

## Cookie Declaration

Confirmed inventory items become rows of the public Cookie Declaration when applied to the draft;
draft rows live in `declaration.items` (at most 300) and never request a new visitor choice. Each
row has `key` (`d-` plus lowercase letters, digits and hyphens, unique), `storage` (`cookie`,
`local-storage`, `session-storage` or `indexed-db`), `name`, `match` (`exact` or `prefix`),
optional `domain` (cookies only), `party` (`first` or `third`), `lifetime`, `serviceKey` (a selected
service or `null`), `purposeKey` and optional `description` by locale. Preserve existing rows when
editing; add rows from inventory evidence rather than guesses.

After publication, `cookie installation --json` returns `delivery.declarationSnippet`: place it on
the cookie or privacy policy page where the table should appear, and link that page from the
banner's privacy policy URL. It loads the published rows from Cookie Edge, follows the page
language and adds a button that reopens preferences. Do not invent row descriptions; use the
evidence or leave them for the owner.

End-to-end from chat: run and inspect a cloud scan, read `cookie inventory list`, confirm or ignore
items with the owner, `apply`, review the draft diff, publish when authorized, place the declaration
snippet, then run another scan to verify.

## Automatic blocking

For a direct installation, `draft.blocking = {"mode":"auto"}` compiles rules from selected catalog
services and enabled custom services with configured origins and `activationStrategy: "after-consent"`.
Matching scripts, iframes and image pixels are held for activation until the runtime permits the
service under the regional policy and visitor choices, including applicable GPC. Necessary services,
native SiteOS Analytics and the known Google services in Advanced Consent Mode are excluded.
The Google rules target `gtag/js` with the service's ID prefixes, not the GTM container.

Confirmed scan inventory can supply origins when `apply` creates a **new** custom vendor service:
it copies up to 20 unique HTTPS origins from that vendor's confirmed request items into the
service's `blockingOrigins`. Cookies or storage items alone supply no request origins. Existing
custom services are not enriched; review and edit their domains separately when needed. Confirm
the vendor and purpose with the owner, review `plan`, then apply to the draft. A scan, proposal or
inventory application alone does not publish or enable blocking. Review shared hosts carefully:
a custom service's `blockingOrigins` (Studio: **Domains to block**, at most 20) hold
`https://cdn.example.com` for every path on that exact hostname or, with runtime 11.16+,
`https://*.example.com` for the domain and every subdomain (never a bare suffix such as `*.co.uk`,
and never the website's own host). They are enforcement only: publishing a change keeps visitors'
choices. Older services may also list `lifecycle.scriptOrigins`, which still block. Registry vendors
and Trace domains arrive with suggested domains that the owner reviews. Never use hosting or CDN
domains shared by unrelated services or a whole company's websites such as `*.microsoft.com`.

After reviewing and publishing the draft, use the top-level `snippet` from
`cookie installation --json`. Its selection follows the current draft, so receiving a blocking
snippet does not prove that blocking rules are published. Verify the active published revision.
Keep the synchronous blocking loader early in `<head>`, before vendor resources, without `async`
or `defer`. Preserve any prepended GPP stub: raw `delivery.blockingSnippet` omits that stub.
GTM installations and the inline recovery snippet do not deliver the blocker.

This is bounded browser interception. It cannot undo executed scripts or control inline code,
server-side tags, fetch/beacon calls or pixels created with `new Image()`. Explicit
`data-siteos-cookie-ignore` resources bypass it. Parser preload can download a script before its
execution is held, and parser-created iframe/image requests may start before interception; do not
promise zero requests before consent or classify a script request alone as an execution leak.

Cookie Edge returns the ordinary loader if published rules or the blocker asset cannot be loaded,
so a visible banner does not prove blocking is active. Verify on a fresh page with a cloud scan
and browser execution/storage evidence before and after the relevant visitor choices. Loader
responses can be cached for five minutes. Publishing without `blocking` removes the blocker from
subsequent loader responses after cache refresh; it does not remove interception from an open page.

## US privacy signals (IAB GPP)

For US advertising partners such as Google AdSense, set `draft.gpp = {"mspa":"not-signatory"}`
and publish when authorized. It reports sale/sharing, targeted advertising and GPC through the IAB
GPP `__gpp` API (US National section) and never asks visitors to choose again. Use
`"opt-out-option"` or `"service-provider"` only when the owner confirms their company signed the
IAB MSPA. With the website script, use the `snippet` from `cookie installation --json`: it starts
with `cookie-gpp-stub.js`, which must stay before advertising tags. GTM installations need that stub
added to the page head outside GTM. Verify with `__gpp("ping", console.log)` on a US visit. GPP does
not cover EEA advertising, which needs IAB TCF and a Google-certified CMP; SiteOS does not claim either.
