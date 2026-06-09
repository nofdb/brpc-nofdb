# brpc-nofdb Archive Manifest

Date: 2026-06-02

## Initial Import

The initial source tree was imported from the local pre-extracted directory:

```text
/Users/baoliang/workspace/brpc_rtc
```

Legacy NoFDB setup selects the same archive name:

```text
brpc_rtc.zip
```

Expected archive source:

```text
https://github.com/CS0522/CSBlog/releases/download/nofdb_files/brpc_rtc.zip
```

The release asset download was extremely slow during migration, so the initial
commit is based on the already extracted local source tree. A future audit
should re-download the archive, record its SHA-256, and compare it with this
tree.

## NoFDB-Relevant Features

This tree contains the features used by NoFDB's bRPC path:

- CMake `WITH_RDMA` option and `BRPC_WITH_RDMA` build define.
- `ServerOptions::use_rdma`.
- `ServerOptions::bthread_tag`.
- `bthread_set_tagged_worker_startfn`.
- bRPC RDMA endpoint/block-pool implementation and RDMA memory pool gflags.

## Build Hint

Legacy NoFDB builds this dependency with:

```bash
cmake -DCMAKE_INSTALL_PREFIX=/usr/local -DWITH_RDMA=ON -DWITH_RTC=ON -DWITH_GLOG=ON ..
make -j
```

Use `-DWITH_RTC=OFF` for the bRPC+native-RocksDB baseline. See
`docs/nofdb_modes.md` for the mode contract.
