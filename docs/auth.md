# API authentication: where your key goes

> Source: https://atptoken.ai/docs/auth/

The Gateway reads your project API key from any of the locations below. `Authorization: Bearer` and `x-api-key` both work on every endpoint, and the Gateway also reads the `x-goog-api-key` header that the Google GenAI SDK sends. The official OpenAI, Anthropic, and Google GenAI SDKs therefore need only a new base URL and key. The Gateway strips the key before forwarding the request.

## Get a key first

Keys are not issued by the API. Sign in at [atptoken.ai](https://atptoken.ai), then pick or create an organization → a workspace → a project, and create the key inside that project. A key belongs to one project: that project decides which models the key may call and whose balance it uses. See [Managing API keys](https://atptoken.ai/docs/console-keys.md).

## Where the key goes

| Location | Used by |
|---|---|
| `Authorization: Bearer atp-…` | OpenAI SDK, curl |
| `x-api-key: atp-…` | Anthropic SDK (`api_key=`), curl |
| `x-goog-api-key: atp-…` | Google GenAI SDK |
| `?key=atp-…` | Gemini REST clients. This query param is scrubbed from logs, but prefer a header when you can. |

## When authentication fails

A missing, disabled, expired or unknown key returns `401` with `token_revoked` and the message "API key has been revoked or does not exist". First check that the header actually went out, then check the key itself.

Two other errors look similar but aren't about your key:

- `401` with `authentication_error`: the model's service refused the call. Use another model and send us the `x-request-id`.
- `403`: a JSON body means the project hasn't enabled the model. An HTML page means the URL is wrong, usually a base URL without `/v1`.

See [Error codes](https://atptoken.ai/docs/errors.md) for the full list. If a key has leaked, follow the steps in [Managing API keys](https://atptoken.ai/docs/console-keys.md).

## Signing in to the console

To create a key, top up, or use the Console API, a person has to sign in at [atptoken.ai](https://atptoken.ai) in a browser. The console has no API key, service account, or machine sign-in.

### Sign in with Google or GitHub

Sign in with Google (including Google Workspace accounts) or GitHub.

You don't need an account first. If that Google or GitHub account isn't linked to one yet, the sign-in page asks you to agree to the Terms of Service and Privacy Policy, then creates your account and links it. You can also enter a referral code there. Your Google or GitHub account needs a confirmed email address.

If that email already has an ATP Token account, no new account is created and the accounts are not merged automatically: sign in the way you did before, then connect Google or GitHub from the account page. You can still create an account with a work email on the [sign-up page](https://atptoken.ai/signup/).

Your first sign-in on a new account asks you to set up two-factor authentication (an authenticator app) before you can use the console.

### Human verification when you create an account

Creating an account and signing in for the first time each require a human-verification check that only works in a browser. A request without an answer returns `400` with `reason: "captcha_required"`; one whose answer fails the check returns `400` with `captcha_invalid`.

## Next steps

- [Managing API keys](https://atptoken.ai/docs/console-keys.md) — create project keys and revoke them
- [Error codes](https://atptoken.ai/docs/errors.md) — what a `401` means and what to check first
- [Quickstart](https://atptoken.ai/docs/quickstart.md) — send your first request with a project key
