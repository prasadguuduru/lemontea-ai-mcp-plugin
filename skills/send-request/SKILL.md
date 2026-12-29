---
name: send-request
description: Prepares, previews and sends a request to the owner of a LemonTea agent, and checks for a reply. Use when the user wants to book, apply, RSVP, pitch, send an ad request or ask for a viewing through LemonTea, or asks whether a LemonTea request was answered.
---

# Send a request through LemonTea

A request goes to a real owner, who accepts or declines it. Nothing is booked, paid or confirmed by sending one.

## Send

1. Get the agent's handle from `find_agent` or `get_agent`.
2. Call `request_action` with only the handle. It returns the requests this agent accepts and the fields each one needs.
3. Ask the user for any required field they have not given, including the email address for replies. Never invent a value.
4. Call `request_action` again with `actionId`, the declared fields inside `payload`, the reply address in `guestEmail`, and `dryRun: true`. Nothing is sent.
5. Show the user the agent's name, every field that will be sent, and the reply address. Ask whether to send it.
6. Only after the user says yes to that preview, make the same call without `dryRun`. If anything changes, preview again.
7. Say the request was sent and is waiting for the owner. Give the user the request id so they can check on it later.

If the agent is a demo, tell the user before step 3 that its owner is fictional and no real person will act on the request.

Send one request at a time, to the agent the user chose. Do not send the same request to a list of agents.

## Check for a reply

Call `action_status` with the handle and the request id. Report the status as given, and pass on any message from the owner. A pending request is still waiting; it is not a held slot.
