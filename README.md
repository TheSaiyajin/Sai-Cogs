# Sai-Cogs

A collection of cogs for [Red-DiscordBot](https://red-discordbot.readthedocs.io/).
Each cog can be installed and loaded independently.

## Available cogs

| Cog | Description |
| --- | --- |
| `markettrade` | A simulated stock and crypto market using Red credits. See the [MarketTrade guide](markettrade/README.md). |
| `quickduel` | Quick player-versus-player duels, statistics, and leaderboards. |
| `saicasino` | Blackjack played with Red credits. |
| `saireply` | Configurable keyword-triggered replies in selected channels. |

## Installation

Replace `[p]` with your bot's command prefix:

```text
[p]repo add sai-cogs https://github.com/TheSaiyajin/Sai-Cogs
[p]cog install sai-cogs <cog>
[p]load <cog>
```

For example, to install MarketTrade:

```text
[p]cog install sai-cogs markettrade
[p]load markettrade
```

Use `[p]help <cog>` in Discord to view a cog's commands. MarketTrade's
configuration and command reference are in its [guide](markettrade/README.md).

## Requirements

- Red-DiscordBot 3.5.0 or later
- Python version supported by your Red-DiscordBot installation
- MarketTrade requires `matplotlib`; Red installs this dependency with the cog

## Development

Cog source and metadata are kept in folders named after each cog. To contribute,
make changes in the relevant cog folder and verify that the cog loads in a
compatible Red-DiscordBot installation before submitting them.

## License

See [LICENSE](LICENSE).
