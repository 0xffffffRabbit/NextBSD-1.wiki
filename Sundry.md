The following are random bits that need to be incorporated in to the documentation.

FreeBSD's NIC driver API requires mutli-queue capable drivers to manage their own hardware and software transmit queues. This gives drivers a lot of room to make mistakes, and has led to a lot of code being cut and paste between drivers, with bugs fixed in some places but not others.

In comparison, Linux's NIC driver API moves the software queue management up into the network stack. In Linux, packets are presented one at a time to a driver, and it only has to manage its hardware rings.

The Iflib API leapfrogs the Linux API by moving the management of transmit queues and hardware rings outside the driver. Packets
are presented one at a time to the driver, already mapped into
DMAable memory.

You could expand on it, by mentioning all the other cool stuff Iflib does, but TX management is the big one IMHO.


locking semantics:

<mmacy> all configuration paths are called with the iflib "context" lock 
<mmacy> the tx queues are serialized by cxgbe's mp_ring
<mmacy> and rx queues are only touched in the context of the corresponding taskq thread
