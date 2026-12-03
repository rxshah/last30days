# Last 30 days

<img src="assets/icon.png" width="128">

Last 30 days is the skill a Grok Bot loads when it needs to know what people are saying about a topic, person, company, or product in the last 30 days, or a shorter window, before it writes a news post, reply, or summary. It researches with the X connector and web search, ranks by real engagement, and returns a short cited brief.

The method is adapted from [mvanhorn/last30days-skill](https://github.com/mvanhorn/last30days-skill) (MIT). This repo keeps the research method only. It does not ship that project's Python engine, setup wizard, MCP bundle, or key-storage flow.

## Install

### As a plugin

1. Install this plugin from the repo's marketplace listing. The add link goes here once Cursor lists it.

### By hand

1. Copy `skills/last30days` into the agent's skills folder.

## What it does

The skill parses the topic and window, resolves official X handles, runs one bounded X pass and a short web pass, then writes a brief with inline links. It never posts, and it never reads browser cookies or API keys.


## Contributing

Changes go through pull requests and are reviewed automatically before merge.
## License

MIT. See LICENSE. Method credit: mvanhorn/last30days-skill, also MIT.
