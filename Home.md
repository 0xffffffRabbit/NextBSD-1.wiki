# Network Hygiene 

### A project for generic network stack cleanups


### Completed:
- Cache rtentry and llentry in the inpcb for TCP connections.
- Draft rewrite of em driver interfacing to iflib.



### Future goals:
- Stagger mbuf clusters so that packet headers don't all hash to the same cache lines.
- Fix excessive callout manipulation in TCP.
