#Network Hygiene 

###A project for generic network stack cleanups


***

**Completed:**


**Current goal:**

- Productize iflib.
- Use mbuf vectors where advantageous.
- Add runtime configuration of number of queues and descriptors
- Add mechanism for expressing policy with respect to which cores to use for receive queues.

**Future goals:**
- [Eliminate contention between user threads and ithreads on so_rcv.](https://github.com/kmacy/freebsd-net-hyg/wiki/Lazy-Receiver-Processing)

- Fix excessive callout manipulation in TCP.
