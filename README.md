# ft_irc

A multi-client **Internet Relay Chat (IRC)** server built from scratch in **C++98** (42 School networking project), compatible with standard IRC clients (such as Irssi, HexChat, or netcat).

## Features

- **Non-blocking I/O multiplexing** — Single-threaded event loop powered by `poll()` handling multiple concurrent TCP clients cleanly without blocking or forking.
- **Authentication & Registration** — Password verification (`PASS`), nickname (`NICK`), and username (`USER`) registration with RFC-style numeric replies.
- **Channels & Messaging** — Channel creation and joining (`JOIN`, multi-channel & key support), leaving (`PART`), private and channel messaging (`PRIVMSG`), and clean disconnection (`QUIT`).
- **Operator Controls & Channel Modes** — Channel operators (`@`) supporting `KICK`, `INVITE`, `TOPIC`, and `MODE`:
  - `+i / -i` — Invite-only channel
  - `+t / -t` — Restrict `TOPIC` changes to channel operators
  - `+k / -k` — Set or remove channel password (key)
  - `+o / -o` — Grant or revoke operator privileges
  - `+l / -l` — Set or remove channel user limit

## Build & Run

```bash
# Compile the IRC server
make

# Start the server on a given port with a connection password
./ircserv <port> <password>
```

Example:

```bash
./ircserv 6667 secretpass
```

Connect using `nc` or an IRC client:

```bash
nc -C 127.0.0.1 6667
PASS secretpass
NICK alice
USER alice 0 * :Alice
JOIN #general
PRIVMSG #general :Hello world!
```

## Project Structure

```text
ft_irc/
├── Makefile
├── include/
│   ├── Server.hpp
│   ├── Client.hpp
│   ├── Channel.hpp
│   ├── Error.hpp
│   └── Colors.h
└── src/
    ├── main.cpp
    ├── Server.cpp
    ├── Client.cpp
    ├── Channel.cpp
    ├── cmds.cpp
    └── Modes.cpp
```
