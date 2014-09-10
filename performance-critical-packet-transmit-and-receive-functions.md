
`int (*isc_txd_encap) (if_shared_ctx_t sctx, int qid, if_pkt_info_t pi)`

   Transmit the packet described by _pi_ on _qid_

`void (*isc_txd_flush) (if_shared_ctx_t, int, int)`

`int (*isc_rxd_is_new) (if_shared_ctx_t, int, int)`

`int (*isc_rxd_pkt_get) (if_shared_ctx_t, int, int, if_rxd_info_t)`

`void (*isc_rxd_refill) (if_shared_ctx_t, int, int, uint64_t)`

`void (*isc_rxd_flush) (if_shared_ctx_t, int, int)`