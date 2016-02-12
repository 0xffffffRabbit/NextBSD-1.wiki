##Device Dependent Packet Transmit and Receive Functions

The `void *sc` passed as the argument to all the following functions is a pointer to the driver's softc.

    typedef struct if_pkt_info {
	    uint32_t			ipi_len;	    /* packet length */
	    bus_dma_segment_t	*ipi_segs;	    /* physical addresses */
	    uint16_t			ipi_qsidx;	    /* queue set index */
	    uint16_t			ipi_nsegs;	    /* number of segments */
	    uint16_t			ipi_ndescs;	    /* number of descriptors used by encap */
	    uint16_t			ipi_flags;	    /* iflib per-packet flags */
	    uint32_t			ipi_pidx;	    /* start pidx for encap */
	    uint32_t			ipi_new_pidx;   /* next available pidx post-encap */
	    /* offload handling */
	    uint64_t			ipi_csum_flags;	/* packet checksum flags */
	    uint16_t			ipi_tso_segsz;	/* tso segment size */
	    uint16_t			ipi_mflags;	    /* packet mbuf flags */
	    uint16_t			ipi_vtag;	    /* VLAN tag */
	    uint16_t			ipi_etype;	    /* ether header type */
	    uint8_t				ipi_ehdrlen;	/* ether header length */
	    uint8_t				ipi_ip_hlen;	/* ip header length */
	    uint8_t				ipi_tcp_hlen;	/* tcp header length */
	    uint8_t				ipi_tcp_hflags;	/* tcp header flags */
	    uint8_t				ipi_ipproto;	/* ip protocol */
	    /* implied padding */
    } *if_pkt_info_t;


`int (*isc_txd_encap) (void *sc, if_pkt_info_t pi)`

Transmit the packet described by _if_pkt_info_t_ _pi_.

`void (*isc_txd_flush) (void *sc, uint16_t qid, uint32_t _pidx_or_credits_)`

Update the hardware producer index or increment the descriptors used to _pidx_or_credits_ in queue number _qid_. This is often referred to as poking the doorbell register.

`int (*isc_txd_credits_update) (void *sc, uint16_t qid, uint32_t credits)`

Tell iflib how many credits (descriptors) have become available since the last call.

`int (*isc_rxd_available) (void *sc, uint16_t qsid, uint32_t cidx)`

Return the number of new descriptors containing new data in queue set _qsid_ starting with _cidx_.

`void (*isc_rxd_refill) (void *sc, uint16_t qsid, uint8_t flid, uint32_t pidx, uint64_t *paddrs, caddr_t *vaddrs, uint16_t count)`

Install _count_ new buffers with the physical addresses in _paddrs_ starting at _pidx_ on free list _flid_ on queue set number _qsid_. _vaddrs_ is typically not needed and is provided for devices that place their own metadata in the packet header.

`void (*isc_rxd_flush) (void *sc, uint16_t qsid, uint8_t flid, uint32_t pidx)`

Update the producer pointer on free list _flid_ in queue set number _qid_ to _pidx_ to reflect the presence of new buffers.

    typedef struct if_rxd_info {
	    uint16_t iri_qsidx;		/* qset index */
	    uint16_t iri_vtag;		/* vlan tag - if flag set */
	    uint16_t iri_len;		/* packet length */
	    uint16_t iri_next_offset; /* 0 for eop */
	    uint32_t iri_cidx;		/* consumer index of cq */
	    uint32_t iri_flowid;	/* RSS hash for packet */
	    int      iri_flags;		/* mbuf flags for packet */
	    uint32_t iri_csum_flags; /* m_pkthdr csum flags */
	    uint32_t iri_csum_data;	/* m_pkthdr csum data */
	    struct mbuf *iri_m;		/* for driver paths that manage their own rx */
	    struct ifnet *iri_ifp;	/* some drivers >1 interface per softc */
	    uint8_t	 iri_rsstype; /* RSS hash type */
	    uint8_t	 iri_pad;		/* any padding in the received data */
	    int8_t	 iri_qidx;		/* == -1 -> completion queue event
							 * >=  0 -> free list id
							 */
    } *if_rxd_info_t;

`int (*isc_rxd_pkt_get) (void *sc, if_rxd_info_t ri)`

Return hardware specific information about the buffer referred to by _ri_ in _ri_.

