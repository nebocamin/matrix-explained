# Matrix, explained with rooms and copies

A friendly, playful page that shows what actually happens when you send a message into a Matrix group chat. In English and German, with a small game where you send, cut federation lines, take devices offline, invite someone and turn encryption on and off.

**▶ Read:** <https://nebocamin.github.io/matrix-explained/> · **▶ Play the full game:** <https://nebocamin.github.io/matrix-explained/matrix-game.html>

The language follows your browser; switch with EN/DE at the top or add `?lang=de` / `?lang=en` to the link.

![The explainer page](screenshots/01-explainer.png)

| | |
|---|---|
| ![Your address has a home](screenshots/02-addresses.png) | ![One room, three copies](screenshots/03-copies.png) |

## The explainer page

`index.html` walks through Matrix in six steps:

1. **Your address has a home**: type a name, pick a homeserver and see your `@name:server`, plus how apps and other servers find that server (`.well-known`). Then create a room: the room ID is the SHA-256 hash of the `m.room.create` event (room version 12), so it contains no server name. Change one thing and the whole ID changes.
2. **One room, three copies**: a small playground with three homeservers. Send, cut federation lines, watch outboxes, `get_missing_events` filling holes, forks and merges in each server's copy of the DAG.
3. **What the servers get to see**: the same message as a server stores it and as Mia's app shows it, with and without end-to-end encryption.
4. **Offline is fine**: switch Mia's phone off, write a few messages, switch it on again and watch one `/sync` with `limited: true` and `/messages` loading the rest.
5. **What's special about it**, and the honest trade-offs.
6. **Matrix, Reticulum and my projects**: a comparison table and [rettrix](https://github.com/nebocamin/rettrix), the Matrix ↔ Reticulum bridge.

## The game

![The Matrix game](screenshots/04-game.png)

One room, `#flurpi:freiburg.social`, three homeservers and five people:

- **You** and **kulu** on `freiburg.social` (Element),
- **Mia** on `matrix.org` (FluffyChat),
- **madpico** on `tchncs.de` (Cinny),
- **Lena** on `tchncs.de` (SchildiChat), who can join later.

`matrix-game.html` puts the whole flow on one screen:

1. **Send into the group.** The client encrypts the message, sends it to its *own* homeserver, which checks membership and power levels, signs the event, adds it to the room DAG and returns an `event_id`.
2. **Federation.** The origin server signs a transaction and sends it *directly* to every other server in the room. No server relays for another. Unreachable servers keep the transaction in an outbox with backoff.
3. **Receive and sync.** Each server verifies the signature and auth events, stores its copy, and pushes the event to its clients through `/sync`. Offline clients catch up later with their own sync token.
4. **Gaps and forks.** Cut `freiburg.social – matrix.org` and send: local clients still get the message, Mia does not. Repair the line and the servers compare copies, fetch missing events with `get_missing_events`/backfill, and merge the DAG branches again.
5. **E2EE.** With Megolm on, the servers store only `m.room.encrypted`. Metadata — who, when, which room — stays visible. Turn E2EE off to see why bridges like `rettrix` need unencrypted rooms.
6. **Membership and keys.** Invite Lena and watch a state event (`m.room.member`) travel through the DAG and change the room for every server. She can read new messages, but old 🔒 messages stay locked until someone shares the old Megolm key via a to-device message.

The log on the left tells the story step by step, the buttons sit right below the map. Click any homeserver to see its room copy, DAG tips, outbox and the JSON of the newest event it stores. Click a device to see its chat, its `/sync` backlog and whether it has the key. Click a federation line to cut or repair it. The speed slider controls the animation.

![Das Spiel auf Deutsch](screenshots/05-game-de.png)

## What is faithful to Matrix

- The client only talks to its own homeserver (`PUT /_matrix/client/v3/rooms/{roomId}/send/{type}/{txnId}`); the room is not one server.
- The origin homeserver fans out directly to every other server in the room. There is no multi-hop relay in the visualisation.
- Events are signed, have `prev_events` and `auth_events`, and form a DAG. Forks are possible; later events merge them.
- Receivers verify signatures and auth events and may ask a peer for missing events (`POST /_matrix/federation/v1/get_missing_events/{roomId}`).
- Clients receive room events through `/sync` with a `since` token; an offline client does not lose messages, its homeserver keeps them.
- The `event_id` returned by `/send` only means *your* server accepted the event. It is not proof that anyone read it.
- Read receipts are separate `m.receipt` events and can arrive later — or never.
- With E2EE, the homeserver stores ciphertext; sender, room and timestamp remain visible metadata.
- Membership changes are unencrypted state events that every server in the room must accept.
- New room members get the current Megolm session, but not automatically the history; sharing old keys is a separate step.
- A real join, invite, message and receipt all travel through the same event DAG.

## Simplifications

- Three homeservers and one room, not a whole federation.
- Membership and power levels are represented by a short check, not the full auth chain and state resolution algorithm.
- Megolm is shown as one room key with a "readable from event #n" marker; the ratchet, device lists and Olm session setup are simplified to a to-device key delivery.
- Not every event type is modelled; reactions, edits, redactions and presence are left out.
- Timestamps and message texts are illustrative.

## Reticulum vs Matrix

The sister project [Reticulum, explained](https://github.com/nebocamin/reticulum-explained) shows a very different model:

| | Reticulum | Matrix |
|---|---|---|
| Addressing | destinations and paths | users, rooms and homeservers |
| Message path | hop by hop through the mesh | client → own homeserver → every room server directly |
| Room copy | no central replica; store-and-forward | every homeserver in the room holds a replica |
| Offline delivery | propagation nodes as mailboxes | the homeserver stores events until `/sync` |
| Identity | keys are the address | user ID at a homeserver, device keys for E2EE |
| Group chat | LXMF/whatever runs on top | room events in a shared DAG |

Read it at <https://nebocamin.github.io/reticulum-explained/>. A third sister page, [MeshCore, explained](https://github.com/nebocamin/meshcore-explained), covers the LoRa mesh MeshCore: <https://nebocamin.github.io/meshcore-explained/>

## Run it

Two self-contained HTML files, no build, no dependencies, no tracking. Open `index.html` in a browser, also offline.

## License

GPL-3.0, see [LICENSE](LICENSE). Matrix is a protocol, not a product; the homeserver and client names are used for illustration.
