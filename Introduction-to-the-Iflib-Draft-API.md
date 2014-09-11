There are, in effect, three parts to the iflib interface:

- The two parts to sub-classing the if_shared_context providing device dependent (DD) logic:
   - [Critical path packet transmit and receive exported through function pointers in the if_shared_context](https://github.com/kmacy/freebsd-net-hyg/wiki/DD-packet-transmit-and-receive-functions) 
  - [Slower configuration functions that use the kobj interface in the if_shared_context](https://github.com/kmacy/freebsd-net-hyg/wiki/DD-Configuration-Functions)
- [The device independent (DI) logic in iflib provided to manage device indpendent state for the driver](https://github.com/kmacy/freebsd-net-hyg/wiki/DI-Functions)


In order that the device driver can be treated as a subclass of the [if_shared_context](https://github.com/kmacy/freebsd-net-hyg/blob/projects/network_hygiene/sys/net/iflib.h#L100) a shared 
context has to be included in the driver's softc as the first element. The 6 function pointers in
the shared context define transmit and receive and should be initialized in the driver's attach 
function. Iflib manages the driver's state so the driver only registers its own probe and attach 
functions with the bus and provides downcalls to the device specific parts of the other device_ 
functions to shared context for iflib to use.