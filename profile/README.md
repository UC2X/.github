<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/logo/lockup-dark.svg">
  <img src="assets/logo/lockup-light.svg" alt="MDUCS, Multi-Domain Unified Control System" height="128">
</picture>

*Multi-Domain Unified Control System: one control station for unmanned vehicles in the air, on land, at sea and under water.*

![Status: research prototype](https://img.shields.io/static/v1?label=status&message=research%20prototype&style=for-the-badge) ![Go 1.27](https://img.shields.io/static/v1?label=Go&message=1.27&color=00ADD8&style=for-the-badge) ![NATS](https://img.shields.io/static/v1?label=transport&message=NATS&color=27AAE1&style=for-the-badge) ![Protocol Buffers](https://img.shields.io/static/v1?label=messages&message=Protocol%20Buffers&style=for-the-badge)

</div>

## What it is

Unmanned vehicles of different kinds usually come with their own control station and their own protocol. A team that operates more than one kind works with several tools at once.

MDUCS is one station for all of them. Each vehicle protocol plugs in through an adapter, and the operator sees and commands every vehicle in the same way, whatever its domain or manufacturer.

## How it works

```mermaid
flowchart LR
    clients["Operator clients"] <--> core["Core"]
    core <--> adapters["Adapters<br>one per vehicle protocol"]
    adapters <--> air["Aerial vehicles"]
    adapters <--> ground["Ground vehicles"]
    adapters <--> surface["Surface vehicles"]
    adapters <--> underwater["Underwater vehicles"]
```

- The **core** knows which vehicles exist and carries every message between operators and vehicles.
- An **adapter** translates one vehicle protocol into the message contract. Supporting a new kind of vehicle means writing an adapter, not changing the core.
- The **message contract** describes every vehicle with the same messages: what it is, where it is and what it can do.

## Components

| Component | What it is | State |
| --- | --- | --- |
| `core` | The service at the centre, written in Go with an embedded NATS server | Starts and answers a status request |
| `protocol` | The message contract, in Protocol Buffers | Design approved, schema not written yet |
| Adapters | One per vehicle protocol | Planned |
| Operator clients | The interfaces that operators use | Planned |

## Status

MDUCS is a research prototype in early development. Its repositories are private for now.
