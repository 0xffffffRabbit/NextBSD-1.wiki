Welcome to the FreeBSD Network Hygiene wiki!

The objective of this project is modest. I aim to give vendors an (optional) cleaner simpler interface to the network stack when writing / maintaining network drivers. This entails:

- creating a layer for generating a shared sysctl tree layout that can be parsed by ifconfig or an ethtool like program to read statistics or modify common driver settings that lie outside the standard options of ifnet ioctls.

- Abstract out software ring management from drivers to eliminate the complexity and confusion of the drbr interface and avoid common driver locking mistakes. This also makes it straightforward to have more software tx queues than hardware tx to improve performance when #cpus > #queues. Longer-term it will facilitate ring groups on the rx side where packets don't need to run completion inside the interrupt thread.

- Move common busdma manipulation out of the drivers in to the shared layer.

- Simplify and create common polling versus interrupt driven logic.

Other longer term goals:
- Stagger mbuf clusters so that packet headers don't all hash to the same cache lines.
- Fix excessive callout manipulation in TCP.

