+++
title = "SMS Pumping: How a Public API Docs Page Became an SMS Bill"
date = 2026-11-04

[taxonomies]
categories = ["post"]
tags = ["security", "sms", "fraud", "oauth", "asp.net", "incident"]
+++

On November 4, 2026, about 1,000 bot accounts signed up in ten minutes and several hundred verification texts went out. The accounts were random ten-letter `@gmail.com` addresses, and nobody ever logged into them. The attacker did not want the accounts. They wanted **the texts to be sent.**

This post covers what the attack was, how it got in, how it is usually stopped, and what we actually did.

## 1. The attack: SMS pumping

**SMS pumping** (SMS toll fraud, or AIT: Artificially Inflated Traffic) abuses the billing model of any service that sends verification texts.

1. The attacker gets hold of a range of numbers in a country with expensive SMS termination, or works with the carrier that terminates them.
2. They push those numbers into any flow that **lets anyone trigger a text**: sign-up, password reset, login OTP.
3. Every time we pay our SMS provider for a message, the terminating carrier takes a fee, and the attacker gets a cut of it.

The attacker never has to break into anything or steal data. They only have to call a normal feature, normally, many times. That is why ordinary intrusion detection rarely sees it. There are no errors. Every response is a 200.

Per-message cost varies by country. Roughly (security vendors' estimates):

| Item | Per message |
| --- | --: |
| What we pay for the SMS | $0.05–0.50 |
| Terminating carrier's share | $0.05–0.20 |
| Attacker's share | Part of the carrier's share |

Ours was a few hundred messages, so the bill was small. But the sequence was **reconnaissance → ten minutes of sending → several days of checking that the token still worked.** It is safer to read that as a test run before the real one.

## 2. How it gets in

### The usual path

The most common entry is a public sign-up form. A bot hits the form, or the API behind it, and puts expensive numbers in the phone field. A CAPTCHA on the form does nothing if the bot **calls the API directly and skips the form.**

### Our case: not the form, but an admin API

The logs showed the attacker never used the sign-up form. Instead:

1. They got a token with the OAuth **client credentials** grant. That grant is for server-to-server calls, not user login.
2. With that token they called the identity server's **admin API** and created a user whose phone number was one of their expensive numbers.
3. They called the verification SMS endpoint to text that number. That endpoint serves people who are still signing up, so it was **open without a token.**

They repeated this for every account. Only step 2, creating the user, needed the key.

We confirmed it was not a user token from the SQL that ran inside each token request. User-login grants read the user table and the persisted-grant table. Client credentials reads only the client tables. Every one of the 330 token requests that belonged to the attack read only the client tables. None touched the user table.

| | Reads user table | Reads persisted grants | Requests |
| --- | --- | --- | --: |
| Attack requests | No | No | 330 / 330 |
| Control: user login | Yes | Yes | 247 |
| Control: internal service-to-service | No | No | 10,385 |

So the attacker **had a client id and a client secret.** Where did the secret come from?

### Where the secret leaked: an API docs page that needed no login

Our API serves an API reference page built with Scalar. Early in development, to let people try the API straight from the docs, someone filled in the client credentials flow **including the secret.** The page opened without login, in production too.

The configuration the page served looked roughly like this (values hidden):

```json
"ClientCredential": {
  "flows": {
    "clientCredentials": {
      "tokenUrl": "https://<identity server>/connect/token",
      "clientSecret": "<production secret, plain text>",
      "selectedScopes": ["<api>", "<identity admin api>"],
      "x-scalar-client-id": "<client id>"
    }
  }
}
```

Token URL, client id, secret and admin scope, **all on one page.** The attacker only had to read it, get a token, and call the admin API.

To be honest, this page is not a confirmed path. There was a second client with the same rights, and the identity server did not log the client id when it issued a token. We never managed to tell which key was used. But this was the only one published in plain text on the internet.

The setting came in with the project's first scaffolding commit. Three later PRs edited the same block, and no review mentioned the secret. Another service built from the same scaffolding had fixed this exact problem a month earlier. The fix was never carried over.

### How a token with no user became an administrator

The admin API's user management endpoints required "the admin API scope, and the Administrator role." A client credentials token has no user, so you would expect it to have no role either. But the authorization policy looked for the role in three places.

```csharp
if (context.User.HasClaim(c => c.Type == JwtClaimTypes.Scope && c.Value == adminApiName))
{
    if (context.User.HasClaim(c => c.Type == "role" && c.Value == "Administrator")) return true;
    if (context.User.HasClaim(c => c.Type == ClaimTypes.Role && c.Value == "Administrator")) return true;
    if (context.User.HasClaim(c => c.Type == "client_role" && c.Value == "Administrator")) return true;
}
```

The third line is the problem. IdentityServer puts a client's registered claims into its tokens with a `client_` prefix. So **if the client itself carries `role=Administrator`, it passes as an administrator without any person involved.** The setting was presumably added so a backend could manage users. The result was that one line of that client's secret was administrator access.

### Why the rate limit did not help

The SMS endpoint did have a rate limit: more than a few sends to the same user within a window were blocked. The problem was that it counted **on the user record.** The attacker created a new user for every number, so every user was always on their first request. The limit never fired.

One leaked key opened two doors at once: administrator access, and a way around the rate limit.

## 3. How it is usually stopped

It helps to split SMS pumping defence into two layers: **protecting the sending itself**, and **protecting the keys that can trigger a send.** Our key layer failed, and that key let the attacker walk around the rate limit in the sending layer.

### Protecting the sending

- **Country restrictions.** Do not send to countries you do not serve. Most SMS providers support a country allowlist (geo permissions). It is the cheapest and most effective control.
- **Rate limits.** Per IP, per phone number, and **per number prefix.** Pumping often uses consecutive numbers from one range, so prefix limits work well. **Do not count per user account.** The attacker can create as many accounts as they like.
- **Conversion monitoring.** Track the share of sent codes that are actually entered. Real users mostly enter them. Pumped traffic almost never does. Alert when a country's or a range's conversion suddenly drops.
- **Another check before the text.** Put email verification or a CAPTCHA before the SMS. It only counts if the **API** enforces it, not just the form.
- **Number lookup.** Check the line type before sending: mobile, virtual, premium.
- **Provider fraud controls and spend caps.** Major SMS providers offer pumping detection. Set daily volume or spend limits, with alerts.

In ASP.NET Core the built-in middleware covers rate limiting:

```csharp
builder.Services.AddRateLimiter(options =>
{
    options.AddPolicy("sms", context =>
        RateLimitPartition.GetFixedWindowLimiter(
            context.Connection.RemoteIpAddress?.ToString() ?? "unknown",
            _ => new FixedWindowRateLimiterOptions
            {
                PermitLimit = 5,
                Window = TimeSpan.FromHours(1),
            }));
});

app.MapPost("/sms/verification", SendVerificationSms)
   .RequireRateLimiting("sms");
```

Per-IP is only a start. Attackers change IPs easily, so add per-number and per-prefix limits. Count by something the attacker cannot mint. A phone number is a resource they have to acquire. A user account is free.

### Protecting the keys

- **Never send a secret to a browser.** Not in a docs page, not in a frontend bundle, not in a config response. If it is in the browser, it is public.
- **Separate public and confidential clients.** Use one client for browser login (PKCE) and another for server-to-server calls. Sharing one forces you to switch off protections like "secret required" for the browser's sake.
- **Minimal scopes.** If a service does not need to create users or send texts, do not grant it that. Split one "whole admin API" scope into per-function scopes such as user read and user create.
- **Do not give machine clients a human administrator role.** A client claim of `role=Administrator` makes anyone holding that secret an administrator. Also check that your authorization policy does not read client claims in the same place as a person's roles.
- **Keep admin APIs off the internet.** Put them on a private network or restrict caller IPs. Then a leaked secret is useless from outside.
- **Prove possession instead of sending a string.** Authenticate clients with mTLS or `private_key_jwt`, and a leaked string alone is not enough to get a token.
- **Close API docs in production by default.** Turn them on explicitly only where needed.
- **A rotation ends when the old value is deleted.** An identity server issues a token if any registered secret matches. Adding a new value and updating config leaves the leaked one working.
- **Log the client id on every token issued.** Then next time you know at once which key was used.

## 4. What we did

### Close the leak first

We started by rotating the secret. But the new value was **being served on the same page.** Within hours the new secret was public again. So we did it again, in the right order.

1. Removed the code that put the secret in the docs page config and shipped it as a hotfix.
2. Requested the production page anonymously and confirmed the `clientSecret` field was gone.
3. Only then rotated the secret again, **to a value that had never been exposed.**

The lesson is simple: **a secret rotated before the leak is closed is not rotated.**

### Add a test so it cannot come back

Reviewing the configuration code did not catch this. Three PRs walked past that block. So we added a regression test that checks **the rendered page, not the configuration.** It requests the docs page from a test server and asserts the response has no `clientSecret`. If someone puts a secret back later for convenience, the test fails.

### Close the docs in production

Even without the secret, there is no reason for production API docs to be public. We added a per-environment switch. When it is not set, the docs and the OpenAPI document return 404. Development and test environments turn it on explicitly.

### Look for the same shape elsewhere

The investigation turned up a few similar holes. One endpoint returned an external messaging platform's token and app secret in HTTP responses, and we closed it too. A secret left in another docs page was cleaned up. To check whether that messaging token had actually been abused, we matched the delivery-status webhooks the platform sends against our own send records. There was no sign of bulk sending.

### Fix the SMS sending on the identity server too

The SMS endpoint's own weaknesses were a big part of why this worked, so the identity server's sending path was fixed as well. It lines up with the standard defences above.

- **Sending an SMS requires a token.** It can no longer be called anonymously. A user token may only send to its own number.
- **Caps that are not per user.** Global, per-country and per-IP send caps. Creating new users does not get around them.
- **Destination countries are restricted.** The SMS provider's console now only allows the countries the service operates in.
- **The message body no longer comes from the request.** The app name in the request used to go straight into the text. It is now ignored.

### Treat both candidate keys as compromised

Since the logs could not tell which key was used, both candidates went on the rotation list. Turning on the identity server's event log and HTTP log went on the list as well.

## 5. Summary

- **SMS pumping targets billing, not systems.** No errors, every response a 200. If you are not watching cost or conversion, you will not see it.
- **Sending-side defences (country limits, rate limits, conversion monitoring) and key-side defences (no secrets in public, separate clients, minimal scopes) are both needed.** A CAPTCHA on the form does nothing when someone calls the admin API directly.
- **Rate-limit by something the attacker cannot create.** A per-account limit disappears the moment a new account is made.
- **An administrator role on a machine client turns its secret into an admin password.** A token with no person behind it should not carry a person's authority.
- **An anonymous docs page publishes its configuration.** Values filled in for developer convenience go straight to production.
- **A pattern fixed in one place exists in others built from the same scaffolding.** When you fix it, look at the sibling repositories too.
- **Without logs you cannot confirm the cause.** One missing client id line meant we never knew which of two keys was used.
- **Close the leak, then rotate, then delete the old value.** In the wrong order, rotation means nothing.

For more on SMS pumping itself, [Group-IB](https://www.group-ib.com/blog/sms-pumping/), [CybelAngel](https://cybelangel.com/blog/sms-pumping-fraud-telecom-attack/) and the [Irish NCSC advisory](https://ncsc.gov.ie/pdfs/2506120143_SMS_Pumping.pdf) are good references.
