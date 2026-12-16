# Mini Redis

An educational, in-memory key-value server written from scratch in C++.

Mini Redis speaks a basic subset of the Redis protocol (RESP) over TCP, so `redis-cli` can connect to it. It is built to learn systems programming, networking, and database internals. It is not production-ready.

See [`explanation.md`](explanation.md) for a full walkthrough of the code, design tradeoffs, known bugs, and interview questions.

---

## Current status

| Area | Status | Notes |
|---|---|---|
| TCP server (POSIX sockets) | Done | Blocking sockets, one client at a time |
| RESP request parser | Done | Arrays of bulk strings only |
| RESP response serializer | Done | Simple string, bulk string, null bulk, error, integer |
| `redis-cli` | Works (basic) | Supports the 5 commands below |
| Custom hash table | Done | Open addressing, linear probing, tombstones, rehash |
| Commands | Done | `PING`, `SET`, `GET`, `DEL`, `EXISTS` |
| Config | Done | Port from `argv[1]`, default `6375` |
| Logger | Partial | Class exists, but it is not used yet |
| Docker | Dev only | Starts a bash shell, does not build or run the server |
| Tests | Not started | No test folder in the repo |
| Persistence, TTL, auth, transactions, replication, cluster | Not started | Planned |

---

## Features

### Networking

- TCP server built with POSIX sockets.
- Configurable listening port (default `6375`).
- Supports one client at a time. A second client waits until the first disconnects.
- Clean disconnect handling when the client closes the connection.

### Storage

- Custom hash table in `include/storage/HashTable.hpp`.
- Open addressing with linear probing.
- Deletion uses tombstones.
- Automatic rehash when the load reaches 3/4.
- Supported data type: string keys and string values only.

### Commands

| Command | Usage | Reply |
|---|---|---|
| `PING` | `PING [message]` | `PONG` or the message |
| `SET` | `SET key value` | `OK` |
| `GET` | `GET key` | Value or `nil` |
| `DEL` | `DEL key` | `1` if removed, else `0` |
| `EXISTS` | `EXISTS key` | `1` if present, else `0` |

Command names are case-sensitive in the current code. Send them in uppercase.

Values with spaces or empty values do not work yet. See the limitations section.

---

## Request flow

```text
Client (redis-cli)
    │
    ▼
TcpServer        socket, bind, listen, accept, recv, send, close
    │
    ▼
RESPParser       RESP array bytes -> list of strings
    │
    ▼
CommandParser    whitespace tokenizer (legacy, redundant)
    │
    ▼
CommandDispatcher  command lookup and argument check
    │
    ▼
StorageEngine    set, get, del, exists
    │
    ▼
HashTable        open addressing with linear probing
    │
    ▼
RESPSerializer   builds RESP reply
    │
    ▼
send() back to client
```

---

## Repository structure

```text
mini-redis/
├── CMakeLists.txt
├── README.md
├── explanation.md
├── docker-compose.yml
├── docker/
│   └── dockerfile
├── include/
│   ├── server.hpp
│   ├── commands/CommandDispatcher.hpp
│   ├── config/config.hpp
│   ├── network/TcpServer.hpp
│   ├── protocol/
│   │   ├── Command.hpp
│   │   ├── CommandParser.hpp
│   │   ├── RESPParser.hpp
│   │   └── RESPSerializer.hpp
│   ├── storage/
│   │   ├── HashTable.hpp
│   │   └── StorageEngine.hpp
│   └── utils/logger.hpp
└── src/
    ├── main.cpp
    ├── server.cpp
    ├── commands/CommandDispatcher.cpp
    ├── config/config.cpp
    ├── network/Tcpserver.cpp
    ├── protocol/
    │   ├── CommandParser.cpp
    │   ├── RESPParser.cpp
    │   └── RESPSerializer.cpp
    ├── storage/StorageEngine.cpp
    └── utils/logger.cpp
```

---

## Build and run

Requirements: a C++ compiler with CMake 3.20 or newer. Ninja is optional.

```bash
cmake -S . -B build -G Ninja
cmake --build build
./build/mini-redis 6375
```

If Ninja is not installed, leave out `-G Ninja`.

### Note for Linux builds

Some file names and includes differ only by letter case:

- `CMakeLists.txt` lists `src/network/TcpServer.cpp`, but the file is `Tcpserver.cpp`.
- `src/config/config.cpp` includes `config/Config.hpp`, but the file is `config.hpp`.
- `src/utils/logger.cpp` includes `utils/Logger.hpp`, but the file is `logger.hpp`.

These build on case-insensitive file systems such as macOS, but fail on Linux. Rename the files or fix the includes before building on Linux.

---

## Try it

Start the server:

```bash
./build/mini-redis 6375
```

In a second terminal, use `redis-cli`:

```bash
redis-cli -p 6375 PING          # PONG
redis-cli -p 6375 SET foo bar   # OK
redis-cli -p 6375 GET foo       # "bar"
redis-cli -p 6375 EXISTS foo    # (integer) 1
redis-cli -p 6375 DEL foo       # (integer) 1
redis-cli -p 6375 GET foo       # (nil)
```

Netcat (`nc`) is not supported yet. The parser expects RESP arrays that start with `*`, so typing `PING` in `nc` returns `-ERR Protocol Error`.

### Wire format example

```text
Client sends:
*3\r\n$3\r\nSET\r\n$3\r\nfoo\r\n$3\r\nbar\r\n

Server replies:
+OK\r\n
```

---

## Docker

The Docker setup is a development container. It installs compilers, CMake, Ninja, gdb, and other tools, and mounts the repository at `/workspace`.

```bash
docker compose up -d
docker compose exec mini-redis bash
```

Then build and run inside the container. The server is not started automatically.

---

## Known limitations

- The server handles one client at a time. A second client blocks until the first disconnects.
- Requests must arrive in a single `recv()` call. Split requests fail, and pipelined requests are ignored after the first one.
- The RESP parser has no bounds checks and no request size limit.
- Values with spaces, empty values, and binary values break because of the join-then-split parsing step.
- Command names are case-sensitive.
- No `SIGPIPE` handling and no partial `send()` handling.
- No persistence, TTL, authentication, limits, or tests.
- The `GET` handler copies the stored value.
- The `Logger` class is unused.

---

## Roadmap

1. Fix Linux build portability and parser safety.
2. Add a per-connection read buffer and parse complete RESP frames.
3. Remove the redundant whitespace parsing step.
4. Support `INCR`, case-insensitive command names, and more commands.
5. Add unit tests with GoogleTest and sanitizers.
6. Replace the blocking client loop with an event loop (`epoll` / `kqueue`).
7. Add persistence (AOF or snapshots), TTL, and expiry.
8. Add transactions, replication, and cluster mode.
9. Add benchmarks and compare with Redis.
