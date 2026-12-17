# DeploySafe skill

A skill for AI coding tools that checks your web app for security holes before real people use it, then has your AI fix them.

[DeploySafe](https://deploysafe.io) scans the running app from the outside, the way an attacker would: exposed keys and `.env` files, database tables anyone can read, pages and APIs with no login check, users who can see each other's data, payments that can be faked, missing security headers and more. Your AI reads the results, finds each problem in your code and fixes what you approve. Then it scans again to confirm.

It works in Claude Code, Cursor, Codex and other tools that support [Agent Skills](https://agentskills.io).

## Install

```
npx skills add habeebsl/deploysafe-skill
```

Or copy `skills/deploysafe` into your tool's skills folder (for Claude Code: `~/.claude/skills/deploysafe`).

Needs Node.js 18 or newer.

## Using it

Ask "is my app safe to launch?", or just keep building: the AI offers a scan when it matters, such as before you deploy or after you add sign-in or payments. It always asks before scanning.

- **Scan 1** needs no account.
- **Scan 2** needs a free DeploySafe account, no card. The AI shows a short code; you enter it at deploysafe.io/connect.
- After that, scans come from your DeploySafe plan.

If the app only runs on your computer, the skill opens a temporary public link to it for the scan (a Cloudflare quick tunnel, or Pinggy if that fails) and closes it afterwards.

## What leaves your machine

Sent to DeploySafe (api.deploysafe.io):

- The URL being scanned
- An anonymous install ID, a random value made on the first scan
- Once you connect an account, your DeploySafe login for that account
- The name of the AI tool that ran the scan (for example `claude-code`)

Nothing else. Your code, files and conversations are never sent, and the skill has no tracking of its own. DeploySafe then visits the URL to scan it.

When a temporary link is used, Cloudflare or Pinggy carries the traffic to your app while the link is open, and anyone with the link can reach the app during that time. Pinggy links include your computer's public IP address in their name.

The install ID, login and scan tokens are kept in `~/.deploysafe` in your home folder, never in your project, so they can't end up in git. In a cloud environment such as Codespaces they can be lost when it is rebuilt; connect again, or save the login as the `DEPLOYSAFE_LOGIN` environment variable.

## Privacy and support

- Privacy policy: https://deploysafe.io/privacy
- Terms: https://deploysafe.io/terms
- Questions and bugs: [open an issue](https://github.com/habeebsl/deploysafe-skill/issues)
- Security issues: security@deploysafe.io

Only scan apps you own or have permission to test.

## Development

```
node --test tests/
```

The tests run the script against a local fake of the DeploySafe API; they never call the real one.

## License

MIT
