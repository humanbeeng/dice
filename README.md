DiceDB
=====

DiceDB 🎲 is an extremely simple Golang-based in-memory KV store that speaks the Redis dialect.

> This is not production ready

## Story

[Arpit Bhayani](https://arpitbhayani.me) started building DiceDB to understand [Redis](https://redis.io/) better. He compiled almost all of his learning in a course titled [Redis Internals](https://arpitbhayani.me/redis) that actually laid the foundation of DiceDB.

DiceDB started as a re-implementation of Redis in Golang with the idea to build a DB from scratch and understand the micro-nuances that come with its implementation. The database does not aim to replace Redis; instead it aims to fit in and optimize itself for multi-core computations running on a single-threaded event loop.

## Why should you care?

Building a database from scratch has its own thrill, and you can leverage this to

- build a database from scratch
- learn database internals, starting with Redis
- learn about advanced data structures, algorithms, and event loops
- collaborate with other engineers and contribute back to Open Source

## Tenet

- remain product-first
- remain the easiest to work with

### Highlights

- [planned] Semi-persistent Storage
- [planned] Efficient concurrency using Goroutines

## Requirements

- Go 1.17+ installed and on PATH
- Linux or macOS (Darwin)

## Install and Run

You can run DiceDB either from source or by installing a binary with the Go toolchain.

- From source
  - Clone the repository and run the server:
    ```sh
    git clone https://github.com/dicedb/dice
    cd dice
    go run main.go
    ```
  - Or build a binary and run it:
    ```sh
    go build -o dice
    ./dice
    ```

- Install a binary via Go
  - This installs a `dice` binary into your GOPATH/bin (make sure it is on PATH):
    ```sh
    go install github.com/dicedb/dice@latest
    dice
    ```

By default, DiceDB binds to 0.0.0.0 on port 7379, so you can connect immediately with redis-cli on your machine.

## Configuration

The server supports a couple of flags:

- --host (default: 0.0.0.0)
- --port (default: 7379)

Examples:

```sh
# Run from source on a different port

go run main.go --host 127.0.0.1 --port 6380

# Run the installed binary on a different host/port

dice --host 127.0.0.1 --port 6380
```

## Quickstart (redis-cli)

1) Start the server (from source or installed binary):

```sh
# From source

go run main.go

# Or with the installed binary

dice
```

2) Connect using redis-cli (or any Redis client library):

```sh
redis-cli -p 7379
```

3) Try some basic commands:

```text
127.0.0.1:7379> PING
PONG
127.0.0.1:7379> SET k v
OK
127.0.0.1:7379> GET k
"v"
```

How it works (at a glance):

```text
┌──────────────────┐      ┌────────────────────┐      ┌────────────────────┐
│ User / redis-cli │ ───▶ │ server.RunAsyncTCP │ ───▶ │ RESP parser/decoder │
└──────────────────┘      │  (TCP on :7379)    │      └─────────┬──────────┘
                          └──────────┬─────────┘                │
                                     │                          │ RedisCmd
                                     ▼                          ▼
                          ┌────────────────────┐      ┌────────────────────┐
                          │ Command handlers   │ ───▶ │ In-memory store    │
                          │ (PING/SET/GET/…)   │      │ (core/store.go)    │
                          └────────────────────┘      └────────────────────┘
```

## Advanced examples and utilities

See [DOC.md](DOC.md) for:
- Pipelining examples (compose multiple RESP commands in one TCP write)
- Storm utilities for generating load
- Monitoring with Prometheus/redis_exporter

Run the Storm SET generator:

```sh
go run storm/set/main.go
```

## Running Tests

To run all the unit tests fire the following command

```sh
go test ./...
```

### Running a single test

```sh
go test -timeout 30s -run <pattern> <package path>

go test -timeout 30s -run ^TestByteList$ ./...
```

## Running Benchmark

```sh
go test -test.bench <pattern>

go test -test.bench BenchmarkListRedis
```

## Getting Started

To get started with building and contributing to DiceDB, please refer to the [issues](https://github.com/DiceDB/dice/issues) created in this repository.

## How to contribute

The Code Contribution Guidelines are published at [CONTRIBUTING.md](CONTRIBUTING.md); please read them before you start making any changes. This would allow us to have a consistent standard of coding practices and developer experience.

Contributors can join the [Discord Server](https://discord.gg/6r8uXWtXh7) for quick collaboration.

## Contributors

<a href = "https://github.com/dicedb/dice/graphs/contributors">
  <img src = "https://contrib.rocks/image?repo=dicedb/dice"/>
</a>

## License

DiceDB is open-sourced under [Apache License, Version 2.0](LICENSE.md).
