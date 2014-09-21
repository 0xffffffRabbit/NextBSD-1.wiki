##Device Dependent Packet Transmit and Receive Functions

`int (*isc_txd_encap) (if_shared_ctx_t sctx, uint16_t qid, if_pkt_info_t pi)`

Transmit the packet described by [_pi_](https://github.com/kmacy/freebsd-net-hyg/blob/projects/network_hygiene/sys/net/iflib.h#L62) on queue number _qid_.

`void (*isc_txd_flush) (if_shared_ctx_t sctx, uint16_t qid, uint32_t _pidx_or_credits_)`

Update the hardware producer index or increment the descriptors used to _pidx_or_credits_ in queue number _qid_. This is often referred to as poking the doorbell register.

`int (*isc_txd_credits_update) (if_shared_ctx_t sctx, uint16_t qid, uint32_t credits)`

Optional. For use by hardware that does not have explicit notification of tx completions. Notify iflib
that _credits_ more descriptors have completed.

`int (*isc_rxd_available) (if_shared_ctx_t sctx, uint16_t qsid, uint32_t cidx)`

Return the number of new descriptors containing new data in queue set _qsid_ starting with _cidx_.

`int (*isc_rxd_pkt_get) (if_shared_ctx_t sctx, uint16_t qsid, uint8_t flid, uint32_t cidx, if_rxd_info_t ri)`

Return hardware specific information about the buffer at _cidx_ from free list _flid_ in queue set _qsid_ in [_ri_](https://github.com/kmacy/freebsd-net-hyg/blob/projects/network_hygiene/sys/net/iflib.h#L51).

`void (*isc_rxd_refill) (if_shared_ctx_t sctx, uint16_t qsid, uint8_t flid, uint32_t pidx, uint64_t *paddrs, uint16_t count)`

Install count new buffers with the physical address in _paddrs_ starting at _pidx_ on free list _flid_ on queue set number _qsid_.

`void (*isc_rxd_flush) (if_shared_ctx_t sctx, uint16_t qsid, uint8_t flid, uint32_t pidx)`

Update the producer pointer on free list _flid_ in queue set number _qid_ to _pidx_ to reflect the presence of new buffers.