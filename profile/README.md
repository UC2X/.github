<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/logo/lockup-dark.svg">
  <img src="assets/logo/lockup-light.svg" alt="UC2X, Unified Command &amp; Control of Heterogeneous Unmanned Vehicles" height="128">
</picture>

*Unified Command & Control of Heterogeneous Unmanned Vehicles: one control station for vehicles in the air, on land, at sea and under water.*

![Status: research prototype](https://img.shields.io/static/v1?label=status&message=research%20prototype&style=for-the-badge) ![Go 1.27](https://img.shields.io/static/v1?label=Go&message=1.27&color=00ADD8&style=for-the-badge) ![NATS](https://img.shields.io/static/v1?label=transport&message=NATS&color=27AAE1&style=for-the-badge) ![Protocol Buffers](https://img.shields.io/static/v1?label=messages&message=Protocol%20Buffers&style=for-the-badge)

</div>

## What it is

Unmanned vehicles of different kinds usually come with their own control station and their own protocol. A team that operates more than one kind works with several tools at once.

UC2X is one station for all of them. Each vehicle protocol plugs in through an adapter, and the operator sees and commands every vehicle in the same way, whatever its domain or manufacturer.

## How it works

```mermaid
flowchart TB
    subgraph operators["<b>Where operators work</b>"]
        direction LR
        monitor("<b>Monitor</b><br>Position, power<br>and health")
        command("<b>Command</b><br>Actions and<br>missions")
        manual("<b>Take control</b><br>Manual control<br>by one operator")
        monitor ~~~ command ~~~ manual
    end

    subgraph core["<b>UC2X Core</b>"]
        direction LR
        registry("<b>Registry</b><br>Every vehicle<br>and its actions")
        liveness("<b>Liveness</b><br>Which vehicles<br>are online")
        telemetry("<b>Telemetry</b><br>One format for<br>every vehicle")
        commands("<b>Commands</b><br>Checked, sent<br>and tracked")
        registry ~~~ liveness ~~~ telemetry ~~~ commands
    end

    subgraph adapters["<b>Adapters</b>"]
        direction LR
        adapter("<b>Per protocol</b><br>Maps it to<br>the contract")
    end

    subgraph vehicles["<b>What it controls</b>"]
        direction LR
        air("<b>Aerial</b><br>Multirotors and<br>fixed wing")
        ground("<b>Ground</b><br>Rovers and<br>tracked robots")
        surface("<b>Surface</b><br>Boats and<br>surface drones")
        underwater("<b>Underwater</b><br>Remote and<br>autonomous")
        air ~~~ ground ~~~ surface ~~~ underwater
    end

    operators <-->|NATS, Protocol Buffers| core
    core <-->|NATS, the same messages| adapters
    adapters <-->|Radio links, serial ports, the network| vehicles

    classDef card fill:transparent,stroke:#8c959f,stroke-width:1px
    class monitor,command,manual,registry,liveness,telemetry,commands,adapter,air,ground,surface,underwater card
    style operators fill:transparent,stroke:#8c959f,stroke-width:1px,rx:14,ry:14
    style core fill:transparent,stroke:#64748b,stroke-width:3px,rx:14,ry:14
    style adapters fill:#64748b26,stroke:#64748b26,rx:14,ry:14
    style vehicles fill:transparent,stroke:#8c959f,stroke-width:1px,rx:14,ry:14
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

UC2X is a research prototype in early development. Its repositories are private for now.
