# Managing API keys

> Source: https://atptoken.ai/docs/console-keys/

The Create key wizard walks you through naming the key, choosing (or creating) the workspace and project, and, if you want, adding starting credits. A key always belongs to one project and inherits that project's models and credit balance.

> **The secret is shown only once**
>
> Keys start with `atp-` and are 92 characters long. The full secret is displayed only when you create the key, so copy it then and store it safely. After that, only the prefix is visible.

## Find and revoke keys

The **API keys** page lists every key in the organization across all workspaces and projects. Search by name or prefix, filter by workspace, and revoke a key at any time. Revoked keys stop working immediately but stay on the list for audit.

## Replace a leaked key

If a key ends up in a public repository, a chat or a screenshot, treat it as leaked. Only a workspace admin or above can create or revoke keys.

1. **If someone may be using it, revoke it first.** Find it by its prefix on the **API keys** page and choose **Revoke**. Your own services that use it stop too, and get `401` with `token_revoked`.
2. **Create a new key in the same project** and put it in your services. It gets the same models and credits.
3. **If you haven't revoked the old key yet, do it now.** Its **Last used** time shows whether anything still calls it.
4. **Look for requests you didn't make.** Open **Usage → Request logs**, choose the project and the last 7 days, and check the caller column.

## One key per project

With one key per project, you can trace spend and access to a specific project. [One project, one key](https://atptoken.ai/blog/one-project-one-key/) describes this setup in more detail.

## Next steps

- [Authentication](https://atptoken.ai/docs/auth.md) — Where the key goes in a request.
- [Workspaces & projects](https://atptoken.ai/docs/resources.md) — Set the models and credits a key inherits.
- [Usage & logs](https://atptoken.ai/docs/monitoring.md) — See per-key token totals and requests.
