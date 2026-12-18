# Cash Grab

A two-player money game you play on two phones. No accounts or sign-ups.

## How to play

1. One player opens the game, types their name and taps **Start a new table**.
2. They send the link it gives them to the other player, who opens it, types a name and taps **Join the table**.
3. Rock paper scissors decides who goes first. Neither player sees the other's throw until both have chosen.
4. Take turns opening envelopes. Each player starts with $50. Envelopes can add cash, multiply your total, attack the other player or cost you money.
5. After 25 of the 36 envelopes have been opened, both piles go on a balance scale. The heavier pile wins.

What's inside an envelope isn't decided until it's opened, so nobody can peek.

## How it works

It's one static page (`index.html`). The two phones talk to each other directly over WebRTC using [PeerJS](https://peerjs.com/) and its free public connection server. The phone that starts the table runs the game and keeps it saved, so either player can reload and rejoin. The host needs to keep the page open while you play.

`peerjs.min.js` is PeerJS 1.5.4, MIT licensed (see `PEERJS-LICENSE`).
