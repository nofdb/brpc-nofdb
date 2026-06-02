# Future bRPC Variants

Only `brpc_rtc` is imported in the initial `brpc-nofdb` commit.

Known archive variants from the legacy migration analysis:

| Archive | Current handling |
| --- | --- |
| `brpc_rtc.zip` | Imported as the initial mainline. |
| `brpc-1.5.0.zip` | Not imported; keep as upstream/base comparison candidate. |
| `custom-brpc.zip` | Not imported; compare later if behavior diverges. |
| `brpc_rtc_epoll.zip` | Not imported; compare later for event-loop changes. |
| `bthread-dep.zip` | Not imported; contents still need separate audit. |

Future variant work should use separate branches or tags in this repository,
not additional submodules in NoFDB.
