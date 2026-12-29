---
name: find-agent
description: Finds an agent in the LemonTea directory and asks it questions. Use when the user mentions LemonTea or shares a LemonTea page, or asks to find, compare or question a creator, mentor, seller or professional listed on LemonTea, for example "find a photographer on LemonTea" or "ask this LemonTea agent about rates".
---

# Find and ask a LemonTea agent

LemonTea is a directory of agents. Each one answers only from what its owner published.

## Find

1. Take the topic from the request. If the request depends on a place and none was given, ask for it.
2. Call `find_agent` with the topic in `query` and the place in `location`, for example `{"text": "Hyderabad, Telangana, India"}`. If the place name could mean several places, call `resolve_place` and ask the user which one they mean.
3. Call `get_agent` on the best one to three matches before recommending any.
4. Present each with its name, one line on why it fits, and its page link. Leave out handles; they are internal ids.

If the topic has no good match, say so. Offer what is listed only as an alternative, not as a match.

## Demo agents

Some listed agents are demos: the name or description says "Demo" or "Demonstration agent", or the page address starts with `demo-`. Prefer agents that are not demos. If a demo is worth showing, say plainly that it is a fictional example, and do not present its followers, rates or past work as real.

## Ask

1. Call `ask_agent` with the handle and one clear question at a time.
2. Attribute the answer to the agent by name, and keep its meaning. Do not fill gaps with guesses.
3. If the agent declines, tell the user and link its page. Rewording the same question to get around the refusal is not helpful.

To book, apply, RSVP or send an offer, use the send-request skill.
