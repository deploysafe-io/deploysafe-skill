# DeploySafe skill

Scan your web app for security holes from inside your AI coding tool, then have the AI fix the ones you approve.

```
npx skills add deploysafe-io/deploysafe-skill
```

Works in Claude Code, Codex, Grok Build (formerly Cursor) and other tools that support [Agent Skills](https://agentskills.io). Free to start, no account needed for the first scan. Needs Node.js 18 or newer.

## What it looks like

You keep building as normal. When it matters, such as before you share or deploy the app, your AI offers a scan. An example, from a test app with holes planted in it:

> **You:** I'm about to share this with some friends, can you help me get it ready?
>
> **AI:** Before you do, want me to run a security scan with DeploySafe? It sends them the app's URL, not your code, and the first one is free.
>
> **You:** yes
>
> **AI:** Done. It found 5 issues. The two worst:
> 1. Your live Stripe secret key is in the JavaScript anyone can download.
> 2. `/api/users` returns every user's password hash without a login.
>
> Want me to fix these? You'll also need to replace that Stripe key, since it's already been public.

It asks before every scan and only changes what you approve. After the fixes, it can scan again to check they worked.

You can also ask for it any time: "run a DeploySafe security check". If your tool doesn't offer it by itself, add this line to the `AGENTS.md` file in your project:

```
Before I deploy or share this app, offer a scan with the deploysafe-security-check skill.
```

## What it looks for

[DeploySafe](https://deploysafe.io) scans the running app from the outside, the way an attacker would:

- Secret keys and `.env` files anyone can download
- Database tables anyone can read
- Pages and APIs with no login check
- Users who can see each other's data
- Payments that can be faked
- Missing security headers, exposed source maps and more

No scan finds everything. If a check couldn't run, the skill says so instead of calling that part safe.

## What it costs

- **First scan:** free, no account.
- **Second scan:** free with a DeploySafe account, no card. Your AI shows a short code to enter at [deploysafe.io/connect](https://deploysafe.io/connect).
- **After that:** scans use your DeploySafe credits. Your AI tells you the cost and asks first. See [pricing](https://deploysafe.io/#pricing).

There's also a limit on free scans per network and per site, and a daily limit for everyone.

## Apps that only run on your computer

The skill opens a temporary public link to the app for the scan, using a Cloudflare quick tunnel, or Pinggy if Cloudflare isn't available. It closes the link when you're done. While it's open, anyone who has the link can reach the app, and the traffic passes through Cloudflare or Pinggy. Pinggy links have your computer's public IP address in their name.

## What leaves your machine

The skill sends these to DeploySafe (api.deploysafe.io), and nothing else:

- The URL being scanned
- An anonymous install ID, a random value made on the first scan
- The name of the AI tool that ran the scan, for example `claude-code`
- Your DeploySafe login, once you connect an account
- For an app on your computer, the ID of its last DeploySafe scan, so the new one can say what was fixed

If the scan finds a leaked key, DeploySafe masks it before sending the result back, so the full key is never in the results.

What it runs on your computer: one readable script, `scripts/deploysafe.mjs`, with Node.js. For apps on localhost, that script also starts `cloudflared` if you have it, or `ssh` to Pinggy. It installs nothing.

Your code, files and conversations are never sent, and the skill has no tracking of its own. DeploySafe then visits the URL to scan it.

The install ID, login and scan tokens are kept in `~/.deploysafe` in your home folder, never in your project, so they can't end up in git. A rebuilt cloud environment such as Codespaces can lose them. Connect again, or save the login as the `DEPLOYSAFE_LOGIN` environment variable.

## Help

- Questions and bugs: [open an issue](https://github.com/deploysafe-io/deploysafe-skill/issues)
- Security reports: support@deploysafe.io
- [Privacy policy](https://deploysafe.io/privacy) and [terms](https://deploysafe.io/terms)

Only scan apps you own or have permission to test.

## Installing by hand

Copy `skills/deploysafe-security-check` into your tool's skills folder. For Claude Code that's `~/.claude/skills/deploysafe-security-check`.

## Development

```
node --test tests/*.test.mjs
```

The tests run against a local fake of the DeploySafe API and never call the real one.

## License

[MIT](LICENSE)
