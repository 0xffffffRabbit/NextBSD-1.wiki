The original idea by Druschel and Banga is described [here](http://www.read.seas.harvard.edu/~kohler/class/aosref/druschel96lazy.pdf). Their justification was to avoid overload and make process accounting fairer. However, the intent here is to re-purpose to avoid the
constant contention between the ithread and the user process for the so_rcv lock on the receive socket buffer.

The basic idea is to use an [extensible lock-free hashtable](http://www.cs.tau.ac.il/~shanir/nir-pubs-web/Papers/Split-Ordered_Lists.pdf) keyed by the same hash of the 4-tuple used in the flowtable code to
store buf_rings to defer packet receive processing to the user process. Processing acks for tx segments 
is typically more latency sensitive and not as prone to contention between the top-half and bottom-half and so will continue to be processed in the receiving ithread (in the common case of direct dispatch).