# Network Hygiene 

### A project for generic network stack cleanups


### Completed:
- Cache rtentry and llentry in the inpcb for TCP connections.
- Draft rewrite of em driver interfacing to [iflib](https://github.com/kmacy/freebsd-net-hyg/wiki/Introduction-to-the-Iflib-Draft-API).



### Future goals:
- Stagger mbuf clusters so that packet headers don't all hash to the same cache lines.
- Fix excessive callout manipulation in TCP.
