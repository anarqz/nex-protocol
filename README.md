# nex-protocol

A server for NEX 4, the online protocol that some console games sign in, find each other and get through their NATs with. It is a Rust
library for a multiplayer mod's own server. It knows no game, no accounts and no network of servers: the program that uses it brings those.

| Module | What it does |
| --- | --- |
| `ws`, `prudp`, `rmc`, `stream`, `types` | the transport and the wire formats: PRUDP Lite in a TLS WebSocket, and the remote calls it carries |
| `kerberos` | the ticket that takes a player from the sign-in stream to the secure one |
| `rooms`, `service` | matchmaking rooms, their owner and host, and the calls themselves |
| `natcheck`, `relay` | the UDP servers a game asks what its NAT does, and the way between players whose NATs don't let them meet |
| `flood`, `limits` | what one player, or one address, may ask |
| `server` | all of it listening (`Server`), or serving connections that your program accepted (`Hosted`) |

## Using it

```toml
nex = { git = "https://github.com/anarqz/nex-protocol", rev = "<commit>" }
```

Your program says who may play, in `nex::Accounts`. There is no default that lets everyone in:

```rust
struct Players;

impl nex::Accounts for Players {
    /// The player this token belongs to, as the number the game will know it by. None: refused.
    fn sign_in(&self, peer: std::net::IpAddr, username: &str, token: &str) -> Option<u64> { ... }
    /// Asked all the time: whether this player may go on.
    fn may_play(&self, pid: u64) -> bool { ... }
}

let server = nex::Server::bind(&config, &listen, Players).await?;
server.run().await;
```

Friends, names and searches are more methods of the same trait. `nex::Extension` answers calls that this library doesn't, for a game that
makes some of its own. What a game needs besides (its access key, its server id) is in `nex::Config`.
Players who flood the server with calls are only logged; `NEX_FLOOD=enforce` in the environment kicks them, and `off` doesn't count.

`examples/local.rs` is a whole server for games on your own computer. It lets anyone in, so it listens on loopback only:

    cargo run --example local -- <access key> <cert.pem> <key.pem>
    cargo test

## Rules

- No game data, decompiler output, symbol tables or reverse-engineering notes in this repository: code only.
- Nothing here contacts the official servers of a platform or a game studio.
- Not affiliated with, endorsed by or connected to Nintendo or any game's publisher or developer. Names are used only to say what this
  software works with.

License: GNU AGPL, version 3 or later (`LICENSE`), with the terms in `ADDITIONAL-TERMS.md`. Nothing built on this has to credit it; a server whose
code you changed must offer its source to its players. `NOTICE.md` says where the code comes from. NPLN, which later games of the same
platform speak, is in https://github.com/anarqz/npln-protocol.
