*This project has been created as part of the 42 curriculum by rammisse, aboukhmi.*

# ft_irc

**C++98 · TCP sockets · Event-driven I/O**

A multi-client IRC server with channel conversations, direct messages and operator controls. One `poll()` loop handles new connections and incoming data.

**[Browse the working server on the reda branch](https://github.com/LongSanyee/ft_irc/tree/reda/ft_irc)**

The default branch contains an earlier networking prototype. The commands below check out the implementation with registration, channels and command handling.

## Run a local chat

```sh
git clone --branch reda --single-branch https://github.com/LongSanyee/ft_irc.git
cd ft_irc/ft_irc
make
./ircserv 6667 demo42
```

Use an isolated development machine and a disposable password. The server uses plain TCP and listens on all interfaces.

In two more terminals, run `nc -C 127.0.0.1 6667` with OpenBSD netcat. The `-C` option sends the CRLF line endings IRC expects.

| Step | First client | Second client |
| --- | --- | --- |
| Authenticate | `PASS demo42` | `PASS demo42` |
| Choose a nickname | `NICK atlas` | `NICK dune` |
| Register | `USER atlas 0 * :Atlas` | `USER dune 0 * :Dune` |
| Join a room | `JOIN #lobby` | `JOIN #lobby` |

Send `PRIVMSG #lobby :hello from atlas` from the first client. The second client should receive the message. Reply directly with `PRIVMSG atlas :hello back`.

## Inside the server

1. [Server.cpp](https://github.com/LongSanyee/ft_irc/blob/reda/ft_irc/src/Server.cpp) accepts clients, monitors sockets and keeps an input buffer per connection. A single TCP read can carry half a command or several commands.
2. [Command.cpp](https://github.com/LongSanyee/ft_irc/blob/reda/ft_irc/src/Command.cpp) separates the command name from its parameters.
3. [Commands.cpp](https://github.com/LongSanyee/ft_irc/blob/reda/ft_irc/src/Commands.cpp) dispatches 11 commands, including `JOIN`, `PRIVMSG`, `KICK`, `INVITE`, `TOPIC` and `MODE`.

## References

[IRC protocol, RFC 1459](https://www.rfc-editor.org/rfc/rfc1459) · [Client protocol, RFC 2812](https://www.rfc-editor.org/rfc/rfc2812) · [poll(2)](https://man7.org/linux/man-pages/man2/poll.2.html)

The original project notes credit GeeksforGeeks for socket examples and AI assistance for networking calls and error codes. The server implements a subset of the protocol.
