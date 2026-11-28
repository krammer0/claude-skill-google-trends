# Google Trends Claude skill

A [Claude Code](https://docs.claude.com/en/docs/claude-code) skill that gets Google Trends data (interest over time, interest by region, related queries, trending searches) as JSON, with the [Google Trends Scraper](https://apify.com/krammer/google-trends-scraper?utm_source=github&utm_medium=claude-skill) Actor on Apify.

## Install

```bash
npx skills add krammer0/claude-skill-google-trends
```

Or copy the skill folder by hand:

```bash
git clone https://github.com/krammer0/claude-skill-google-trends.git
cp -r claude-skill-google-trends/skills/google-trends ~/.claude/skills/google-trends
```

Then set the token where Claude Code runs: `export APIFY_TOKEN=<token from Apify Console > Settings > API & Integrations>`.

## Install as a Claude Code plugin

```text
/plugin marketplace add krammer0/claude-skill-google-trends
/plugin install google-trends@claude-skill-google-trends
```

## Try it

```text
Compare the search interest in Python, Java and Rust in the US over the past 90 days.
Is interest in "standing desk" seasonal in the US?
What is trending on Google in the US right now?
```

## MCP alternative

Instead of this skill you can give Claude the Actor as a tool over MCP:

```bash
claude mcp add --transport http google-trends "https://mcp.apify.com/?tools=krammer/google-trends-scraper"
```

## Cost

Each skill call uses your Apify quota. See the Actor page for pricing.

## License

MIT
