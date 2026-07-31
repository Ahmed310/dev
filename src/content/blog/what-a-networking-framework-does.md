---
title: "What a networking framework actually does"
description: "Between your Send call and the other player seeing it, a lot happens, including how that same call runs unchanged over ENet, LiteNetLib, WebSockets, or TCP. The whole path, using FigNet as the worked example."
pubDate: 2026-07-09
cover: "/media/blog/networking.svg"
tags: ["networking", "fignet", "netcode", "transport"]
---

When you use a multiplayer engine, you call something like `Send(message)` and a moment later it shows up on another machine. Most games get built entirely on top of that call without anyone needing to know what happens in between.

Building FigNet meant taking that apart and owning every piece of it, transport included. This post is the whole path: from your send call to the other player seeing the result, using FigNet as the worked example. It covers Core and the transport abstraction underneath it. Later posts go deeper into Entangle, the room and replication layer built on top.

## What a networking layer has to do

Six jobs sit underneath everything here, and every design choice below traces back to one of them:

- **Move bytes between machines.** The lowest job: get a chunk of data from here to there over an unreliable internet.
- **Know who is who.** Track every participant, and handle them connecting, dropping, and timing out.
- **Turn game data into bytes and back.** A position or a chat line has to become a compact sequence of bytes, and be rebuilt exactly on the other side.
- **Pick the right reliability per message.** Some data must arrive, in order. Some can be dropped without anyone caring. These want very different handling.
- **Be fast and quiet.** This runs many times a second, so it cannot allocate garbage and stutter the game.
- **Stay independent of the transport.** The game code should work the same whether it runs on UDP, WebSockets, or something else.

## The vocabulary

A few words make the rest of this readable.

- **Peer:** one participant in the session, a connected client or the server. Each peer has an id. FigNet models every connection as a peer.
- **Message:** a unit of game data you send, like a movement update, an action, or a chat line.
- **Socket:** the low level endpoint that actually pushes and pulls bytes over the network.
- **Provider (transport):** the concrete library that moves packets. FigNet can run on ENet, LiteNetLib, WebSocket, or TCP, and each of these sits behind a common interface.
- **Packet:** the actual bytes that travel over the wire.
- **Reliability:** whether a message is guaranteed to arrive, and in order. Reliable ordered for things that must not be lost, unreliable for things that are replaced constantly anyway.
- **Tick:** the fixed heartbeat at which the system drains its queues and processes what came in and what needs to go out.

That is the whole glossary.

## FigNet at a glance

FigNet is built in layers, and each layer only knows about the one below it:

<figure class="fig">
<svg viewBox="0 0 640 292" xmlns="http://www.w3.org/2000/svg" role="img" aria-label="FigNet layer stack" font-family="'JetBrains Mono', ui-monospace, monospace">
<defs><marker id="ah" markerWidth="9" markerHeight="9" refX="4.5" refY="4.5" orient="auto"><path d="M0 0 L9 4.5 L0 9 Z" fill="#7ee1c4" fill-opacity="0.6"/></marker></defs>
<rect x="40" y="12" width="560" height="48" rx="9" fill="#7ee1c4" fill-opacity="0.06" stroke="#7ee1c4" stroke-opacity="0.45"/><text x="60" y="41" fill="#dfe3ea" font-size="14">Your game  ·  Unity client</text>
<rect x="40" y="80" width="560" height="52" rx="9" fill="#7ee1c4" fill-opacity="0.06" stroke="#7ee1c4" stroke-opacity="0.45"/><text x="60" y="104" fill="#7ee1c4" font-size="14">Entangle</text><text x="60" y="121" fill="#8b93a1" font-size="12">rooms, entities, the tick loop</text>
<rect x="40" y="152" width="560" height="52" rx="9" fill="#7ee1c4" fill-opacity="0.06" stroke="#7ee1c4" stroke-opacity="0.45"/><text x="60" y="176" fill="#7ee1c4" font-size="14">FigNet Core</text><text x="60" y="193" fill="#8b93a1" font-size="12">peers, messages, sockets</text>
<rect x="40" y="224" width="560" height="52" rx="9" fill="#7ee1c4" fill-opacity="0.06" stroke="#7ee1c4" stroke-opacity="0.45"/><text x="60" y="248" fill="#7ee1c4" font-size="14">Providers</text><text x="60" y="265" fill="#8b93a1" font-size="12">ENet · LiteNetLib · WebSocket · TCP</text>
<g stroke="#7ee1c4" stroke-opacity="0.5" stroke-width="1.4"><line x1="320" y1="62" x2="320" y2="76" marker-end="url(#ah)"/><line x1="320" y1="134" x2="320" y2="148" marker-end="url(#ah)"/><line x1="320" y1="206" x2="320" y2="220" marker-end="url(#ah)"/></g>
</svg>
<figcaption>FigNet is layered. Each layer only knows the one below it: your game talks to Entangle, Entangle to Core, Core to a provider.</figcaption>
</figure>

This post lives entirely in Core and the layer below it. Everything here answers to two constraints: your game should never need to know which transport it is running on, and the per frame hot path should allocate about as close to nothing as code gets.

## Sockets and providers: the transport abstraction

The lowest layer is the part people assume is the whole thing: actually sending bytes. FigNet defines a single socket contract, and everything above it, Core, Entangle, your game, only ever talks to that contract. Conceptually it is tiny: connect, disconnect, send a packet with a chosen reliability, and pull received packets back out.

```csharp
public interface ISocket
{
    void Connect(string address, int port);
    void Disconnect(Peer peer);
    void Send(Peer peer, ReadOnlySpan<byte> data, Reliability reliability);
    bool Receive(out Packet packet);
}
```

<figure class="fig">
<svg viewBox="0 0 640 292" xmlns="http://www.w3.org/2000/svg" role="img" aria-label="Transport abstraction" font-family="'JetBrains Mono', ui-monospace, monospace">
<defs><marker id="ah2" markerWidth="9" markerHeight="9" refX="4.5" refY="4.5" orient="auto"><path d="M0 0 L9 4.5 L0 9 Z" fill="#7ee1c4" fill-opacity="0.6"/></marker></defs>
<rect x="210" y="12" width="220" height="44" rx="9" fill="#7ee1c4" fill-opacity="0.06" stroke="#7ee1c4" stroke-opacity="0.45"/><text x="230" y="39" fill="#dfe3ea" font-size="14">Your game code</text>
<rect x="190" y="90" width="260" height="44" rx="9" fill="#7ee1c4" fill-opacity="0.06" stroke="#7ee1c4" stroke-opacity="0.45"/><text x="210" y="117" fill="#dfe3ea" font-size="14">one socket contract</text>
<rect x="20" y="214" width="132" height="44" rx="9" fill="#7ee1c4" fill-opacity="0.06" stroke="#7ee1c4" stroke-opacity="0.45"/><text x="40" y="241" fill="#dfe3ea" font-size="14">ENet</text><rect x="172" y="214" width="132" height="44" rx="9" fill="#7ee1c4" fill-opacity="0.06" stroke="#7ee1c4" stroke-opacity="0.45"/><text x="192" y="241" fill="#dfe3ea" font-size="14">LiteNetLib</text><rect x="324" y="214" width="132" height="44" rx="9" fill="#7ee1c4" fill-opacity="0.06" stroke="#7ee1c4" stroke-opacity="0.45"/><text x="344" y="241" fill="#dfe3ea" font-size="14">WebSocket</text><rect x="476" y="214" width="132" height="44" rx="9" fill="#7ee1c4" fill-opacity="0.06" stroke="#7ee1c4" stroke-opacity="0.45"/><text x="496" y="241" fill="#dfe3ea" font-size="14">TCP</text>
<g stroke="#7ee1c4" stroke-opacity="0.5" stroke-width="1.4"><line x1="320" y1="58" x2="320" y2="86" marker-end="url(#ah2)"/><line x1="320" y1="146" x2="86" y2="210" marker-end="url(#ah2)"/><line x1="320" y1="146" x2="238" y2="210" marker-end="url(#ah2)"/><line x1="320" y1="146" x2="390" y2="210" marker-end="url(#ah2)"/><line x1="320" y1="146" x2="542" y2="210" marker-end="url(#ah2)"/></g>
</svg>
<figcaption>The game talks to one small socket contract. Each transport is a provider behind it, so switching is a config choice, not a rewrite.</figcaption>
</figure>

Each transport, ENet, LiteNetLib, WebSocket, TCP, is a provider that implements that contract in its own way. ENet gives reliable and unreliable channels over UDP, which is what most real time games want. LiteNetLib is another UDP option, pure C#, easier to step through in a debugger. WebSocket lets the exact same game run in a browser, which matters the moment a WebGL build shows up on the roadmap. TCP is the fallback for networks that block everything else: locked down corporate or school networks, places a raw UDP stack is a dead end.

Because the game only ever talks to the interface, switching transports is a configuration choice, not a rewrite. Adding a fifth provider later is not a refactor either. It is one new class that satisfies the contract.

## Peers: identity and lifecycle

Once bytes can move, someone has to keep track of who is on the other end. FigNet wraps each connection as a peer with a stable id, and manages the unglamorous but critical lifecycle around it: a peer connecting, a peer disconnecting cleanly, and the harder case, a peer that simply goes quiet and has to be timed out. Every message that arrives is tagged with the peer it came from, so the layers above always know who did what.

## Messages: turning game data into bytes

A position is a few numbers in memory. The network only moves bytes. The message layer is the translator in both directions: it serializes your data into a compact buffer to send, and rebuilds it on the far side into the same values. The goal is to spend as few bytes as possible, because bytes are bandwidth, and bandwidth is the budget you run out of first when a room fills up.

## The send and receive paths

Putting it together, a single send is a short journey. Your code hands a message to Core. Core serializes it into bytes, tags it with the reliability you asked for, and gives it to the active provider's socket. The provider turns that into a packet and puts it on the wire.

Receiving runs the same trip in reverse, on the tick: the provider's socket hands Core the raw bytes, Core figures out which peer they came from, rebuilds the message, and dispatches it to whatever is listening. Nothing in that flow mentions ENet or WebSocket by name, which is the entire point.

## Why the abstraction doesn't erase the tradeoff

TCP already gives you reliable, ordered delivery for free, so it is worth asking why not just use it everywhere. The catch: it gives you that for everything, whether you want it or not. If one packet is lost, TCP holds back every packet behind it until the lost one is resent, so called head of line blocking, and in a fast game that turns one dropped packet into a visible freeze for everyone. UDP based providers like ENet do not have that problem: an unreliable position update and a reliable inventory change can travel completely differently. That is exactly why the message layer carries a reliability tag instead of picking one policy for everything.

The socket contract still lets the layers above ask for whatever reliability they want. A TCP provider just honors that request as well as its transport allows, which is to say: not really. Picking TCP is a compatibility decision, not a performance one, and you make it knowing the tradeoff.

## Keeping it fast and quiet

All of this runs many times per second, so the hot path is written to allocate almost nothing: buffers are pooled and reused instead of being created and thrown away, and received data is copied as few times as possible on its way in. In a managed language, this discipline is what keeps the garbage collector from waking up mid match and causing the stutter every player notices.

## Up next: Entangle

That is the transport layer sorted: providers move bytes, peers track who is who, messages translate game data, and reliability is a per message choice that does not care whether it is riding on ENet or a WebSocket. Entangle builds rooms and networked entities on top of this, and that is where I am headed next, alongside shorter posts on whatever I am actually shipping in the meantime.
