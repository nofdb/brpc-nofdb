# NoFDB bRPC Modes

Date: 2026-06-08

`brpc-nofdb` is based on the legacy `brpc_rtc` tree imported from:

```text
/Users/baoliang/workspace/brpc_rtc
```

The imported tree reports bRPC version `1.11.0`.

## Confirmed NoFDB-Relevant Changes

The imported RTC tree is not a small patch on top of the older local
`brpc-1.5.0` tree. It contains upstream bRPC 1.11.0 changes plus NoFDB-relevant
extensions:

- RDMA support controlled by `WITH_RDMA` / `BRPC_WITH_RDMA`.
- `ChannelOptions::use_rdma` and `ServerOptions::use_rdma`.
- bRPC RDMA endpoint, helper, and block-pool implementation under
  `src/brpc/rdma/`.
- bthread tag support:
  - `bthread_tag_t`, `BTHREAD_TAG_DEFAULT`, `BTHREAD_TAG_INVALID`.
  - `bthread_attr_t::tag`.
  - `task_group_ntags` and `bthread_current_tag` gflags.
  - `bthread_getconcurrency_by_tag` and `bthread_setconcurrency_by_tag`.
  - per-tag worker creation, task selection, parking lots, and bvar counters.
  - `bthread_set_tagged_worker_startfn` for per-tag worker initialization.
- bRPC server/socket propagation of bthread tags:
  - `ServerOptions::bthread_tag`.
  - acceptor/socket/event-dispatcher propagation of the selected tag.
  - per-tag global event dispatcher selection.
- butex wake paths preserve the waiting bthread tag and wake work on the
  corresponding task group.
- Experimental coroutine support, including `brpc/coroutine.h`,
  `usercode_in_coroutine`, coroutine tests, and examples.

NoFDB core code depends on the bthread tag pieces: it configures
`task_group_ntags`, assigns `ServerOptions::bthread_tag`, and uses tagged worker
initialization for the bRPC server path.

## Build Modes

`brpc-nofdb` now supports two scheduler modes in the same repository.

### Default Mode

Default mode is selected when `WITH_RTC=OFF`, which is also the default.

```bash
cmake -S . -B build-default -DWITH_RTC=OFF
```

or with the legacy config script:

```bash
./config_brpc.sh
```

Default mode defines `BRPC_WITH_RTC=0` and forces bthread scheduling to the
default tag:

- only tag `0` is effective;
- `task_group_ntags` is ignored by the scheduler;
- global event dispatchers are created only for the default tag;
- `ServerOptions::bthread_tag` accepts only `BTHREAD_TAG_INVALID` or
  `BTHREAD_TAG_DEFAULT`;
- `bthread_set_tagged_worker_startfn` returns `ENOSYS`;
- by-tag concurrency calls only accept the default tag.

This is the mode to use for the bRPC+native-RocksDB baseline in the
`Block-based vs. RPC-based KV replication` experiment.

### RTC Mode

RTC mode is selected when `WITH_RTC=ON`.

```bash
cmake -S . -B build-rtc -DWITH_RTC=ON
```

or with the legacy config script:

```bash
./config_brpc.sh --with-rtc
```

RTC mode defines `BRPC_WITH_RTC=1` and preserves the imported `brpc_rtc`
behavior:

- `task_group_ntags` controls the number of bthread tag groups;
- worker creation is distributed across tags;
- butex wakeups and event dispatchers preserve the current bthread tag;
- `ServerOptions::bthread_tag` can bind a server/acceptor/socket path to a tag;
- `bthread_set_tagged_worker_startfn` is enabled.

This is the mode required by the NoFDB bRPC server path.

## RDMA Is Independent

`WITH_RDMA` remains an independent switch. For example:

```bash
cmake -S . -B build-default-rdma -DWITH_RTC=OFF -DWITH_RDMA=ON
cmake -S . -B build-rtc-rdma -DWITH_RTC=ON -DWITH_RDMA=ON
```

The bRPC+RocksDB baseline can use RDMA transport without enabling RTC.

## Local Verification Note

On 2026-06-08, local CMake configure was attempted for both modes:

```bash
cmake -S . -B /tmp/brpc-nofdb-build-default -DWITH_RTC=OFF -DWITH_RDMA=OFF -DBUILD_UNIT_TESTS=OFF -DBUILD_BRPC_TOOLS=OFF
cmake -S . -B /tmp/brpc-nofdb-build-rtc -DWITH_RTC=ON -DWITH_RDMA=OFF -DBUILD_UNIT_TESTS=OFF -DBUILD_BRPC_TOOLS=OFF
```

Both attempts stopped before compilation because the local macOS environment
does not have the gflags library installed. Build validation should be rerun in
the CloudLab/setup environment where bRPC dependencies are installed.
