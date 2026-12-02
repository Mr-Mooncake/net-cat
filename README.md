# TCP-Chat

A group chat server written in Go that recreates **NetCat** (`nc`) in
server–client mode. One server listens on a TCP port, up to 10 people connect
with `nc`, choose a name, and talk in a shared room, with timestamps, join and
leave notices, and the full chat history for anyone who arrives late.

Built with only the Go standard library: `net`, `bufio`, `sync`, `time` and
friends.

```text
$ nc localhost 8989
Welcome to TCP-Chat!
         _nnnn_
        dGGGGMMb
       @p~qp~~qMb
       M|@||@) M|
       @,----.JM|
      JS^\__/  qKL
     dZP        qKRb
    dZP          qKKb
   fZP            SMMb
   HZM            MMMM
   FqM            MMMM
 __| ".        |\dS"qML
 |    `.       | `' \Zq
_)      \.___.,|     .'
\____   )MMMMMP|   .'
     `-'       `--'
[ENTER YOUR NAME]: Lee
[2026-12-02 09:11:57][Yaser]:Hello everyone
[2026-12-02 09:11:58][Lee]:hi Yaser
[2026-12-02 09:11:59][Lee]:
```

## Contents

- [Features](#features)
- [Getting started](#getting-started)
- [How a session works](#how-a-session-works)
- [How it's built](#how-its-built)
- [Project structure](#project-structure)
- [Testing it by hand](#testing-it-by-hand)
- [Team](#team)

## Features

| Feature | What happens |
|---|---|
| Welcome screen | Every new connection gets a greeting, the Linux penguin, and a name prompt. |
| Required names | An empty name is rejected and the prompt is shown again. |
| Message format | Every message is stamped with the time and sender: `[2026-12-02 09:11:57][Yaser]:Hello` |
| Chat history | A client who joins late receives every earlier message first. |
| Join and leave notices | Everyone else sees `Lee has joined our chat...` and `Lee has left our chat...`. |
| Empty messages | Blank lines are never broadcast; the sender just gets a fresh prompt. |
| 10-client limit | The 11th connection is told `Chat is full. Try again later.` and closed. The slot frees up when someone leaves. |
| Clean exits | Typing `exit`, pressing Ctrl+C or closing the terminal only ends that client's session. The others stay connected. |
| Crash protection | A panic in one client's session is caught and logged instead of taking down the server. |

## Getting started

You need [Go](https://go.dev/dl/) 1.26 or newer and `nc` (NetCat).

**Start the server**

```bash
go run .          # listens on the default port, 8989
go run . 2525     # listens on port 2525
```

```text
Listening on the port :8989
```

More than one argument prints the usage message and exits:

```text
$ go run . 2525 localhost
[USAGE]: ./TCPChat $port
```

**Build a binary instead**

```bash
go build -o TCPChat .
./TCPChat 2525
```

**Join the chat** from as many terminals (or machines) as you like:

```bash
nc localhost 8989        # same machine
nc 192.168.1.20 8989     # another machine on the network: use the server's IP
```

Type a message and press Enter to send it. Type `exit` or press Ctrl+C to leave.

## How a session works

```text
 client connects
       │
       ▼
 server full? ──yes──► "Chat is full. Try again later." ──► close
       │ no
       ▼
 send welcome + logo + "[ENTER YOUR NAME]: "
       │
       ▼
 read name ◄──── empty? ask again
       │
       ▼
 replay chat history to this client
       │
       ▼
 register client, tell the others "<name> has joined our chat..."
       │
       ▼
 ┌─► read a line ──── "exit" or disconnect ──► unregister, tell the others
 │        │                                     "<name> has left our chat..."
 │        ▼
 │   empty? ──yes──► show prompt again ─┐
 │        │ no                          │
 │        ▼                             │
 │   save to history, send to everyone  │
 │   else, show prompt again            │
 └──────────────────────────────────────┘
```

## How it's built

**One goroutine per client.** The accept loop in `server.Start` never waits on
a client. Each connection gets its own goroutine running `handleClient`, so a
slow typist never holds anyone else up.

**A counted limit of 10.** Before starting a session, the server takes a slot
with `acquireSlot`, a counter behind a mutex. When the session ends, a
`defer releaseSlot()` gives it back, whether the client typed `exit`, pressed
Ctrl+C, or crashed.

**Shared data is always locked.** Three pieces of state are shared between
client goroutines, and each has its own lock:

| Data | Lock | Why |
|---|---|---|
| The list of connected clients | `sync.RWMutex` | Many readers (every broadcast) and few writers (join and leave). |
| The chat history | `sync.Mutex` | `All()` returns a copy, so nobody loops over the slice while it grows. |
| Each client's connection | `sync.Mutex` per client | Two broadcasts can never interleave their bytes on one connection. |

**Broadcasts can't be blocked by a broken client.** A message is sent to each
receiver in its own goroutine, and every write has a 2-second deadline. If a
client's connection is stuck or dead, its write fails, that connection is
closed, and everyone else still gets the message on time. The list of
receivers is copied before sending, so the lock is never held while writing to
the network.

**Errors end a session, not the server.** Every read and write error makes that
client's session return, and its deferred clean-up runs. A `recover()` at the
top of each session turns an unexpected panic into a log line.

## Project structure

```text
net-cat/
├── main.go            reads the port argument and starts the server
├── go.mod             module TCPChat
├── CHECKLIST.txt      the team's plan: roles, rules and milestones
└── server/
    ├── server.go      listener, accept loop, 10-client limit
    ├── client.go      Client type, name prompt, chat loop, one session per client
    ├── banner.go      welcome text, Linux logo, name prompt
    ├── message.go     Message type and the [time][name]:text format
    ├── history.go     chat history, safe for concurrent use
    └── broadcast.go   client registry, broadcasts, history replay
```

## Testing it by hand

Open one terminal for the server and three or more for clients, then check:

1. **Names:** press Enter at the name prompt. You're asked again.
2. **Messages:** send a message from one client. The others see it with a
   timestamp; the sender doesn't get it echoed back.
3. **Empty messages:** press Enter on an empty line. Nothing is sent.
4. **History:** join with a new client after a few messages. It sees all of
   them before its first prompt.
5. **Leaving:** press Ctrl+C in one client. The others see the leave notice and
   keep chatting.
6. **The limit:** connect 11 clients. The 11th is turned away. Close one and
   try again: it gets in.
7. **Usage:** run `go run . 2525 localhost`. You get the usage message.

## Team

Built in four days by a team of three, each with their own files and branch,
following the plan in `CHECKLIST.txt`.

| Member | Part |
|---|---|
| Mohammed Abu Hasan | Server and connections: `main.go`, `server.go`, the 10-client limit |
| Husain Hani Tammam | Client sessions and welcome: `client.go`, `banner.go`, plus the broadcast and history replay needed to finish the join/leave milestone |
| Baqer Alasmawi | Messages and broadcast: `message.go`, `history.go`, `broadcast.go` |
