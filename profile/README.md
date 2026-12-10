<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/logo/lockup-dark.svg">
  <img src="assets/logo/lockup-light.svg" alt="UC2X, Unified Command &amp; Control of Heterogeneous Unmanned Vehicles" height="128">
</picture>

*Unified Command & Control of Heterogeneous Unmanned Vehicles: one control station for vehicles in the air, on land, at sea and under water.*

</div>

## What it is

Unmanned vehicles of different kinds usually come with their own control station. A team that operates more than one kind works with several tools at once.

UC2X is one station for all of them. The operator sees and commands every vehicle in the same way, whatever its domain or manufacturer, and a new kind of vehicle plugs in without changing the rest of the station.

## How it works

```mermaid
flowchart TB
    subgraph operators["<b>Operators</b>"]
        direction LR
        monitor("<b>Monitor</b><br>Position, power<br>and health")
        command("<b>Command</b><br>Actions and<br>missions")
        manual("<b>Take control</b><br>Manual control<br>by one operator")
        monitor ~~~ command ~~~ manual
    end

    subgraph station["<b>UC2X</b>"]
        direction LR
        view("<b>One view</b><br>Every vehicle<br>on one screen")
        way("<b>One way</b><br>Same actions<br>for any vehicle")
        plug("<b>Plug-in</b><br>New vehicle<br>types plug in")
        view ~~~ way ~~~ plug
    end

    subgraph vehicles["<b>Vehicles</b>"]
        direction LR
        air("<b>Aerial</b><br>Multirotors and<br>fixed wing")
        ground("<b>Ground</b><br>Rovers and<br>tracked robots")
        surface("<b>Surface</b><br>Boats and<br>surface drones")
        underwater("<b>Underwater</b><br>Remote and<br>autonomous")
        air ~~~ ground ~~~ surface ~~~ underwater
    end

    operators <--> station
    station <--> vehicles

    classDef card fill:transparent,stroke:#8c959f,stroke-width:1px
    class monitor,command,manual,view,way,plug,air,ground,surface,underwater card
    style operators fill:transparent,stroke:#8c959f,stroke-width:1px,rx:14,ry:14
    style station fill:transparent,stroke:#34d399,stroke-width:3px,rx:14,ry:14
    style vehicles fill:transparent,stroke:#8c959f,stroke-width:1px,rx:14,ry:14
```

## Status

UC2X is a research prototype in early development. Its repositories are private for now.
