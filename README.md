# PantherDB

PantherDB is a [Bitcask](https://riak.com/assets/bitcask-intro.pdf)-style key-value store written in Rust.
It supports concurrent reads and writes, and features a TCP interface and custom load tester to track throughput and latency.

Briefly, key-value entries are stored sequentially in a multi-file, append-only log.
Delete operations append a new tombstone entry rather than removing the original.
Reads use an in-memory map from keys to log offsets, the keydir, which is built at startup and updated on put or delete operations.

## Architecture

```mermaid
flowchart TD
  subgraph Client
    S[Socket]
  end
  subgraph PantherDB
    TCP[Multithreaded TCP Handler]
    Eng[Execution Thread pool]
    Req["Request layer
      (maintains the keydir)"]
    Stor[(Storage layer)]
  end
  S -- TCP request --> TCP
  TCP -- add operation to channel --> Eng
  Eng --> Req
  Req --> Stor
  Stor -. via oneshot channel .-> TCP
  TCP -- response --> S
```

### API

The database operations are:

- `Put(key, value)`
- `Get(key)`
- `Delete(key)`
- `Contains(key)`

They are exposed via a custom TCP API.
PantherDB uses [rkyv](https://rkyv.org/) to encode request structs for zero-copy de-serialization.
The current implementation uses one thread per connection, but I plan to migrate to async connection handling via Tokio.

### Operation execution

Database operations are handled by a thread-pool.
The concurrency model supports multiple concurrent reads along with one write.
To avoid blocking reads on a backlog of writes, PantherDB routes `Put` and `Delete` requests to a dedicated write thread.
All database operations construct a oneshot channel and return the receiver to the caller.
The result of the operation is sent via the oneshot channel once the operation has completed.

### Keydir

PantherDB uses an in-memory index to track offsets for entries in the log.
The Request layer maintains the keydir, keeping it in sync with disk storage, and makes read and write requests to the storage layer.
The keydir is stored in a [dashmap]() to support concurrent read and write access.

### Storage

The Storage layer handles direct interaction with the disk.
It uses positional reads and writes for concurrent operations.
Multiple files are supported, and file handles are stored in a [papaya](https://docs.rs/papaya/latest/papaya/index.html) map to allow online modifications to the file list.

Entries include a crc32 checksum, which is used to verify integrity when reading.
If a checksum error is encountered at startup while building the keydir, the corresponding file is truncated to the last valid entry.

PantherDB also allows online compaction based on tracking per-file total space usage and dead-space.
Compaction occurs based on configurable thresholds.
To ensure data files are processed in the correct order at startup, even after compaction, each file contains a header with a file number.

### Tradeoffs

The key trade-off that Bitcask-style databases make is prioritizing speed over storage capacity.
Because the keydir is stored entirely in memory, reads require only a single positional read and writes require only a single disk interaction to append the new entry to the log.
This is very fast, however, it means database size is limited by the number of keys that can be held in memory at one time.

## Use

PantherDB requires a TOML config.
See `run/config/db_config.toml` for an example.
You can start an instance of the database using:

```bash
cargo run path/to/config
```

For a full list of CLI options, use the `--help` flag.

PantherDB also provides a command-line REPL to allow easy manual interaction with a database.
To start a database instance in CLI mode rather than TCP mode, use:

```bash
cargo run path/to/config --repl
```

Once the REPL is started, you can use the `help` command to see a full list of available commands.

### TCP

To communicate with a PantherDB instance via TCP, use the interface defined in the protocol subcrate.

### Load testing

I want development and optimization of PantherDB to be driven by actual performance numbers.
To support rapid iteration, I created a simple closed load tester.
The code is in the `load_tester` subcrate.

The load tester sends a configurable load of operations to a database instance, tracks the response latencies, and calculates throughput and latency stats.
See `run/config/lt_config.toml` for an example config.

The easiest way to run the load tester is via an orchestration script written in Ruby.
Just run:

```bash
ruby run/run_load_test.rb
```

The script will:

1. rebuild any stale binaries
1. start an instance of the database
1. run the load tester
1. print the results and dump the details
1. shut down the database once the test is completed

It also handles auto-incrementing the names for data and output files so subsequent runs won't overwrite earlier ones.
If there is an error at any point, it will stop the entire process and print a helpful error message rather than trying to continue.

Example output looks like:

```bash
=================
Load test results
=================

Errors:
┌─────────┬──────────┬───────┐
│ status  │ avg_time │ count │
│ varchar │  double  │ int64 │
└─────────┴──────────┴───────┘
            0 rows          
Successful requests:
┌───────────┬──────────┬───────┬───────┬───────┐
│ operation │ avg_time │  p50  │  p95  │  p99  │
│  varchar  │  double  │ int64 │ int64 │ int64 │
├───────────┼──────────┼───────┼───────┼───────┤
│ Get       │  129.025 │   123 │   171 │   184 │
│ Put       │ 130.9875 │   127 │   180 │   283 │
└───────────┴──────────┴───────┴───────┴───────┘


Data saved to disk. Exiting...

Reads: 200, writes: 80, total: 280
Total time: 10.00 ms
Throughput: 28.01 ops/ms
```

## Benchmarks

TBD

## Roadmap


| Step                                     | Status      |
|------------------------------------------|-------------|
| Single-threaded MVP | Done        |
| Closed load tester | Done|
| Multi-threaded TCP handling | Done|
| Checksums | Done |
| Concurrent Keydir | Done |
| Concurrent disk IO | Done |
| Online compaction | In progress |
| Async Tokio-based TCP layer | Not started |
| Open loop load tester | Not started |
| Hint file | Not started |

## About

I created this project to deepen my understanding of Rust, concurrency primitives, and file and network IO.
All core DB code was hand-written rather than generated by an LLM.
