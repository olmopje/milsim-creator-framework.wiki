# Wiring Events

This is the one concept the whole framework rests on. Everything else is
detail.

## Nodes never reference each other

An MCF node does not hold a pointer to another node. It **publishes** an event
name, or **listens** for one, or both. You connect two nodes by typing the same
event name into both of them.

- A node's *output* field is called something like **Triggered Event**,
  **Event Name**, **Output Event** or **Report Event**.
- A node's *input* field is usually **Trigger Event**, and some nodes have more
  specific ones — **Complete Event**, **Intel Gate Event**, **Source Event**.

The advantage is that you can move, delete, duplicate and rebuild nodes without
anything breaking, and one event can feed five listeners without any of them
knowing about each other.

The cost is that a typo is silent.

## Spelling matters, exactly

`VillageAlerted` and `villageAlerted` are two different events. Nothing throws
an error; the downstream node simply never fires, which looks identical to a
node that is broken.

MCF catches the common half of this for you. At mission start it compares every
event nodes *listen for* against every event nodes *publish*, and warns:

```
(W): [MCF] event "VilageAlerted" is never published, but is expected by
     MCF_Obj_LogicComponent (output 'Alarm', AND input 1)
(W): [MCF] Event validation found 1 event name(s) nothing publishes
```

That names both the misspelling and which node expects it. When everything
lines up:

```
[MCF] Event validation passed -- every consumed event has a publisher
```

It only catches listeners with no publisher. A node publishing an event nothing
listens for is not reported, because that is often deliberate.

## Name events after what happened

Pick names that describe the event, not the node that raised it.
`BridgeDestroyed` reads better than `Trigger7Fired` and survives you moving
things around. Six months later you will be reading the listener, not the
publisher.

## A worked chain

This is placed in the test world and confirmed working. It reads: *the player
must check two separate positions before command accepts the report.*

| Node | Setting | Value |
|---|---|---|
| Proximity Trigger "ALPHA" | Radius | `15` |
| | Triggered Event | `PointA` |
| Proximity Trigger "BRAVO" | Radius | `15` |
| | Triggered Event | `PointB` |
| Logic Node | Mode | `AND` |
| | And Input 1 | `PointA` |
| | And Input 2 | `PointB` |
| | Output Event | `BothVisited` |
| Alarm Trigger | Source Event | `BothVisited` |
| | Triggered Event | `ReportReady` |
| Recipe "report" | Trigger Event | `ReportReady` |
| | Steps | `PLAY_TEXT_LINE:Both positions checked. Sending report.` |
| Objective | Title | `Recon both approach routes` |
| | Intel Gate Event | `PointA` |
| | Complete Event | `ReportReady` |

Walking into ALPHA fires `PointA`, which unlocks the objective and tells the
Logic node one input is satisfied. Nothing else happens yet — that is the AND
node doing its job. Reaching BRAVO satisfies the second input, the Logic node
fires `BothVisited`, the Alarm relays it as `ReportReady`, the Recipe puts a
line on screen and the Objective completes.

The Alarm in the middle is optional. It is there so downstream nodes listen for
a meaningful name (`ReportReady`) rather than the Logic node's raw output. That
is a habit worth keeping: relays make a chain readable.

## Conversations publish events too

A conversation outcome publishes an MCF event like any other node. An informant
who finally tells you where the cache is can fire `CacheLocationKnown`, and the
same Logic node that would have accepted a proximity trigger accepts that
instead. The narrative layer and the trigger layer are the same layer.

## Where events run

Detection and logic run **on the server**. Clients evaluate nothing — you can
confirm this in a peer client's log, which reports
`notifying 0 proximity and 0 spotted triggers`. Player-visible output is
broadcast by RPC from the server and rendered locally on each client.
