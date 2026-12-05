# Sai-Cogs Agent Guidance

These instructions apply to the entire repository. Treat the current source and
metadata as authoritative; cog availability and behavior may change as the
repository is reorganized.

## 1. Project overview

Sai-Cogs is a collection of independently installable Python cogs for
[Red-DiscordBot](https://red-discordbot.readthedocs.io/). Cogs use Red's command,
configuration, and bank APIs alongside Discord's asynchronous bot and UI
interfaces. A bot owner installs and loads only the cogs their server needs
through Red's Downloader.

The active cogs currently provide a simulated credit-based market, interactive
duels, credit-based casino games, and configurable keyword replies. They do not
currently integrate directly with third-party HTTP APIs.

## 2. Repository structure

| Path | Responsibility |
| --- | --- |
| `markettrade/` | Simulated stock/crypto trading, Red-credit transactions, configurable assets and events, price history and graphs. `markettrade.py` contains the cog, while `profiles.py` and `events.py` hold market logic. |
| `quickduel/` | Interactive player-versus-player mini-game rounds, duel settings, and persistent member statistics. |
| `saicasino/` | Blackjack, coinflip, and lotto games using Red bank credits and temporary Discord UI views. |
| `saireply/` | Guild-configured keyword replies limited to selected text channels. |
| `README.md` | Repository installation overview and active cog list. |
| `LICENSE` | Repository license. |
| `.gitignore` | Python bytecode and local development-file exclusions. |

Each active cog has an `info.json` metadata file and an `__init__.py` entry point
for Red's Downloader. MarketTrade also has a cog-specific README. There is no
repository-level dependency manifest, test directory, or configured test
runner at present.

### Runtime and dependencies

- Every active cog's `info.json` declares Red-DiscordBot 3.5.0 as its minimum
  bot version.
- MarketTrade alone declares Python 3.8.0 as its minimum and `matplotlib` as a
  Downloader-installed requirement.
- The other cogs do not declare a minimum Python version or additional
  dependencies. Do not infer a repository-wide Python floor from MarketTrade's
  metadata; use the interpreter supported by the installed Red version unless
  metadata is deliberately updated.

### Current persistence and command surface

- **MarketTrade:** Red `Config` stores guild market settings, assets, price and
  event history, and member holdings, cost basis, auto-orders, and usage data.
  `[p]market` (alias `[p]mt`) exposes trading, portfolio, graphs, and related
  commands. Administrative configuration and market-management commands use
  guild-management checks.
- **QuickDuel:** Red `Config` stores guild settings and member duel statistics.
  `[p]duel` provides challenges, stats, leaderboard, and cancellation;
  `[p]quickduelset` is restricted to guild administrators or members with
  `manage_guild`.
- **SaiCasino:** Blackjack, coinflip, and lotto debit and credit the Red bank.
  Game state lives in active game views rather than cog `Config`. The commands
  are server-only.
- **SaiReply:** Red `Config` stores keyword/reply mappings per guild and
  channel. `[p]saireply` and its aliases manage channels and triggers; these
  commands are restricted to guild administrators or members with
  `manage_guild`.

Consult the cog's source and `info.json` before relying on this summary.

## 3. Development standards

- Follow established Red-DiscordBot and discord.py conventions in the target
  cog.
- Keep each cog self-contained; share code only when doing so creates a clear,
  stable boundary without coupling otherwise independent cogs.
- Use `async`/`await` for Discord, Red Config, and bank operations. Do not block
  the event loop with synchronous network or long-running work.
- Add type hints where they improve clarity and maintainability, especially
  for shared helpers and nontrivial data structures.
- Validate input at command boundaries and handle expected failures explicitly.
- Favor small, focused changes. Avoid unnecessary dependencies, speculative
  abstractions, and unrelated changes to other cogs.
- Preserve existing command behavior, stored settings, and user data unless
  the task explicitly calls for a behavior change or migration.

## 4. RedBot integration

- Define commands with `redbot.core.commands` and implement cogs using Red's
  supported cog setup/loading pattern.
- Use `redbot.core.Config` for persistent cog settings and user or guild data.
  Choose global, guild, member, or user scope deliberately; use stable unique
  identifiers and register defaults before accessing values.
- Include valid Downloader `info.json` metadata, including accurate
  requirements, minimum versions, and end-user data statements. Keep metadata
  and the cog's `__init__.py` entry point consistent with the implemented
  package.
- Make setup safe and predictable. Start long-lived work only once, and stop
  or cancel owned work during unload. Do not leave active views, tasks, or
  listeners attached after the cog is removed.
- Use `redbot.core.bank` for Red-credit operations; validate balances and
  transaction inputs and account for failure paths rather than changing
  balances through direct storage access.
- Avoid depending on private Red internals. Verify compatibility against the
  minimum version declared by the cog.

## 5. Configuration

- Expose settings through Discord commands when practical, with clear help and
  confirmation for consequential changes.
- Keep configuration isolated per guild when behavior is server-specific.
  Explain intentionally shared member or global settings.
- Validate values before persisting them, including numeric ranges, identifiers,
  and cross-field constraints. Provide actionable feedback for invalid input.
- Apply the narrowest appropriate permission checks: public member commands
  should remain usable by members, while server configuration and moderation
  actions should be restricted to owners, administrators, or the required
  Discord permissions.
- Never hardcode guild IDs, channel IDs, role IDs, or credentials. Let server
  administrators configure server-specific values.
- Preserve existing configuration keys and defaults when possible. If a
  schema change is necessary, provide a safe migration and avoid silently
  resetting user data.

## 6. External APIs and scheduled tasks

- There are no direct external HTTP API integrations in the current active
  cogs. MarketTrade generates its simulated market locally. If an integration
  is added, use a non-blocking HTTP client, explicit timeouts, bounded retries,
  and appropriate rate-limit handling.
- Treat remote data as untrusted: validate response status, shape, types, and
  required fields. Report unavailable or malformed responses clearly without
  inventing successful results.
- Keep credentials out of source, logs, command output, and public messages.
  Store secrets using appropriate Red-supported secure configuration facilities
  and limit their exposure.
- Prevent duplicate loops, tasks, and notifications. Track background tasks
  created by a cog, make scheduled actions safe to repeat where feasible, and
  cancel or await owned tasks during unload.
- Wait for Red to be ready before scheduled work needs guild or bot state.
  Handle Discord/API exceptions per operation so one guild or notification
  failure does not silently terminate unrelated work.
- Keep CPU-heavy or blocking work off the event loop, and avoid unnecessary
  per-member or per-guild polling.

## 7. Testing and quality assurance

- The repository currently has no automated test suite or test-runner
  configuration. Do not imply that tests exist or have passed unless they were
  added and actually run.
- Add focused tests for meaningful business logic and edge cases when changing
  behavior. Mock network calls and other external services rather than making
  live requests.
- Where relevant, verify Config persistence and migrations, permission
  boundaries, Red bank transactions, and task/view cleanup on timeout or cog
  unload.
- Run the smallest relevant checks available in the environment. Report
  commands executed and distinguish successful checks from checks that could
  not be run.

## 8. Documentation

- Keep the root README's cog list and installation instructions aligned with
  the packages currently present.
- Document each cog's installation, configuration, commands, permissions,
  dependencies, and persistent data behavior in its README or metadata/help
  text as appropriate.
- Keep documentation synchronized with implemented functionality; do not
  describe planned, removed, or unverified features as available.
- Use `[p]` as the configurable Red command prefix in examples.

## 9. AI agent workflow

- Read this `AGENTS.md` before making development changes.
- Inspect the relevant source, metadata, and current repository state before
  proposing or making architectural changes.
- Preserve existing functionality and user configuration unless explicitly
  instructed otherwise.
- Limit changes to the requested scope; do not modify unrelated cogs.
- Do not restore removed cogs unless explicitly requested.
- Explain significant changes and actual validation results concisely. Never
  claim a check or test passed unless it was executed successfully.
- Update this file when repository structure, architecture, or development
  conventions change.
