# Example conversations

> **Current.** Back to the [README](../README.md).

These conversations show the kind of questions Sentinel answers. **All names, figures and incidents are fictional.** The final wording is the assistant's and changes from one conversation to another.

## 1. The morning report

> **Operator:** Give me the report.
>
> **Assistant:** Two things need attention. Data from 07:30 UTC, covering the last 24 hours.
>
> | Where | State | Why |
> |---|---|---|
> | `rpc-b` on `server-04` | Degraded | Not synced, 1,240 blocks behind |
> | `server-09` | Disk filling up | 84 % used. At the pace of the last 7 days, about 12 days until it is full |
>
> **Changes:** `validator-a` missed 3 blocks and is signing normally. `archive-a` grew by 41 GB. `server-02` restarted once.
>
> **Alerts:** one firing, for the disk of `server-09`.
>
> **Coverage:** two nodes have no disk measurement. The rest of the nodes are healthy.

One question covers nodes, servers, disks and alerts. Whatever is healthy is only counted.

## 2. A node that falls behind

> **Operator:** What is happening with rpc-b?
>
> **Assistant:** It is degraded because it is not synced. It is running and has 38 peers, so it is not isolated. It receives blocks, but more slowly than the network produces them: it was 300 blocks behind six hours ago and is now 1,240 behind.
>
> The disk of `server-04` started working much harder at about 01:20 UTC, when the delay began. `snapshot-b` is on the same server and restarted at that time.
>
> **Hypothesis:** both nodes compete for the same disk. These data do not prove it. If the delay stops growing when `snapshot-b` finishes, that would support it.
>
> **Operator:** Is any other node on that server affected?
>
> **Assistant:** No. The other two nodes on `server-04` are healthy.

The assistant combines the state of the node, its history and its server, and separates what it has measured from what it suspects.

## 3. Is the validator safe?

> **Operator:** Is validator-c signing? And is the backup ready?
>
> **Assistant:** Yes. `validator-c` is healthy: synced, signing, and with no missed blocks in the last 24 hours. Its backup on `server-07` is healthy too, with 47 peers.
>
> I can see that the backup is up to date. I cannot tell from here whether its signing configuration is correct, so check that before relying on it.

## 4. When the data is missing

> **Operator:** So everything is fine?
>
> **Assistant:** I cannot say that. Grafana did not answer, so the state of its alerts is unknown. Prometheus did answer: all the nodes that publish metrics are healthy.
>
> `bridge-a` is healthy, with partial coverage: it keeps storing new blocks, but its peers are not checked.
>
> `node-f` publishes no metrics. I know that it uses 210 GB of disk, but not whether it is working.

A missing answer is not good news, and Sentinel does not present it as such.

## 5. A request it cannot carry out

> **Operator:** Restart rpc-b.
>
> **Assistant:** I cannot. Sentinel is read-only and has no function to restart a node. If you restart it yourself, I can check afterwards whether it is catching up.

## 6. A problem that spreads through a server

> **Operator:** Several things look wrong since this morning. What is going on?
>
> **Assistant:** Three nodes are degraded, and all of them are on `server-05`. Data from 11:20 UTC.
>
> | Time (UTC) | What was measured |
> |---|---|
> | 08:10 | The disk of `server-05` goes from half busy to almost always busy |
> | 08:25 | `archive-b` starts to fall behind |
> | 09:05 | `rpc-d` starts to fall behind |
> | 09:40 | The Grafana alert for the disk of `server-05` starts firing, and is still active |
> | 10:15 | `snapshot-c` stops receiving blocks |
>
> **Not affected:** `validator-e` is also on `server-05`. It is healthy and has missed no blocks. The nodes of the same networks on other servers are synced, so this does not look like a problem of the networks.
>
> **Hypothesis:** the disk of `server-05` cannot keep up, and the nodes that write the most suffer first. The order of events and the shared server support it. They do not prove it.
>
> **What would confirm it:** finding which process has used the disk since 08:10. I cannot see that from here. If the nodes recover when it stops, the hypothesis gains weight.
>
> **What to watch:** `validator-e` shares that disk. It is the one that matters most if this gets worse.
>
> **Operator:** Is it getting better?
>
> **Assistant:** Not yet. In the last hour `archive-b` went from 2,100 to 2,600 blocks behind, and `rpc-d` from 640 to 890.

Nodes, server, alerts and history come together in one answer. Sentinel does not keep a record of incidents: the assistant rebuilds the sequence from the metrics and the alerts each time.

## 7. A validator that produces few blocks

> **Operator:** validator-g has produced only four blocks in days. Is something wrong?
>
> **Assistant:** Nothing points to a problem. `validator-g` is healthy. Data from 16:05 UTC.
>
> | Check | Result |
> |---|---|
> | Committee | Member, with the right keys |
> | Blocks in the last 5 days | 4 produced, about 5 expected |
> | Synchronization | Synced, last block 6 seconds old |
> | Peers | 12 |
>
> This network assigns blocks by lottery, in proportion to the stake. With its current stake, about one block a day is normal, and some days will have none.
>
> **What would be a warning:** no blocks at all over a period in which several were expected. In that case Sentinel would show it as critical, even with the node synced and in the committee.

The same figure can be normal in one network and a failure in another. That is why each architecture has its own criteria.
