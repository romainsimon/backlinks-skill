# Backlinks skill

An agent skill that gets a website its first backlinks. It reads your project, writes the listings, keeps a tracker in your repository and goes back to check that the links are there.

You press submit. The agent never creates an account, pays, or posts for you.

## Use it

Paste this in your agent, from your project folder:

```
Read https://backlinks-list.com/skill.md and set it up in this project.

Propose the sites that fit it. Write the listings from my README. I submit them myself. Keep backlinks/tracker.md up to date.

If you can run on a schedule, do the daily round of the skill: find new sites that fit, prepare the next listing, check my links, and tell me what is ready.
```

Or copy the folder yourself:

```
git clone https://github.com/romainsimon/backlinks-skill
mkdir -p .claude/skills
cp -r backlinks-skill/skills/backlinks .claude/skills/
```

For Codex and most other agents, use `.agents/skills/` instead of `.claude/skills/`.

## What it does

- **Profile.** Fills `backlinks/profile.md` from your README and landing page: name, audience, price, and texts in four lengths. You correct it once.
- **Choice.** Proposes up to ten sites that fit, with the reason for each. Free and easy ones first.
- **Listings.** Opens the submission page, reads what it asks for today, and writes the answers. The wording changes from site to site.
- **Checks.** Opens your listings and reads the `rel` attribute of the link. `live` means it saw the link, with the date.
- **Daily round.** On agents that run on a schedule: up to three new sites, one listing ready, links checked, one short message. It stops preparing when three listings wait for you.

## The list

The skill works on its own with a few sample sites and what it finds on the web.

[backlinks-list.com](https://backlinks-list.com) sells the full list, with where to submit, the steps and the catch for each site. One payment of $49. Save the member file as `~/.backlinks-list/list.json` and the skill finds it in all your projects.

## What it will not do

Links are one signal among many. Nobody can promise a position in Google, a Domain Rating or a mention by ChatGPT. The skill refuses link farms, paid link networks and mass submission, because Google's rules name them.

## License

MIT, for the skill. The member list is not part of this repository.
