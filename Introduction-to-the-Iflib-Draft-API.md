There are, in effect, three parts to the iflib interface:

- The two parts to providing device dependent (DD) logic:
   - [Critical path packet transmit and receive exported through function pointers in the if_shared_context](https://github.com/kmacy/freebsd-net-hyg/wiki/DD-packet-transmit-and-receive-functions) 
  - [Slower configuration functions that use the kobj interface in the if_shared_context](https://github.com/kmacy/freebsd-net-hyg/wiki/DD-Configuration-Functions)
- [The device independent (DI) logic in iflib provided to manage device indpendent state for the driver](https://github.com/kmacy/freebsd-net-hyg/wiki/DI-Functions)

Iflib manages the driver's state so the driver only registers its own device_register function provides downcalls to the device specific parts of the other device_ functions to shared context for iflib to use.


###Next Steps:

- Common framework for configuring parameters such as ring counts, queue depths, 
interrupt moderation \(and offload?\)

***
- Taskqueue groups should support a cpuset mask.
- Should be able to reassign queues to different taskqueue threads and simultaneously reassigning the corresponding interrupts
- change the number of queues on the fly
- be able to report topology, i.e. interfaces and queue numbers assigned to each taskqueue
   - report a mapping of taskq threads to cpuids
- have unbound taskqueue groups
- be able to set priority of taskqueue (group) threads
- be able to report and configure the scheduling metrics in the taskqueue threads 
   - time based scheduling of tasks (if feasible) (cooperative scheduling timer or packet count based)
- tie-in with ifconfig for reporting statistics both common and device specific
  via common path in sysctl tree (maybe categories - node in the tree rx / tx / link)



