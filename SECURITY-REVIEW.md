# FRAN7 Security Review

**Reviewed:** 2026-12-05

## Scope and method

Static review of the first-party HTML/JavaScript, Supabase Edge Functions, and
SQL migrations for XSS, SQL injection, password handling, abuse controls, CSP,
and database error disclosure. No attack payloads were sent to the production
site or database. The live Supabase project and hosting configuration were not
available for verification.

## Findings

| # | Severity | File | Lines | Vulnerability | Confidence |
|---|----------|------|-------|---------------|------------|
| 1 | ⚪ LOW | Supabase project settings | N/A | Server-side Auth rate limits and CAPTCHA settings are managed outside this repository; their deployed values could not be verified. This is a deployment check, not a confirmed vulnerability. | 9/10 |

No SQL injection path was identified in the reviewed application code: database
access uses the Supabase client query builder, and migrations contain static
SQL rather than interpolated user input. Public comments are rendered with
`textContent`; collection-page text is now built with DOM APIs rather than
interpolated into HTML. No exploitable XSS path was confirmed in the inspected
flows.

Supabase Auth handles password storage and verification on the server. The
frontend does not hash passwords or write them to store tables. Supabase Auth
uses bcrypt for password hashing.

## Changes and deployment requirements

- Added a CSP meta policy to first-party pages. External scripts are restricted
  to the site and the specific CDNs used by the app; object embeds are blocked.
  Exact hashes authorize existing inline scripts and event handlers, rather
  than permitting arbitrary inline code. Refresh those hashes whenever the
  inline source changes. Meta CSP cannot set `frame-ancestors`; configure that
  and other HTTP security headers at the CDN/proxy.
- Removed use of database/provider response detail in the support-agent auth
  error message; the page now uses a generic message.
- Collection-page URL parameters are checked against own properties of the
  fixed collection map, and their displayed text is assigned as text.
- Confirm Auth Rate Limits in the Supabase dashboard. The AI rate limit is only
  active after its migration and Edge Function are deployed; source presence
  does not prove remote deployment.

## Safe verification

- Reviewed database calls for raw SQL construction; none was found in the
  first-party client.
- Reviewed HTML insertion sinks. Remaining `innerHTML` uses are fixed markup
  or content escaped before insertion; database comments use `textContent`.
- Confirmed user-facing authentication and database failures use generic
  messages. Runtime testing against the live service and load/rate-limit
  testing require a separately authorized staging project.
