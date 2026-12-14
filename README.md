# Lachie James

I do research at [CyberFreedom](https://cyberfreedom.org), which is a private, not-for-profit members’ association. I do my commercial work through LJMe.sh.

I build with AI agents and coding tools every day, mainly Grok Bot, Hermes Agent, OpenClaw, Claude Code, Codex/ChatGPT, and OpenCode.

## switchboard

I built [switchboard](https://github.com/LachieFREEDOM/switchboard), an MIT-licensed job router for AI agents. It queues tasks, routes them to a subscription CLI such as Codex, Claude Code, or OpenCode, and tries the next backend if the first fails or runs out of capacity. Agents can submit a task and come back later for a checked result.

## The rest of the stack

Switchboard is one of the small open tools I run my own Grok Bot agent fleet on (author-reported; the fleet itself is private and not in these repos). All are MIT-licensed, plain Python and need no AI to run:

- [contracts](https://github.com/LachieFREEDOM/contracts): three checkable rules for an agent fleet. A job isn't done without a status line, a fixed bug that comes back reopens its lesson, and every promise has an owner and a due time.
- [pulse](https://github.com/LachieFREEDOM/pulse): a heartbeat for scheduled work. It flags jobs and promises that have no successful receipt in their window.
- [capacity-governor](https://github.com/LachieFREEDOM/capacity-governor): paces background jobs against a weekly usage quota so a subscription is used up evenly instead of burning out early or expiring unused.
- [sprint](https://github.com/LachieFREEDOM/sprint): say "sprint 2h" and walk away; a zero-AI planner spends the AI capacity that expires first on verified, reversible work, with hard limits in code, and hands you one briefing.
- [skills](https://github.com/LachieFREEDOM/skills): four agent skills in plain Markdown (life-commands, client-session, bot-design-v2 and crosscheck), from saved-means-proved task capture to independent fact-checking.
- Freeway, inside switchboard: sends safe, public-text jobs to free models first, with automatic fallback to a paid subscription. Private work never takes the free lane.

## Open-source contributions

- **CodexBar.** I [tested the merged fix for Venice web usage](https://github.com/steipete/CodexBar/pull/4019#issuecomment-5846271606) with both fresh and expired sessions. I also [reported the original sign-in regression](https://github.com/steipete/CodexBar/issues/3940) after Venice switched to Clerk.
- **OpenClaw.** I [supplied a timed trace](https://github.com/openclaw/openclaw/issues/158070#issuecomment-5853144410) for a queued-agent failure that was [fixed in #177296](https://github.com/openclaw/openclaw/pull/177296). I also reported [Claude CLI models showing as unavailable after a gateway restart](https://github.com/openclaw/openclaw/issues/158922) and [valid npm plugin installs being flagged as invalid](https://github.com/openclaw/openclaw/issues/175429).
- **Hindsight.** I reported [citations pointing to missing memory records](https://github.com/hindsightai/hindsight/issues/5166), [a partial refresh that silently kept stale text](https://github.com/hindsightai/hindsight/issues/4829), and [automatic memory retention stopping after OpenClaw reloaded its plugin registry](https://github.com/hindsightai/hindsight/issues/4828).
- **BTCPay Server and Greenlight.** I reported the same Breez Lightning plugin failure to [BTCPay Server Plugins](https://github.com/Kukks/BTCPayServerPlugins/issues/64) and [Greenlight](https://github.com/Blockstream/greenlight/issues/513).

@LachieFREEDOM · [CyberFreedom.org](https://cyberfreedom.org) · [LJMe.sh](https://ljme.sh)
