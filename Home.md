# Storage Energistics, A Factorio Mod
forked from [Nividica/FactorioStorageEnergistics](https://github.com/Nividica/FactorioStorageEnergistics)
##### Digitally transfer items via the circuit network!
![](https://i.imgur.com/CLhfsdH.png)
## About
Storage Energistics(SE) adds new item storage and transportation mechanics which utilize the circuit network as a delivery medium.

Items are moved directly between connected nodes(chests), expending power in the process. Transportation is not limited by distance, however larger distances require [increasing power](https://github.com/Pouka-dev/FactorioStorageEnergistics/wiki/Behaviors#power-calculation).

Network Power requires conditioning and is not pulled directly from the electricity grid. [Energy buffers](https://github.com/Pouka-dev/FactorioStorageEnergistics/wiki/Entities#energy-buffer) must be placed and connected to the circuit network to provide the required power.

Item transfers are coordinated and controlled by a [Network Controller](https://github.com/Pouka-dev/FactorioStorageEnergistics/wiki/Entities#network-controller). A minimum of one controller is required per network. Additional controllers provide no inherit benefits but can be used to [share power](https://github.com/Pouka-dev/FactorioStorageEnergistics/wiki/Behaviors#power-sharing--network-bridging) between distinct networks.

Devices can be connected to both a red and green network. This allows that device to share its contents with, or request items from, either network.

Items can be provided to, or requested from, the logistics network via purpose-made [chests](https://github.com/Pouka-dev/FactorioStorageEnergistics/wiki/Entities#provider-interface).

[Factorio Forum Link](https://forums.factorio.com/viewtopic.php?f=190&t=61160)

[Mod Portal Link](https://mods.factorio.com/mod/re_storage_energistics)

## Sections
[Items](https://github.com/Pouka-dev/FactorioStorageEnergistics/wiki/Items)

[Entities](https://github.com/Pouka-dev/FactorioStorageEnergistics/wiki/Entities)

[Behaviors](https://github.com/Pouka-dev/FactorioStorageEnergistics/wiki/Behaviors)

## Hotkeys
N: Show/Hide the storage network overview window.