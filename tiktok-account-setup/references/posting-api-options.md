# Official TikTok posting API options for a single-account owner (read from official pages, 2026-11-19)

Only official pages were read; the business API pages need JavaScript and were read through a text proxy. Review rules and forms change often; re-check after 30 days. Items marked inference are judgment, not official statements.

Summary: there are three official routes. Routes A and B (the developer platform's Content Posting API) are built for apps serving a wide audience and are very likely to fail audit if you only post to your own account. Route C (TikTok for Business, Accounts API) explicitly allows publishing to owned accounts, but requires company credentials.

| Route | Can it post publicly? | For one owner posting to their own account |
|---|---|---|
| A. Developer platform, Content Posting API, Direct Post (`video.publish`) | Without audit: private ("self only"), and the account must be private; public only after audit | Fails the audit rules: "A utility tool to help upload contents to the account(s) you or your team manages" is a listed non-pass example; app review guidelines say "Apps must not be for private or personal use" |
| B. Developer platform, upload to inbox (`video.upload`) | Not public: uploads as a draft; the person taps the inbox notice in the app and publishes | The app must still be approved for `video.upload`; same "no self-use tools" review applies; no way around it |
| C. TikTok for Business, Business API, Accounts API, `/business/video/publish/` | Official text: "publish a public video post to an owned TikTok account"; the page does not say unaudited posts are private | The only official front door explicitly meant for your own accounts; needs the gates below |

## Route C gates (official wording)

| Gate | Requirement | Source |
|---|---|---|
| 1. Company developer profile | A company-domain email; a company website on your own company domain, not a personal site; "Currently, we are unable to onboard personal accounts or individual developers"; type options include Technology Company, Direct Advertiser, Agency; result in about 3 business days. | https://business-api.tiktok.com/portal/docs/register-as-a-developer/v1.3 |
| 2. Developer app with the "TikTok Accounts" permission | The official example is an "in-house TikTok ad buying tool"; the description should say use is "limited only to internal organizational use, or shared with other external accounts", so internal use is an accepted wording; review 2-3 business days; at most 5 apps per developer. | https://business-api.tiktok.com/portal/docs/create-a-developer-app/v1.3 |
| 3. Accounts API access form | Since 2026-03-20 a form must be filled before applying for an app with the "TikTok Accounts" permission: company legal name and website, proof of business (documents, or a Business Center ID with verified company info), a use case (must explain why the API is necessary rather than TikTok's native tools or app), a screen recording or prototype, expected number of authorized accounts (lowest tier "Less Than 10"), developer type (including Direct Advertiser). Review time and approval criteria are not published. | https://business-api.tiktok.com/portal/docs/accounts-api/v1.3 |
| 4. Video hosted on a verified domain | Since 2023-11-16, unverified video URLs cannot be used; verify a domain with a DNS TXT record or a signed file at a path. The API accepts only `video_url` (a publicly reachable URL); it does not accept local file upload. | https://business-api.tiktok.com/portal/docs/manage-url-properties/v1.3 |
| 5. Account owner authorization | The owner opens the app authorization link; access credentials expire in 1 day, refresh credentials in 1 year, after which the owner must authorize again. | https://business-api.tiktok.com/portal/docs/accounts-api-authentication/v1.3 |

- Allowed use: "Authorized Uses: Manage the organic presence of brands or creators' owned accounts on TikTok, including: Publishing video or photo posts". Forbidden: "Download TikTok videos and images...or migrate content to another TikTok account or other social media platforms" (https://business-api.tiktok.com/portal/docs/accounts-api-overview/v1.3).
- Account levels: a normal account is a "General TikTok Account (Personal Account)"; one linked in TikTok for Business or an unverified Business Center is "Advanced Access"; after business verification it is a "Verified Business Account". The publishing page does not state which level is required to be authorized for posting (the Business Messaging page does require Advanced Access or verified). Not found.
- Limits: per account 6 video posts per minute, upper limit 15 per day; one video 3 to 600 seconds, up to 1 GB, mp4/mov/webm, width and height at least 360; caption up to 2,200 characters. The API has `is_brand_organic` (own promotion, shows "Promotional content") and `is_ai_generated`, and `upload_to_draft` (needs `video.upload`). Source: https://business-api.tiktok.com/portal/docs/publish-a-public-video-post-to-an-owned-account/v1.3
- Rate limit: 40 reads and writes per minute per account; app total depends on global tier (Basic 600 per minute). Source: https://business-api.tiktok.com/portal/docs/accounts-api-rate-limits/v1.3

## Routes A and B, official wording

| Question | Wording | Source |
|---|---|---|
| Two modes | Direct Post: "post content directly to TikTok", scope `video.publish` "Directly post content to a user's TikTok profile". Inbox upload: scope `video.upload` "Share content to creator's account as a draft to further edit and post in TikTok". | https://developers.tiktok.com/doc/content-posting-api-get-started ; https://developers.tiktok.com/doc/tiktok-api-scopes ; https://developers.tiktok.com/doc/content-posting-api-get-started-upload-content |
| Limits without audit | "All content posted by unaudited clients will be restricted to private viewing mode." At most 5 users posting within 24 hours; the account must be private when posting; only `SELF_ONLY`; to go public the owner must make the account public and change each post to "Everyone". | https://developers.tiktok.com/doc/content-sharing-guidelines |
| Can a single-account tool pass audit? | No. Audit guideline "Intended Use": "API Clients must not be limited to test applications and should be intended for a wide audience, not limited to internal groups/private use"; failing example "A utility tool to help upload contents to the account(s) you or your team manages". App review guidelines (updated 2026-08-04): "Apps must not be for private or personal use" and "Apps that are still in development or testing will not be approved". | same; https://developers.tiktok.com/doc/app-review-guidelines |
| What the audit asks for | A complete public website with privacy policy and terms visible on the home page; a detailed explanation for each permission; at least one full-flow demo video (up to 5, 50 MB each; unapproved apps must record in the sandbox); a usage estimate on the Direct Post form; review takes "several days to two weeks". | app review guidelines; https://developers.tiktok.com/doc/getting-started-faq |
| Sandbox as a substitute | "Sandbox mode does not offer access to Content Posting API for public videos"; sandbox allows up to 10 target accounts and needs no review. | https://developers.tiktok.com/doc/add-a-sandbox |
| Is inbox upload exempt from audit? | No. "Your app must be approved for the `video.upload` scope." The private-only restriction is written on the Direct Post page; the inbox page does not state a restriction for unaudited apps (who decides: not found). Because the self-use review rule covers the whole Content Posting API, do not expect to bypass it this way. | the two pages above |
| Does a person have to tap | Yes: "they must click on inbox notifications to continue the editing flow in TikTok and complete the post". Not fully automatic. | https://developers.tiktok.com/doc/content-posting-api-get-started-upload-content |
| Daily limits | Direct Post: about 15 posts per 24 hours per creator account ("typically around 15 posts per day / creator account"), shared across all Direct Post clients; 6 requests per minute per credential. Inbox: at most 5 pending uploads in 24 hours (over that returns `spam_risk_too_many_pending_share`); 6 per minute. There is also an "active creator cap" based on the usage estimate on the audit form. | https://developers.tiktok.com/doc/content-sharing-guidelines ; https://developers.tiktok.com/doc/content-posting-api-reference-upload-video ; https://developers.tiktok.com/doc/content-posting-api-reference-direct-post |

## How to proceed (inference)

1. To publish publicly through an official API for your own accounts, only route C is realistic. Routes A and B collide with a written audit rule for single-account tools.
2. Route C is gated by company credentials, not engineering: a company-domain email, your own company website (individual developers are not accepted), a domain you can verify for hosting videos, and business documents.
3. The access form asks why you must use the API instead of TikTok's native tools; for one account and a few posts per day that justification is weak. Approval criteria are unpublished; the outcome is only known by submitting.
4. Until approved, a manually operated web uploader with the built-in schedule feature is the fallback; treat anything automated as a gray area (see the automation section of the main skill).
5. Third-party schedulers post through their own audited apps; that is a different thing from applying yourself.

## Not found
- How long the Accounts API access form review takes, and its approval criteria.
- Whether the posting endpoint requires a particular account level (personal, linked, verified).
- Whether an unaudited `video.upload` app is also restricted to private.
