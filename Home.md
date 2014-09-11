#Network Hygiene 

###A project for generic network stack cleanups


***

**Completed:**
- Cache rtentry and llentry in the inpcb for TCP connections.
- Draft rewrite of [em driver] (https://github.com/kmacy/freebsd-net-hyg/blob/projects/network_hygiene/sys/dev/net/intel/e1000/if_em.c) interfacing to [iflib](https://github.com/kmacy/freebsd-net-hyg/wiki/Introduction-to-the-Iflib-Draft-API) 
\(A 2000 LOC reduction in length - 3970 vs 5990\).



**Current goal:**
- [Eliminate contention between user threads and ithreads on so_rcv.](https://github.com/kmacy/freebsd-net-hyg/wiki/Lazy-Receiver-Processing)


**Future goals:**
- Stagger mbuf clusters so that packet headers don't all hash to the same cache lines.
- Fix excessive callout manipulation in TCP.
