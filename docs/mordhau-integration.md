# Mordhau Community Matchmaking Integration

## Goal and boundary

Build a separate matchmaking service for PC players joining community servers that the project operates or has permission to use. The first pilot should reuse ArenaCore's existing 1v1 queue if it fits the chosen Mordhau mode. This project will not replace Mordhau's official Quick Play or ranked queues unless Triternion provides an approved integration path.

## Feasibility findings

Official Mordhau release notes document modded servers in the server browser and an official editor for custom maps and game modes. Another official update describes JSON RCON broadcasts for match state, killfeed, scorefeed, and custom events, plus modding hooks for two-way communication. That update calls JSON RCON an early implementation, so availability and behavior must be checked against the current PC server build before relying on it.

- [Mordhau Patch #20 notes](https://store.steampowered.com/news/posts/?appids=629760&enddate=1608659897&feed=steam_community_announcements) describe the early JSON RCON and broadcast hooks.
- [Mordhau Editor announcement](https://store.steampowered.com/news/posts/?appids=629760&enddate=1640195442&feed=steam_community_announcements) describes the official mod editor for maps, game modes, and gameplay customization.
- [Mordhau Patch #29 notes](https://store.steampowered.com/oldnews/?appgroupname=MORDHAU&appids=629760&feed=steam_community_announcements&headlines=0) mention community-hosted Horde maps and an official-only server-list filter.

These announcements establish possible extension points, but not a current external matchmaking API or a supported direct-connect link. Both details remain discovery items.

## Current ArenaCore fit

ArenaCore already provides queues, rating-based team assignment, match lifecycle, result persistence, and signed match commands. Relevant current limits:

- Match modes are fixed to `1v1` and `2v2` in the domain and queue selection.
- Player identity is an ArenaCore UUID; development sessions are process-local. There is no Steam or Mordhau account linking yet.
- Matchmaking assigns teams but does not reserve or launch a Mordhau server, expose join details, or track server health and occupancy.
- Match authority can validate scoped Ed25519 commands from a configured game-server key, but it does not issue credentials or independently verify a Mordhau result.

## Existing API contract and gaps

The current API gives an adapter these ArenaCore operations:

| Operation | Current endpoint | What it provides |
| --- | --- | --- |
| Enqueue | `POST /api/v1/matchmaking/enqueue` | Accepts a player UUID and `1v1` or `2v2`; returns queued or matched status |
| Queue status | `GET /api/v1/matchmaking/status/{player_id}` | Returns idle, queued, or matched status and match UUID |
| Match details | `GET /api/v1/matches/{match_id}` | Returns team membership, player UUIDs, ratings, lifecycle status, and any result |
| Start match | `POST /api/v1/matches/{match_id}/start` | Requires a short-lived signed game-server or administrator credential |
| Complete match | `POST /api/v1/matches/{match_id}/complete` | Requires a short-lived signed credential and winning team `a` or `b` |

Those endpoints do not create a production player identity, connect a Steam identity to an ArenaCore UUID, authorize queue/status/match reads to the player who owns that UUID, or return a Mordhau server address. The queue, status, and match lookup endpoints currently have no player authentication. Keep them on a trusted development network for an initial adapter experiment; add identity and ownership checks before exposing a public player queue.

A first bridge can use the existing signed lifecycle commands after it has a trusted way to map a Mordhau player to the ArenaCore participant and determine the winning team. The bridge must not infer that a result is valid just because ArenaCore accepts its signature: the signature authenticates the bridge, while the bridge is responsible for validating the game-server event. Same-result completion retries are idempotent, but the current API has no event ID or server reservation ID for correlating and auditing source events.
## Proposed first architecture

```text
Player queue client
        |
        v
ArenaCore queue and team assignment
        |
        v
Server reservation and join details
        |
        v
Mordhau community server -- RCON/mod hook --> trusted bridge
        |                                      |
        +------------- match result <-----------+
                               |
                               v
                     ArenaCore result and rating
```

The trusted bridge would run beside the Mordhau server or in a private control service. It would translate verified server events into ArenaCore's scoped match commands. It must keep its signing key private and keep RCON off the public internet. If server events cannot reliably identify players and the winner, the first pilot should use an administrator-confirmed result instead of pretending the result is authoritative.

## M9 feasibility spike

Before expanding matchmaking code, validate one server under our control:

1. Start a current PC community server and confirm two test clients can join it using the connection method available to ordinary players.
2. Inspect the current RCON/mod-hook behavior and capture the events available at player join, match start, score change, match end, disconnect, and map change.
3. Check which player identifier those events expose and whether ArenaCore can link it safely to the player's account.
4. Determine how the server assigns teams and signals the winning team for the selected mode.
5. Test restart, disconnect, duplicate event, and stale-event behavior; ensure they cannot produce a second rating update.
6. Record whether a small bridge can receive server events and send scoped requests to ArenaCore without exposing RCON or private signing keys.

M9 is complete when a short integration report shows a real join path, a reliable match-result event path, and the player identifier mapping—or documents a concrete fallback. If automatic result reporting is not available, use an administrator-confirmed 1v1 pilot. If players cannot be directed to the server from the queue client, provide the server's searchable name and instructions while investigating a supported handoff.

## Implementation stages after M9

| Stage | Deliverable | Completion check |
| --- | --- | --- |
| M10: Authenticated player entry | Production identity linking, ownership checks on queue/status/match reads, and a small web queue | A player can enqueue, cancel, and inspect only their own queue/match data |
| M11: Mordhau match profiles | Configurable queue profiles for the chosen mode, team size, rating rules, and region | A full queue group is balanced and persisted with its profile |
| M12: Server registry and reservation | Register healthy community servers, track mode/capacity/region, reserve a server atomically | Two simultaneous matches cannot claim the same remaining slot |
| M13: Mordhau bridge | Translate verified server events into match lifecycle commands and result attribution | Duplicate events are harmless; incomplete or unverifiable results do not change ratings |
| M14: Pilot operations | Moderation, observability, reconnect behavior, failure recovery, and small-group rollout | A pilot can finish matches, recover from server failure, and diagnose failed joins/results |

## Assumptions for the pilot

- Platform: PC Mordhau.
- Server: a community/dedicated server the project controls.
- Queue: start with 1v1 if the server mode supports the desired duel experience; choose a different initial profile before M11 if the actual goal is teamfight.
- Quick Play: out of scope unless an approved official interface is identified.
- Credentials: production player identity replaces development sessions before opening the queue to the public.

## External dependency

The feasibility spike requires access to a current Mordhau PC community server and at least two clients that can join it. Without that, we can prepare the ArenaCore-side adapter contract and test harness, but we cannot claim the Mordhau join or result path has been proven.
