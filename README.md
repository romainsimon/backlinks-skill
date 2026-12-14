<a href="https://backlinks-list.com"><img src="assets/banner.png" width="1280" alt="Backlinks skill: your agent finds the sites, writes the listings and checks the links. You press submit. Works with Claude Code, Codex, Cursor, Gemini CLI, Copilot, Windsurf, Muse, OpenClaw and Hermes Agent." /></a>

# Backlinks skill for Claude Code, Codex and Cursor

**A free agent skill that gets your website its first backlinks.** It reads your project, proposes sites that fit, writes each listing, keeps a tracker in your repository, and goes back to check that the links are live and dofollow.

You press submit. The agent never creates an account, pays, or posts for you.

```bash
npx skills add romainsimon/backlinks-skill
```

Then ask your agent, from your project folder:

```text
Get my site its first backlinks. Write the listings from my README. I submit them myself.
```

[Other ways to install](#install) · [What it does](#what-it-does) · [Daily round](#let-it-run-every-day) · [The full list](#the-full-list) · [Connect](#connect-your-member-account) · [MCP](#or-plug-the-list-in-with-mcp) · [FAQ](#faq)

## What it does

| Step | What your agent does | What you do |
| --- | --- | --- |
| 1. Profile | Reads your README and landing page, and writes your name, audience, price and texts in four lengths | Correct it once |
| 2. Choice | Proposes up to ten sites that fit, with the reason for each. Free and easy ones first | Cross out the ones you dislike |
| 3. Listings | Opens each submission page, reads what it asks for today, and writes the answers in different words each time | Sign in, paste, submit |
| 4. Checks | Opens your listings and reads the `rel` attribute of each link: dofollow, nofollow, or gone | Read three lines |

Everything stays in two Markdown files of your project: `backlinks/profile.md` and `backlinks/tracker.md`. The next session starts where this one stopped.

## A real tracker

We used it for [Melies](https://melies.co), the AI filmmaking app we run. Failures included:

<img src="assets/tracker.png" width="1200" alt="Backlinks tracker of melies.co with the Domain Rating, status, link type and listing of seven sites: five live, one unchecked, one lost" />

`live` means the agent opened the page and saw the link. When a page blocks it, it writes `unchecked` and asks you to look.

## Install

**Any agent** that reads skills (Claude Code, Codex, Cursor, Gemini CLI, Copilot, Windsurf and others):

```bash
npx skills add romainsimon/backlinks-skill
```

**Claude Code plugin:**

```text
/plugin marketplace add romainsimon/backlinks-skill
/plugin install backlinks@backlinks-list
```

**Assistants without a project folder** (ChatGPT, Muse, OpenClaw, Hermes Agent): paste this.

```text
Read https://backlinks-list.com/skill.md and set it up.
Get my site its first backlinks. Write the listings from my website. I submit them myself.
```

**By hand:** copy `skills/backlinks` into `.claude/skills/` for Claude Code, or `.agents/skills/` for Codex and most others.

## Things to ask

- "Where should I submit my site?"
- "Write the Product Hunt listing from my README."
- "Which of my backlinks are live, and which are dofollow?"
- "Where are we with the backlinks?"
- "Do the daily round every morning at 9."

## Let it run every day

On agents with a schedule, the skill does a short daily round: up to three new sites that fit, one listing ready to paste, your links checked, one short message. It never submits anything alone, and it stops preparing when three listings wait for you.

## The full list

The skill is free and works on its own, with free sample sites and what it finds on the web.

[Backlinks List](https://backlinks-list.com) is the private list behind it: more than 200 sites picked by hand, with their Domain Rating, a note on how to get the link and, when we know them, the price, the effort and the link type. One payment of $99. Members press "Connect my agent" on their account page and the skill loads the list by itself.

## Connect your member account

The skill is a text file that your agent reads. There is no program to install: the agent loads the list with one HTTP request.

1. Sign in at [backlinks-list.com/user](https://backlinks-list.com/user) and press "Connect my agent".
2. Paste the copied message in your agent. It contains your personal key, which starts with `bl_`.
3. The agent saves the key in `~/.backlinks-list/key` and the list in `~/.backlinks-list/list.json`. The next sessions find them there.

You can also set the key yourself in `BACKLINKS_LIST_KEY`, or call the API from your own script:

```bash
curl -fsS https://backlinks-list.com/api/member/list \
  -H "Authorization: Bearer $BACKLINKS_LIST_KEY" -o list.json
```

It returns the whole list as JSON. `401` means the key is wrong, `403` means the account is not a member. If your agent cannot make requests, download the file on the same page and attach it.

The key opens the list and nothing else. Keep the key and the list out of your repository: the list is paid content.

## Or plug the list in with MCP

For Claude, ChatGPT, Cursor and any chat that takes a remote MCP server. One address, read only:

```text
https://backlinks-list.com/mcp
```

```bash
claude mcp add --transport http backlinks-list https://backlinks-list.com/mcp
codex mcp add backlinks-list --url https://backlinks-list.com/mcp
```

Your agent opens a sign in page. A free account reads the samples, a member reads the whole list. Three tools: `search_sites`, `get_site` and `my_access`. It cannot pay, submit or change anything, and you can disconnect it on your account page. Steps for each agent: [backlinks-list.com/connect](https://backlinks-list.com/connect).

## What it will not do

Links are one signal among many. Nobody can promise a position in Google, a Domain Rating or a mention by ChatGPT. The skill refuses link farms, paid link networks and mass submission, because Google's [spam policies](https://developers.google.com/search/docs/essentials/spam-policies#link-spam) name them.

## FAQ

**Does it submit my site for me?**
No. It prepares the text and opens the right page. You sign in, solve the captcha and press the button. That keeps your accounts safe and your listings accepted.

**Do I need the paid list?**
No. Without it, your agent starts with the free samples and searches the web for more. With it, it picks from our private list and starts from our notes.

**What is a dofollow link?**
A link without `nofollow`, `ugc` or `sponsored` in its `rel` attribute. It can pass ranking credit. Nofollow links still bring visitors and mentions.

**Do backlinks help with ChatGPT and AI search?**
AI assistants learn about products from other sites, so being listed and described in more places helps them know you exist. It is not a guarantee.

**Where does my data go?**
It stays in your repository. The skill reads public pages, and backlinks-list.com to get the list and its counts. If you are a member, your key is sent to backlinks-list.com and nowhere else.

## License

MIT, for the skill. The member list is private and is not part of this repository.
