 Storage Energistics, A Factorio Mod
##### Digitally transfer items via the circuit network!
![](https://i.imgur.com/CLhfsdH.png)
## About
Storage Energistics(SE) adds new item storage and transportation mechanics which utilize the circuit network as a delivery medium.

Items are moved directly between connected nodes(chests), expending power in the process. Transportation is not limited by distance, however larger distances require [increasing power](https://github.com/Nividica/FactorioStorageEnergistics/wiki/Behaviors#power-calculation).

Network Power requires conditioning and is not pulled directly from the electricity grid. [Energy buffers](https://github.com/Nividica/FactorioStorageEnergistics/wiki/Entities#energy-buffer) must be placed and connected to the circuit network to provide the required power.

Item transfers are coordinated and controlled by a [Network Controller](https://github.com/Nividica/FactorioStorageEnergistics/wiki/Entities#network-controller). A minimum of one controller is required per network. Additional controllers provide no inherit benefits but can be used to [share power](https://github.com/Nividica/FactorioStorageEnergistics/wiki/Behaviors#power-sharing--network-bridging) between distinct networks.

Devices can be connected to both a red and green network. This allows that device to share its contents with, or request items from, either network.

Items can be provided to, or requested from, the logistics network via purpose-made [chests](https://github.com/Nividica/FactorioStorageEnergistics/wiki/Entities#provider-interface).

[Factorio Forum Link](https://forums.factorio.com/viewtopic.php?f=190&t=61160)

[Mod Portal Link](https://mods.factorio.com/mod/storage_energistics)

## Sections
[Items](https://github.com/Nividica/FactorioStorageEnergistics/wiki/Items)

[Entities](https://github.com/Nividica/FactorioStorageEnergistics/wiki/Entities)

[Behaviors](https://github.com/Nividica/FactorioStorageEnergistics/wiki/Behaviors)

## Hotkeys
N: Show/Hide the storage network overview window.


### Petroleum Quartz
![](https://github.com/Nividica/FactorioStorageEnergistics/blob/master/Graphics/Icons/SE_Petroleum_Quartz.png) Allows matter-energy conversion when excited.

Produced from crystallizing petroleum gas on stone via electrolysis.

***

### Phase Transition Coil
![](https://github.com/Nividica/FactorioStorageEnergistics/blob/master/Graphics/Icons/SE_PhaseTransitionCoil.png) Regulates matter-energy conversion, sends and receives matter streams. Needed by most storage network devices.

Produced from winding petroleum quartz with a copper coil along with a control processor and protective housing.

***

### Pattern Buffer
![](https://github.com/Nividica/FactorioStorageEnergistics/blob/master/Graphics/Icons/SE_Pattern_Buffer.png) Can hold a large number of matter streams(items).

Produced from a large quantity of quartz, power storage, and a control processor.


### Network Controller
![](https://github.com/Nividica/FactorioStorageEnergistics/blob/master/Graphics/Icons/SE_Controller.png) Coordinates communication between storage network devices via the circuit network.
When connected to both a red and green network, power requests from one can be [satisfied by the other](https://github.com/Nividica/FactorioStorageEnergistics/wiki/Behaviors#power-sharing--network-bridging).

***

### Energy Buffer
![](https://github.com/Nividica/FactorioStorageEnergistics/blob/master/Graphics/Icons/SE_EnergyAcceptor.png) Provides high frequency power, 162.9GHz, to storage network devices.
When in range of the electric grid, charges until full. When any device requests power for a transfer the buffer will provide that power, if possible, from its internal charge.

***

### Storage Chests
![](https://github.com/Nividica/FactorioStorageEnergistics/blob/master/Graphics/Entity/SE_ChestMk1.png) Provides items to the storage network, and stores pushed items.

![](https://github.com/Nividica/FactorioStorageEnergistics/blob/master/Graphics/Entity/SE_ChestMk2.png) High Capacity Storage

Exposes its contents to the network, and receives items pushed into network. Can be marked as read-only which prevents the network from storing new items in the chest.

Read-only mode can be used to provide items to the network, but the network can not add new items to the storage chest. This is useful when you want to store the result of an assembler, but do not want that item filling up your storage.

***

### Network Interface
![](https://github.com/Nividica/FactorioStorageEnergistics/blob/master/Graphics/Entity/SE_InterfaceChest.png) Transfers items in or out of the storage network based on filters.
The interface chest can request from, and push items to, the storage network. When a filter is set via the GUI, the interface will request that item from the network.

If an item is added to the chest which does not match any filter, or causes the amount stored to exceed the request amount, that item is [pushed to the network](https://github.com/Nividica/FactorioStorageEnergistics/wiki/Behaviors#pushed-items).

***

### Provider Interface
![](https://github.com/Nividica/FactorioStorageEnergistics/blob/master/Graphics/Entity/SE_ProviderChest.png) Requests items from the storage network, and passively provides them to the logistics network.
The provider interface behaves just like the interface chest, however stored items are also provided to the logistics network.

***

### Requester Chest
![](https://github.com/Nividica/FactorioStorageEnergistics/blob/master/Graphics/Entity/SE_RequesterChest.png) Requests items from the logistics network, and passively provides them to the storage network.
The requester chest requests items from the logistics network, and provides them to the storage network. It does not push its items into the network.

### All Chests
When not connected to a network, these act like a regular chest.

### Pushed Items
When an item is pushed, the network will locate an available storage chest and deposit the item there.

### Transfer Priority
When a request is made, and there is more than one storage chest available with that item the following rules are applied
1. Take item from storage chest with read/write mode.
2. Take item from storage chest with read-only mode.

### Power Sharing / Network Bridging
When a transfer request is initiated from a node, its network will be asked to provide power for that request. If the network can not provide all of the required power any remaining power is requested from a bridged network. This will continue until all bridged networks have been searched.

### Power Calculation
The amount of power required to move items from point to point depends on the number of items being moved as well as the distance those items will travel. Distance is calculated by the [Manhattan distance](https://en.wikipedia.org/wiki/Taxicab_geometry) between chunks. There is no distance cost when the source and destination are in the same, or neighboring chunks.

Required Power: 
```
 DistanceX  = Abs(Source.X - Dest.X)
 DistanceY  = Abs(Source.Y - Dest.Y)
 Neighbor   = DistanceX <= 1 and DistanceY <= 1
 ChunkPower =  if Neighbor then 0 else ((DistanceX + DistanceY) * PowerPerChunk)
 ItemPower  = ItemCount * PowerPerItem

 RequiredPower = ItemPower + ChunkPower
```


Both power-per-item and power-per-chunk are configurable.

### Copy/Paste
Settings can be copy/pasted to set the filters of an [Interface](https://github.com/Nividica/FactorioStorageEnergistics/wiki/Entities#network-interface), or the readonly state of [storage chests](https://github.com/Nividica/FactorioStorageEnergistics/wiki/Entities#storage-chests)

Copying from an assembly machine will set the exact recipe amounts.

Hotkeys
N: Show/Hide the storage network overview window.