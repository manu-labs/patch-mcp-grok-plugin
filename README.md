# Patch MCP plugin for Grok Bot

Give Grok a phone line. This plugin connects Grok Bot and Grok Build to [Patch MCP](https://www.patchmcp.com), a hosted MCP server that makes authorized phone calls from **your own verified phone number**. Give the voice agent a task and acceptable fallbacks, then review the actual outcome, transcript and recording when available. You can listen live and stop the call.

Grok can also look up past calls, meetings and contacts in your Patch workspace, and read iMessage threads you have shared with Patch. Patch does not send texts.

The package contains one remote HTTP MCP connection and one skill. Nothing runs locally. [Manu Labs, LLC](https://www.patchmcp.com/terms) operates the hosted service; its source is separate from this repository.

## Installation

The official marketplace submission is [PR #778](https://github.com/xai-org/plugin-marketplace/pull/778). Until it is approved and merged, add this repository through Grok's GitHub plugin installation flow:

```text
https://github.com/manu-labs/patch-mcp-grok-plugin
```

Other compatible MCP clients can connect directly to `https://www.patchmcp.com/mcp`. Public discovery exposes tool definitions; account tools require OAuth.

### First connection

1. Sign in to Patch with an email link or Google, accept the Terms and Privacy Policy, and approve the permissions you want Grok to have.
2. Add a phone line in your workspace and verify it with an SMS code or an automated call. Landlines can use the call. Caller IDs support US/Canada (+1), UK (+44), Brazil (+55) and Norway (+47), including countries and territories sharing those calling codes.

No password or API key is needed. Enter verification codes only on Patch, never in chat.

## Usage

```text
Call the restaurant at [phone number] and ask whether it has a table for two on October 15 at 7:30 p.m. local time. Any time between 7 and 8:30 works. Ask about availability only; don't make a reservation yet.
```

```text
Call Acme Brick at [phone number] about order 48213 and ask for the delivery status and next step. Don't authorize any extra charges.
```

Supply the destination, task, dates, local times, names, authority to make commitments and acceptable fallbacks. Grok asks for missing details, places the call, offers the returned `listen_url` and follows it with `get_activity` until the call ends. It reports actual outcomes, including partial results and failed attempts.

### Current tools

| Tool | What it does |
| --- | --- |
| `place_call` | Start an authorized call with an objective, optional context, callee name, timezone, locale and line. Returns a call ID, a listen link and an estimated one-minute cost. |
| `end_call` | Stop an active call. Do not retry a call the user stopped. |
| `list_activity` | List calls, meetings and text threads, newest first. Filter by `type`, `query`, `contact` and `since`; pass `next_cursor` as `cursor` for older entries. |
| `get_activity` | Read one call, meeting or text thread by ID. For a call: status, resolution, transcript and recording when available, with `wait_seconds` up to 50. |
| `list_contacts` | Find people and numbers in your workspace's contacts. When a search finds one person, it includes what Patch remembers about them. |
| `get_account` | List your workspaces, each with its caller ID, verification status and the lines you can call from. |

Numbers, agent settings, voices, connected tools, call visibility and billing are set up in the [Patch app](https://www.patchmcp.com/account). Earlier versions of this plugin used more tools; calling one that has moved returns an error rather than a result.

Calls support English, Spanish, Portuguese, French, Italian, Russian, Polish, Romanian, Dutch and German. Pass a supported locale such as `en-US`, `es-MX`, `pt-BR`, `fr` or `de`; the live tool schema lists every supported locale. Without one, Patch uses the line's language, then the account locale, then US English. The call opens in that language and switches if the person asks for another.

Custom introductions, conversation style and voices are set in the Patch app. There is no per-call instructions argument or private channel for adding instructions after dialing. `max_duration_minutes` is a result field, not a supported `place_call` argument.

## Calling limits and privacy

- Destinations cover Central America, Europe, North America and South America, subject to route availability. `place_call` checks the route and places no call when it is unavailable. Caribbean destinations are excluded.
- Free calls require both your caller ID and the destination to be US/Canadian, and count only when someone picks up and speaks. Calls involving any other supported number require a paid plan from the first call. See [current pricing](https://www.patchmcp.com/pricing) for the free trial and plans.
- Paid calls consume a monthly allowance based on provider costs, including unsuccessful attempts. Usage can update after the call. Calls end when estimated live usage exhausts the allowance. Billing is in USD.
- One call runs per account at a time. Calls can be placed at any time; you are responsible for fair use. Emergency, premium-rate, blocked and opted-out numbers are refused. Objective screening rejects prohibited uses, including harassment, impersonation and bulk telemarketing.
- The default opening names the user and task, with the recording disclosure in the first turn that gets to the point of the call. The voice agent is instructed to confirm it is AI when asked and end the call if the recipient declines. Do not request hidden AI identity or bypass screening.
- Calls are private by default. Publishing exposes the objective, phone numbers, transcript, result and audio to anyone with the permanent, token-free link, including live audio. You change this on the call's page in Patch; Grok cannot. Making a call private stops public access; existing signed links remain valid until they expire.

Grok relays call policy and entitlement errors without repeated retries.

## Security and data flows

- **Network:** the plugin connects to `https://www.patchmcp.com/mcp`. OAuth discovery, registration, authorization and token exchange use the same host. The package declares no telemetry endpoint.
- **Authentication:** OAuth 2.1 with PKCE and dynamic client registration. The client stores a bearer token limited to the permissions you approve and sends it to Patch. No API key, environment variables or local files need to be supplied. Public discovery does not grant calling access.
- **Local execution:** none. No commands, agents, hooks, scripts, binaries or stdio servers.
- **Data sent:** destinations, objectives, context, names, locales, timezones, activity IDs, and search words and filters. **Data returned to Grok:** the calls, meetings, contacts, remembered facts and text threads it reads, within the permissions you approved. Patch stores account and call records, transcripts, results and recordings as described in its Privacy Policy. Do not include passwords, one-time codes, payment-card details, government identifiers or protected health information in call instructions.
- **Providers:** Telnyx carries calls and verification. LiveKit Cloud and its inference providers run the call session, speech recognition and language models, with voices from providers such as Cartesia and xAI. TypeSafe AI screens objectives. See [Who we share it with](https://www.patchmcp.com/privacy#share) for the current list. The plugin's single host does not mean the service has no subprocessors.
- **Policies:** [Terms](https://www.patchmcp.com/terms) · [Privacy Policy](https://www.patchmcp.com/privacy) · [Support](mailto:leko@patchmcp.com).

## Removal

Remove `patch-mcp` from your Grok plugins. To revoke server access, disconnect Grok from [your Patch account](https://www.patchmcp.com/account). History remains subject to the Privacy Policy. Recipients can use the public [do-not-call page](https://www.patchmcp.com/opt-out).

## Repository layout

```text
.grok-plugin/plugin.json   plugin manifest
.mcp.json                  hosted HTTP MCP connection
skills/patch-mcp/SKILL.md  calling workflow
LICENSE                   MIT
```

## License and support

This plugin's manifest, skill and documentation use the [MIT License](LICENSE). The service has its own Terms of Use. Report plugin issues on [GitHub](https://github.com/manu-labs/patch-mcp-grok-plugin/issues) or email [leko@patchmcp.com](mailto:leko@patchmcp.com).
